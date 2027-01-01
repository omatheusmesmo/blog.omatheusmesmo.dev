---
title: "Quebre a AWS no seu notebook antes que ela quebre em produção"
date: 2027-01-10T12:00:00-03:00
draft: false
tags: ["AWS", "Floci", "Quarkus", "Java", "SQS", "DynamoDB", "Kinesis", "AWS FIS", "Testes", "Resiliência"]
author: "Matheus Oliveira"
slug: "quebre-a-aws-no-seu-notebook"
summary: "A maioria dos testes só conhece os dias em que a nuvem funciona. Usei Quarkus e Floci para ensaiar os outros dias no meu notebook: uma fila que entrega o mesmo pedido três vezes, 50 vendas das quais 3 são contadas, um iterador que expira e retentativas que escondem os erros."
description: "Guia prático para testar falhas da AWS localmente com Quarkus e Floci 2.8.0: reentrega no SQS e consumidores idempotentes, atualizações perdidas no DynamoDB, iteradores expirados no Kinesis com experimentos do AWS FIS e o que muda com a nova estratégia padrão de retentativas do AWS SDK for Java 2.58."
translationKey: "break-aws-on-your-laptop"
cover:
  image: "cover-pt.png"
  alt: "O título \"Quebre no seu notebook antes que quebre em produção\" ao lado de uma nuvem que perdeu o ponto laranja. O ponto cai em três cópias dentro de uma caneca com cara de surpresa"
  relative: true
---

Imagine a sexta-feira de uma grande promoção. Uma lojinha vende canecas, todos os testes estão verdes, e o worker que trata os pedidos morre logo depois de tirar uma caneca do estoque. A fila faz o que promete: entrega o pedido para outro worker, e depois para mais um. Na segunda-feira o sistema diz que restam 7 canecas, e a prateleira tem 9. Ninguém sabe explicar. O código não fez nada que um teste proibisse, porque nenhum teste tinha perguntado o que acontece quando o mesmo pedido chega duas vezes.

A loja eu inventei. O que a fila fez é real, e consigo repetir quando quiser.

Um teste que chama um serviço saudável prova que o código funciona em um dia bom. Os dias que nos acordam são os outros: a mensagem que chega duas vezes, a chamada recusada, o leitor que perde o lugar. É difícil provocar isso de propósito em uma conta da AWS, então costumamos conhecer essas falhas em produção.

