---
title: "Quarkus 4: o que muda sem quebrar o build"
date: 2026-12-06T10:00:00-03:00
draft: false
tags: ["Quarkus", "Java", "Migração", "Jackson", "Hibernate", "PostgreSQL", "OpenTelemetry"]
author: "Matheus Oliveira"
slug: "quarkus-4-o-que-muda-sem-quebrar-o-build"
summary: "Rodei o quarkus update numa aplicação pequena e mandei as mesmas requisições para o 3.40.2 e o 4.0.1. Campos do JSON trocaram de ordem, um enum mudou de valor, o tracing em produção caiu para cerca de 10%, a aplicação deixou de subir no PostgreSQL 15 e o update apagou uma linha que não era redundante."
description: "Guia de migração para o Quarkus 4 organizado por sintoma: como usar o quarkus update e o que revisar no diff, mudanças de comportamento do Jackson 3, novo padrão de amostragem e protocolo do OpenTelemetry, novas versões mínimas de banco de dados no Hibernate e as configurações para recuperar o comportamento anterior, tudo comparado entre Quarkus 3.40.2 e 4.0.1."
cover:
  image: "cover.png"
  vector: true
  alt: "Logotipo do Quarkus sobre fundo escuro"
  relative: true
---

O Quarkus 4.0 saiu em 25 de novembro de 2026. As novidades estão no [anúncio oficial](https://quarkus.io/blog/quarkus-4-0-released/) e as quebras, organizadas por componente, no [guia de migração](https://github.com/quarkusio/quarkus/wiki/Migration-Guide-4.0). Não vou repetir nenhum dos dois.

Este texto responde a outra pergunta: **o que muda sem o compilador avisar?** Criei uma aplicação pequena no Quarkus 3.40.2, copiei, rodei o update oficial para o 4.0.1 na cópia e mandei as mesmas requisições para as duas, em Java 25.

## quarkus update em um minuto

Crie uma branch, garanta que o JDK é 21 ou superior (25 é o recomendado) e rode um destes comandos:

```bash
quarkus update --stream=4.0

./mvnw io.quarkus.platform:quarkus-maven-plugin:4.0.1:update -N -Dstream=4.0

./gradlew -PquarkusPluginVersion=4.0.1 quarkusUpdate --stream=4.0
```

O primeiro usa a CLI (atualize a própria CLI antes), o segundo Maven e o terceiro Gradle. No Maven, o comando mostra o que pretende fazer e pergunta se aplica, cancela ou executa um `dry-run`.

O [guia do comando](https://quarkus.io/guides/update-quarkus) avisa que ele é experimental e automatiza só parte da migração. Trate o resultado como um pull request de outra pessoa: leia o diff.

## O que o update fez na minha aplicação

Além de subir as versões e trocar imports `com.fasterxml.jackson.databind` por `tools.jackson.databind`, ele passou por esta classe:

```java
@Singleton
public class MapperSetup implements ObjectMapperCustomizer {

    @Override
    public void customize(ObjectMapper mapper) {
        mapper.disable(SerializationFeature.FAIL_ON_EMPTY_BEANS);
    }
}
```

O resultado:

```java
@Singleton
public class MapperSetup implements ObjectMapperCustomizer {

    @Override
    public void customize(ObjectMapper mapper) {
    }
}
```

O projeto não compila depois disso, porque `ObjectMapperCustomizer` agora se chama `JsonMapperBuilderCustomizer`. Esse é o problema fácil. O difícil é que **a linha do `disable` sumiu**, e quem corrige só o erro de compilação fica com um método vazio.

O log do OpenRewrite mostra o motivo: a receita genérica de Jackson remove flags que viraram redundantes, e no Jackson 3 puro `FAIL_ON_EMPTY_BEANS` já vem desligada. Só que o Quarkus 4 [a mantém ligada](https://github.com/quarkusio/quarkus/blob/4.0.1/extensions/jackson/runtime/src/main/java/io/quarkus/jackson/runtime/JacksonBuildTimeConfig.java), para preservar o comportamento antigo. Depois de renomear a interface e compilar, um endpoint que devolvia um objeto sem propriedades passou de `200 {}` para `500`.

O mesmo acontece com durações. Em um segundo teste, com `mapper.disable(SerializationFeature.WRITE_DURATIONS_AS_TIMESTAMPS)` no mesmo customizer, o `quarkus update` apagou as duas linhas. O Quarkus 4 também [mantém essa flag ligada](https://github.com/quarkusio/quarkus/wiki/Migration-Guide-4.0#default-behavior-changes), então um `Duration` de 90 segundos, que no 3.40.2 saía como `"PT1M30S"`, passou a sair como `90.000000000`. Se a sua aplicação desligava essa flag, recoloque a linha no builder (no Jackson 3 ela fica em `DateTimeFeature`):

```java
import tools.jackson.databind.cfg.DateTimeFeature;

builder.disable(DateTimeFeature.WRITE_DURATIONS_AS_TIMESTAMPS);
```

Vi isso com `quarkus-update-recipes` 1.16.1 e `rewrite-jackson` 1.28.4. Antes de aceitar o diff, procure por linhas removidas em qualquer customizer:

```bash
git diff | grep -E '^-.*(enable|disable|configure)\('
```

Outros dois detalhes da mesma execução:

- `quarkus.log.console.enable` continuou no `application.properties`. No 4.0 a propriedade foi removida (o nome é `enabled`), e a aplicação só registra um aviso de propriedade não reconhecida. Se o valor fosse `false`, o console voltaria a logar.
- `quarkus.vertx.prefer-native-transport` também ficou. Esse é esperado, o guia não marca a troca como automática: o substituto é `quarkus.vertx.native-transport`.

## A mesma requisição, outra resposta

Nada abaixo gera erro de compilação:

| Cenário | Quarkus 3.40.2 | Quarkus 4.0.1 |
|---|---|---|
| Query string `a=1;b=2` | dois parâmetros, `a` e `b` | um parâmetro `a` com valor `1;b=2` |
| Corpo sem um campo `int` do record | `200`, campo vale `0` | `400` |
| Corpo com `"quantity": null` num `int` | `200`, campo vale `0` | `400` |
| Lixo depois do JSON válido | `200` | `400` |
| Serialização de uma classe comum | `{"zeta":…,"mike":…,"alpha":…}` | `{"alpha":…,"mike":…,"zeta":…}` |
| Enum com `toString()` sobrescrito, na resposta | `"PAID"` | `"Paid"` |
| O mesmo enum, requisição enviando `"PAID"` | `200` | `400` |

O enum do teste é este:

```java
public enum Status {
    PAID, PENDING;

    @Override
    public String toString() {
        return name().charAt(0) + name().substring(1).toLowerCase();
    }
}
```

As duas últimas linhas e a ordem dos campos merecem atenção especial, porque não estão na tabela de padrões do Jackson no guia do Quarkus. Elas aparecem no [guia de migração do próprio Jackson 3](https://github.com/FasterXML/jackson/blob/main/jackson3/MIGRATING_TO_JACKSON_3.md), para o qual o guia do Quarkus aponta: `READ_ENUMS_USING_TO_STRING`, `WRITE_ENUMS_USING_TO_STRING` e `SORT_PROPERTIES_ALPHABETICALLY` agora vêm ligadas.

Se você tem um `toString()` "bonitinho" em um enum que viaja em API ou mensagem, o contrato mudou. No meu teste, o record manteve a ordem de declaração; a classe com campos públicos passou para a ordem alfabética.

## O tracing que some só em produção

O endpoint de teste devolve `Span.current().getSpanContext().isSampled()`. Em 1.000 chamadas no jar de produção:

- Quarkus 3.40.2: 1.000 amostradas.
- Quarkus 4.0.1: cerca de 100 (entre 95 e 103 por 1.000 em execuções repetidas).

O padrão passou a ser `parentbased_traceidratio` com razão `0.1`. A pegadinha é que, em dev e em teste, o Quarkus [força 100%](https://github.com/quarkusio/quarkus/blob/4.0.1/extensions/opentelemetry/deployment/src/main/java/io/quarkus/opentelemetry/deployment/tracing/TracerProcessor.java). Sua suíte passa, o `quarkus dev` mostra tudo e a diferença aparece no ambiente real.

O exportador OTLP também mudou: o padrão saiu de `grpc` na porta `4317` para `http/protobuf` na `4318`. Se o seu collector só escuta gRPC e você nunca configurou o endpoint, os logs mostram `Connection refused` na `4318`.

## Novas versões mínimas de banco de dados

O Hibernate escolhe o dialeto no build, assumindo uma versão do banco. No Quarkus 4 essa versão padrão subiu, e **a aplicação não inicia** se o servidor for mais antigo. Existe ainda um segundo número: a versão mais antiga que o Hibernate ORM 8 [declara suportar](https://docs.hibernate.org/orm/8.0/dialect/).

| Banco | Padrão no 3.40 | Padrão no 4.0 | Mínimo do Hibernate ORM 8.0 CR2 |
|---|---|---|---|
| PostgreSQL | 14 | **16** | 15 |
| MySQL | 8.0 | **8.4** | 8.0 |
| MariaDB | 10.6 | **11.4** | 10.6 |
| Oracle | 19 | **23** | 19 |
| SQL Server | 13 (2016) | **16 (2022)** | 12 (2014) |
| Db2 | 11.1 | **12.1** | 11.1 |

Testei o PostgreSQL com contêineres (13, 14.24 e 15.17):

| Servidor | 3.40.2, padrão | 4.0.1, padrão | 4.0.1, `db-version=15` | 4.0.1, `db-version=14` |
|---|---|---|---|---|
| PostgreSQL 13 | não sobe | não testado | não testado | não testado |
| PostgreSQL 14 | sobe | não sobe | não sobe | sobe, com aviso |
| PostgreSQL 15 | sobe | não sobe | sobe | sobe, com aviso |

O erro é direto:

```text
Persistence unit '<default>' was configured to run with a database version of at least
'16.0.0' (Quarkus default), but the actual version is '15.17.0'.
```

A correção para um PostgreSQL 15 é uma propriedade de **build time**, então exige novo build:

```properties
quarkus.datasource.db-version=15
```

No PostgreSQL 14 ainda dá para subir declarando `14`, mas o Hibernate avisa (`HHH000511`) que a versão não é mais suportada e que alguns recursos podem não funcionar. Use isso para ganhar tempo, não como destino. As linhas dos outros bancos vêm do código e da documentação, não de testes meus. Segundo o guia, o Hibernate Reactive adota os mesmos novos padrões.

Vale conferir a versão real de produção antes de qualquer outra coisa:

```sql
SELECT version();
```

## Como recuperar o comportamento anterior

Para migrar primeiro e mudar contratos depois, estas configurações devolveram no 4.0.1 as mesmas respostas do 3.40.2 nos cenários testados:

```properties
quarkus.http.use-semicolon-as-query-param-delimiter=true
quarkus.jackson.fail-on-null-for-primitives=false
quarkus.jackson.fail-on-trailing-tokens=false
quarkus.otel.traces.sampler.arg=1.0
quarkus.otel.exporter.otlp.protocol=grpc
quarkus.otel.exporter.otlp.endpoint=http://localhost:4317
```

Ordem dos campos, enums e beans vazios vão num customizer:

```java
import tools.jackson.databind.MapperFeature;
import tools.jackson.databind.SerializationFeature;
import tools.jackson.databind.cfg.EnumFeature;
import tools.jackson.databind.json.JsonMapper;

import io.quarkus.jackson.JsonMapperBuilderCustomizer;
import jakarta.inject.Singleton;

@Singleton
public class MapperSetup implements JsonMapperBuilderCustomizer {

    @Override
    public void customize(JsonMapper.Builder builder) {
        builder.disable(SerializationFeature.FAIL_ON_EMPTY_BEANS);
        builder.disable(MapperFeature.SORT_PROPERTIES_ALPHABETICALLY);
        builder.disable(EnumFeature.WRITE_ENUMS_USING_TO_STRING);
        builder.disable(EnumFeature.READ_ENUMS_USING_TO_STRING);
    }
}
```

Não copie tudo por reflexo. Voltar a amostrar 100% tem custo, e aceitar `null` em primitivo esconde erro de cliente. Escolha linha por linha.

## Outras armadilhas silenciosas

Estas eu tirei do guia de migração e não testei:

- `quarkus.vertx.resolver.host-refresh-period` agora é uma duração. Um número sem unidade passa a valer **segundos**, e antes eram milissegundos.
- Brotli virou dependência opcional. Com `quarkus.http.enable-decompression=true` e sem o `brotli4j`, o servidor deixa de decodificar corpos `br`.
- Um log handler nomeado com `format` próprio passa a usar esse formato, mesmo com a extensão de JSON presente.
- `quarkus.otel.traces.enabled=false` deixa de gerar IDs de trace nos logs. Para manter a propagação sem exportar, use `quarkus.otel.traces.exporter=none`.
- Métricas e logs do OpenTelemetry vêm ligados. Quem também usa o registry Prometheus do Micrometer pode desligar as métricas do OpenTelemetry com `quarkus.otel.metrics.enabled=false`.

E estas são barulhentas, mas convém saber antes: Gradle 9.6 é o mínimo, o servidor gRPC separado na porta `9000` deixou de existir (os serviços rodam na porta HTTP), e ter `import.sql` junto de `schema.sql` ou `data.sql` falha o build.

## Dá para migrar agora?

Confira suas extensões. Na consulta ao registry em 5 de dezembro, a plataforma 4.0.1 ainda não incluía Camel, Quarkus Flow, Google Cloud Services, Operator SDK e Blaze-Persistence, presentes na 3.40.2. Sem pressa, o 3.40 LTS recebe correções até setembro de 2027 e o 3.33 LTS até março de 2027.

Meu roteiro:

1. Conferir a versão de cada banco em produção.
2. Rodar o `quarkus update` numa branch e ler o diff, principalmente as linhas removidas.
3. Comparar o JSON real das respostas e das mensagens antes e depois.
4. Definir explicitamente a amostragem e o protocolo do OpenTelemetry.
5. Só então remover, uma a uma, as configurações de compatibilidade.

Sobre o modelo de execução no Quarkus 4 (event loop, workers e virtual threads), escrevi na [parte 4 da série sobre o núcleo reativo](/posts/quarkus-4-reativo-ou-virtual-threads/).

## Fontes

- [Quarkus 4.0, our new major release, is here!](https://quarkus.io/blog/quarkus-4-0-released/)
- [Migration Guide 4.0](https://github.com/quarkusio/quarkus/wiki/Migration-Guide-4.0)
- [Update projects to the latest Quarkus version](https://quarkus.io/guides/update-quarkus)
- [Migrating to Jackson 3](https://github.com/FasterXML/jackson/blob/main/jackson3/MIGRATING_TO_JACKSON_3.md)
- [Dialetos do Hibernate ORM 8.0](https://docs.hibernate.org/orm/8.0/dialect/)
- [Versões padrão de banco no build do Quarkus 4.0.1](https://github.com/quarkusio/quarkus/blob/4.0.1/build-parent/pom.xml)