Dá para ensaiar no notebook. Montei aquela lojinha em Quarkus sobre Amazon SQS, DynamoDB e Kinesis e a quebrei de quatro jeitos, sem conta na AWS. O código está na [demo `cloud/rainy-day`](https://github.com/omatheusmesmo/demos/tree/main/cloud/rainy-day), e cada número abaixo vem de uma execução real.

> **Testado com**
> Floci 2.8.0 · Quarkus 4.0.2.1 · quarkus-amazon-services 4.2.1 · AWS SDK for Java 2.60.1 · Java 25

O [Floci](https://floci.io) é um emulador da AWS gratuito e open source. Sou um dos mantenedores, então leia meu entusiasmo sabendo disso. Este é um trabalho meu, e não uma publicação oficial do Floci ou da AWS.

---

## 1. A montagem é uma dependência por serviço

As [extensões do Quarkus para AWS](https://docs.quarkiverse.io/quarkus-amazon-services/dev/index.html) sobem o Floci sozinhas no dev mode e nos testes, e apontam os clientes para ele. A única linha que escrevi fixa a versão, para que uma release nova não mude meus resultados:

```properties
quarkus.aws.devservices.floci.image-name=floci/floci:2.8.0
```

Não há endpoint, credencial nem arquivo do compose. `make test` roda tudo.

---

## 2. Um pedido, três entregas

O worker recebe um pedido do SQS, tira uma unidade do estoque e apaga a mensagem. E se ele morrer entre os dois últimos passos?

O SQS não tem como saber que o trabalho foi feito. Depois do visibility timeout, a mensagem [volta a ficar visível](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) e é entregue ao próximo worker. No meu teste a fila desiste depois de três entregas e, a essa altura, **o estoque foi de 10 para 7 com um único pedido**. A mensagem terminou na dead-letter queue, então o painel mostra como falho um pedido que saiu do estoque três vezes.

Um worker lento chega ao mesmo lugar sem nenhuma queda: se o trabalho demora mais que o visibility timeout, dois workers ficam com o mesmo pedido.

Um timeout maior torna isso mais raro. O que resolve é um worker que pode receber o mesmo pedido duas vezes, então registro o pedido e tiro a unidade em uma só transação:

```java
dynamoDb.transactWriteItems(request -> request.transactItems(record(order), takeOneUnit(order)));
```

O `record` só grava se o id do pedido ainda não estiver lá (`attribute_not_exists(id)`). Na segunda entrega a transação inteira é recusada, o worker vê que o pedido já foi tratado e apaga a mensagem. As mesmas três entregas, e o estoque vai de 10 para 9.

As duas escritas precisam estar na mesma transação. Com uma depois da outra, uma queda entre elas traz o problema de volta.

---

## 3. 50 vendas, 3 contadas

Este não precisa de falha nenhuma, só de clientes ao mesmo tempo:

```java
int quantity = table.quantityOf(product);
table.setQuantity(product, quantity - 1);
```

Com 50 vendas em sequência, o estoque vai de 200 para 150 e o teste fica verde. Com 50 vendas ao mesmo tempo, foi de 200 para 197. Em dez rodadas, **só 2 ou 3 das 50 vendas foram contadas**. Quase todo mundo leu o mesmo número e gravou a mesma resposta.

O DynamoDB aplica as atualizações de um item uma por vez, então a subtração tem que acontecer lá:

```java
dynamoDb.updateItem(request -> request.tableName(StockTable.NAME)
        .key(StockTable.keyOf(product))
        .updateExpression("SET quantity = quantity - :one")
        .conditionExpression("quantity >= :one")
        .expressionAttributeValues(Map.of(":one", StockTable.number(1))));
```

As 50 são contadas, e a condição se recusa a vender o que não existe.

---

## 4. Onde eu parei?

Nos dois próximos preciso que a AWS se comporte mal quando eu mandar. Esse é o trabalho do [AWS Fault Injection Service](https://docs.aws.amazon.com/fis/latest/userguide/fis-actions-reference.html) (FIS): você descreve um experimento e ele injeta a falha. O Floci executa as duas ações do FIS para o Kinesis, então o experimento que rodo aqui é o mesmo que eu rodaria em uma conta. Nos testes ele é um recurso, e o stream é consertado quando o bloco termina:

```java
try (Fault _ = faults.expireIterators(stream.arn())) {
    assertThatExceptionOfType(ExpiredIteratorException.class).isThrownBy(() -> reader.read(10));
}
```

Um leitor do Kinesis percorre o shard com um iterador, e [um iterador expira depois de 5 minutos](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_GetShardIterator.html). Um lote lento basta. O código precisa pedir outro, e há três respostas tentadoras. Com 10 registros no stream e o iterador perdido depois dos quatro primeiros:

| Recomeçar em | O que aconteceu |
|---|---|
| `LATEST` | os registros 4 a 9 nunca foram lidos |
| `TRIM_HORIZON` | os 10 foram lidos de novo |
| `AFTER_SEQUENCE_NUMBER`, com o último lido | continuou no registro 4 |

O `LATEST` é o perigoso: nada falha e nada aparece no log. Guarde o último número de sequência, e guarde fora do processo se o leitor pode reiniciar. A Kinesis Client Library faz isso por você com uma tabela no DynamoDB.

---

## 5. A retentativa que esconde o problema

Último experimento: 30% das chamadas ao stream são recusadas com `ProvisionedThroughputExceededException`. Foram 1.200 chamadas para cada configuração, em cinco rodadas:

| Retentativas | Chamadas que falharam | p95 de uma chamada |
|---|---|---|
| Nenhuma | 30,1% | 21 a 68 ms |
| Padrão atual do SDK (3 tentativas) | 2,4% | 1,0 a 1,6 s |
| Padrão antigo do SDK (4 tentativas) | 1,3% | 1,0 a 1,3 s |

No dia seguinte repeti as cinco rodadas: 29%, 3,2% e 0,4% das chamadas falharam, com tempos parecidos. Os números mudam de uma rodada para outra, a direção não.

As retentativas fizeram o trabalho delas: 30% viraram 2,4%. O preço está na outra coluna. Um painel que só tem a taxa de erros mostra um soluço, enquanto uma em cada vinte chamadas leva cerca de um segundo ou mais. Se uma requisição faz várias dessas chamadas em sequência, o usuário sente muito antes do alarme. Então meça também o tempo e conte as tentativas.

**Confira os seus padrões.** O AWS SDK for Java 2.58.0 [mudou a estratégia padrão de retentativas](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/retry-strategy.html). A maioria dos clientes foi de 4 tentativas para 3, e o DynamoDB de 9 para 4, então erros que as retentativas escondiam agora podem chegar ao seu código. No Quarkus, a versão depende de onde vem a extensão: a plataforma 4.0.2.1 ainda traz o SDK 2.57.12, e a `quarkus-amazon-services` 4.2.1 traz o 2.60.1. Você pode escolher em vez de herdar:

```properties
quarkus.kinesis.retry.mode=standard
quarkus.kinesis.retry.max-attempts=5
```

---

## 6. O que o meu notebook não prova

Um emulador não tem latência real, nem os limites da sua conta, nem as permissões de produção, nem uma zona que cai. O Floci também não executa todas as ações do FIS: muitas só ficam registradas, então consulte a documentação da versão que você usa. E as 50 vendas são uma corrida, então o seu número não vai ser o meu.

O que esses testes provam é mais estreito, e é a parte que costumamos pular: **quando o erro chega, o código sabe o que fazer**. Os 14 testes levam cerca de 45 segundos no meu notebook, então podem rodar a cada commit. Depois disso, leve os mesmos experimentos do FIS para uma conta da AWS que você possa quebrar.

Se for testar uma coisa só, pegue o consumidor em que você mais confia e entregue a mesma mensagem para ele duas vezes.
