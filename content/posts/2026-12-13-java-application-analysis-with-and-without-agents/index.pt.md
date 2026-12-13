---
title: "Análise de aplicações Java na prática: o que medir, como investigar e onde entram os agentes"
date: 2026-12-13T12:20:00-03:00
draft: false
tags: ["Java", "Performance", "JVM", "Profiling", "JFR", "MCP", "Agentes", "Observabilidade"]
author: "Matheus Oliveira"
slug: "analise-aplicacoes-java-com-e-sem-agentes"
summary: "O número diz quanto, o artefato diz por quê, e o formato do artefato define se um humano ou um agente consegue diagnosticar sem adivinhar. Um guia prático de análise de aplicações Java em múltiplos aspectos, com evidências reais de JFR, async-profiler, NMT, JMH, Eclipse MAT e MCPs."
description: "Guia prático de análise de performance e diagnóstico em aplicações Java: carga em modelo aberto, TTFR e RSS reais, flamegraphs, JFR, Native Memory Tracking, pidstat, JMH, análise assistida por agentes via Jafar MCP e jvm-heap-dump-mcp, além de ferramentas para produção e fora da JVM."
cover:
  image: "cover.png"
  vector: true
  alt: "Ilustração vetorial de um flamegraph JVM conectado a dois fluxos de análise: CLI e GUI (asprof, JMC, MAT, pidstat, JMH) e agentes via CLI e MCP (jcmd, jfr, Jafar MCP, MAT MCP)"
  relative: true
---

Pedir para alguém (ou para um agente de código) "otimizar esse endpoint" olhando só para o código-fonte quase sempre termina em chute. O código pode parecer limpo e, ainda assim, gastar metade da CPU em um cálculo repetido, alocar megabytes por segundo em arrays temporários, serializar requisições atrás de um único `synchronized`, vazar memória nativa fora do heap ou travar em uma consulta SQL fora da JVM.

Na análise de aplicações, **o número diz quanto, o artefato diz por quê, e o formato do artefato define se um humano ou um agente consegue investigar sem adivinhar**.

Para testar cada camada na prática, montei um microsserviço Java de checkout e faturamento ([`checkout-profiling-service`](https://github.com/omatheusmesmo/demos/tree/main/quarkus/profiling-toolbox)) com cinco gargalos isolados e reproduzíveis por endpoint. Todos os números, eventos e saídas mostrados abaixo vieram da execução real dessa aplicação em Java 25.

## O mapa dos aspectos de análise

Performance e diagnóstico não cabem em uma única ferramenta. Cada pergunta pede uma fonte de evidência diferente, tanto no fluxo tradicional (humano abrindo CLI ou interface gráfica) quanto no fluxo assistido por agentes:

| Aspecto | Sem agente (humano / CLI / GUI) | Com agente (CLIs / texto estruturado / MCP) |
|---|---|---|
| **Carga, throughput e latência** | Hyperfoil, `wrk2` (modelo aberto), k6, Gatling, JMeter | Resumos em Markdown/JSON gerados pelo harness de carga |
| **CPU, alocação, locks e startup** | `async-profiler` (flamegraphs HTML, incluindo `-agentpath` `event=wall` no startup), JFR + JMC, JProfiler, `speedscope` | Jafar MCP (`jfr_diagnose`, `jfr_use`, `jfr_tsa`, `jfr_compare`) + saídas texto do `jfr` |
| **Memória (Heap, Off-Heap e RSS)** | Eclipse MAT, `jcmd` (`GC.heap_dump`, NMT), `ps`/`pmap`/`docker top`, GC logs | `jvm-heap-dump-mcp` (`get_leak_suspects`, `get_dominator_tree`), `nmt.txt` |
| **SO, threads e concorrência** | `pidstat -t -u -w`, `perf`, thread dumps (`jcmd Thread.print`), JFR `VirtualThreadPinned` | `pidstat.txt`, análise de estados de thread (`jfr_tsa`), thread dumps em texto |
| **Microbenchmark** | JMH (com `-prof gc`, `-prof jfr`, `-prof async`) | Leitura do placar JMH e inspeção do `.jfr` gerado via Jafar |
| **Produção e containers** | Cryostat (JFR em pods), profiling contínuo (Pyroscope, Parca) | Coleta de `.jfr`/`.pprof` para análise via Jafar (lê JFR, HPROF, pprof e OTLP) |
| **Fora da JVM (rede, filas, banco)** | OpenTelemetry, Prometheus + Grafana, `EXPLAIN ANALYZE`, `pg_stat_statements` | MCPs de observabilidade e banco (Prometheus/Grafana/Postgres), traces OTLP no Jafar |

## Primeiro, medir sem mentir para si mesmo (o "quanto")

Antes de abrir um profiler, você precisa confiar na medição. Medição ruim leva você e o agente a investigar o problema errado.

### Modelo aberto vs. modelo fechado (coordinated omission)

Geradores de carga em **modelo fechado** (como o uso padrão do `JMeter` ou do `wrk`) disparam uma nova requisição apenas quando a anterior termina. Se o servidor engasga por 200 ms durante uma pausa de GC ou contenção de lock, o cliente espera e reduz naturalmente a taxa de chegada. A latência registrada parece menor do que a experiência real do usuário, um fenômeno conhecido como **coordinated omission**.

Ferramentas em **modelo aberto**, como `wrk2` e `Hyperfoil`, mantêm uma taxa de chegada constante independente da velocidade de resposta do servidor. Quando o serviço não acompanha o ritmo, a fila aparece claramente nos percentis de latência (`p99`) e na contagem de requisições não enviadas (`unsent`).

Um comando simples de linha única já evita essa armadilha em testes rápidos locais:

```bash
jbang wrk2@hyperfoil -t2 -c100 -d30s -R 200 --latency http://localhost:8080/api/v1/payments/verify-signature
```

### Isolamento, warmup e repetibilidade

Em testes comparativos de carga, rodar tudo no mesmo processo quente distorce o resultado. As boas práticas de laboratório para JVM exigem:

1. **JVM nova por iteração**, evitando que otimizações JIT ou fragmentação de memória de uma taxa contaminem a próxima.
2. **Aquecimento (warmup) e resfriamento (cooldown)** separados da janela medida, porque compilação C2 e alocação inicial distorcem latências de cauda.
3. **Heap fixo (`-Xms` igual a `-Xmx`)** para não medir custo de expansão de heap durante o teste.
4. **Isolamento de CPU (`taskset` ou cgroups)** entre aplicação, gerador de carga e banco de dados, registrando também quanto de CPU outros processos do host consumiram na janela.

### TTFR real vs. log do framework

O tempo de startup impresso no log do framework ignora o bootstrap da JVM, carregamento de classes e inicialização da rede até o socket aceitar tráfego. A medida honesta é o **TTFR (Time to First Request)**: iniciar o cronômetro antes de lançar o processo e parar apenas quando o endpoint de readiness (`/q/health/ready`) devolve `200 OK`.

Na execução local da aplicação de exemplo (`make measure TOOL=ttfr`), com polling curto de 50 ms no `/q/health/ready`, o TTFR medido foi de **1095 ms**. Com polling de 1 segundo, esse número poderia variar até 1000 ms só por erro de amostragem do script.

### Profiling de startup com flamegraph (`-agentpath` + `event=wall`)

O TTFR diz quantos milissegundos a aplicação levou para responder à primeira requisição, mas não explica onde esse segundo foi gasto. Para investigar o startup, anexar o `asprof` depois que o processo subiu não funciona porque a inicialização já acabou. A solução é iniciar a JVM com o agente carregado desde a linha zero usando `-agentpath`:

```bash
java -agentpath:/caminho/libasyncProfiler.so=start,event=wall,file=artifacts/startup.html -jar target/quarkus-app/quarkus-run.jar
```

Dois detalhes importam aqui:

1. **Use `event=wall`, não apenas `event=cpu`:** boa parte do startup não queima CPU continuamente; threads ficam esperando carregamento de classes, resolução de I/O, abertura de sockets e sincronização entre threads de compilação JIT (`C2Compiler`) e inicialização. O modo `wall` mostra tempo de relógio real gasto inclusive nessas esperas.
2. **Encerre o processo com `SIGTERM` limpo:** o agente grava o HTML do flamegraph no shutdown da JVM (por isso o `make measure TOOL=startup` aguarda a saída do processo com `wait` após o `/q/health/ready` responder).

Na execução da demo, o TTFR com o profiler anexado ficou em **1162 ms** (contra **1095 ms** sem agente) e gerou o flamegraph abaixo, separando visualmente as threads de compilação JIT, GC, `PosixSemaphore::wait` e o event loop entrando em `epoll_wait`:

{{< flamegraph src="/flamegraphs/2026-12-13/startup.html" title="Flamegraph interativo: Startup (wall-clock)" height="540" caption="Passe o mouse, clique em qualquer barra para dar zoom ou use a lupa para buscar frames de bootstrap, JIT e epoll_wait." >}}

### RSS real, nunca `docker stats`

Em containers, um erro clássico é usar `docker stats` para medir consumo de memória. O `docker stats` costuma subcontar páginas residentes que o cgroup contabiliza para decidir um `OOMKill`. Para medir RSS real do processo Java, use ferramentas do sistema operacional diretamente:

```bash
# Localmente pelo PID
ps -o rss= -p <PID>

# Detalhamento de mapeamentos
pmap -x <PID>

# Dentro de um container
docker top <CONTAINER> -o pid,rss,args
```

## Investigando o "por quê" na JVM (sem agentes)

Com a regressão ou lentidão confirmada, cada endpoint do `checkout-profiling-service` ilustra um aspecto clássico de diagnóstico manual.

### CPU, alocação e contenção de locks

Para saber **onde** o tempo ou a memória estão indo, duas ferramentas formam a dupla principal na JVM:

1. **`async-profiler` (`asprof`)**: gera flamegraphs HTML interativos com baixíssimo overhead usando `-e cpu` (ou `-e itimer` em containers sem acesso a `perf_events`), `-e alloc` (pressão de alocação) e `-e lock` (tempo esperando por monitores).
   - No endpoint `/api/v1/payments/verify-signature`, a verificação iterativa de assinatura SHA-256 sem cache aparece como um platô largo imediato no `cpu.html`.

{{< flamegraph src="/flamegraphs/2026-12-13/cpu.html" title="Flamegraph interativo: CPU (/api/v1/payments/verify-signature)" height="560" caption="Clique nas barras de SignatureVerifier e MessageDigest.digest para inspecionar o platô de SHA-256." >}}

   - No endpoint `/api/v1/reports/statement`, a geração de linhas via arrays `byte[]` e `String` de vida curta aparece no `alloc.html`.

{{< flamegraph src="/flamegraphs/2026-12-13/alloc.html" title="Flamegraph interativo: Alocação (/api/v1/reports/statement)" height="480" caption="Clique nos blocos de StatementExportService.exportStatement e String.<init> para ver o tamanho de cada alocação." >}}

   - No endpoint `/api/v1/inventory/reserve`, um `synchronized` global serializando todos os SKUs aparece no `lock.html`.

{{< flamegraph src="/flamegraphs/2026-12-13/lock.html" title="Flamegraph interativo: Contenção de lock (/api/v1/inventory/reserve)" height="420" caption="Dê zoom nos frames à direita para inspecionar a espera no monitor de InventoryLedgerService." >}}

2. **Java Flight Recorder (JFR)**: ativo em produção com overhead baixo (tipicamente abaixo de 1% a 2% dependendo do perfil). Gravando com `jcmd <PID> JFR.start settings=profile`, você captura no mesmo arquivo `.jfr`:
   - `jdk.ExecutionSample` e `jdk.ObjectAllocationSample`.
   - `jdk.VirtualThreadPinned`: no endpoint `/api/v1/tax/calculate` (que roda em virtual thread no Java 25 e dispara um inicializador estático bloqueante), a gravação capturou **2 eventos** de pinning mesmo sob carga curta de 10 segundos.
   - **Eventos customizados do domínio**: na gravação `toolbox.jfr` (4,6 MB), `jfr summary` registrou **84.053 eventos** de 103 tipos, incluindo **3.198 eventos** de `profiling.toolbox.AllocationBurst` e **3.198 eventos** de `profiling.toolbox.LockContention`, além das métricas de requisição HTTP e runtime.

Para quem analisa sem interface gráfica, `jfr summary` e `jfr print --events ...` extraem as tabelas em texto puro; com GUI, o **JDK Mission Control (JMC)** ou o **speedscope** (para flamegraphs) permitem navegar nas pilhas visualmente.

### Eventos de framework no JFR (`quarkus-jfr`)

O JFR puro da JVM responde qual método está consumindo CPU ou alocando objetos, mas não diz por conta própria qual rota HTTP, classe REST ou `traceId` originou aquela chamada. Ao incluir a extensão `quarkus-jfr` (`quarkus.jfr.enabled=true`), o próprio framework passa a emitir eventos estruturados dentro do mesmo arquivo `.jfr`:

- **`quarkus.Rest`:** registra método HTTP, URI, `resourceClass`, `resourceMethod`, duração e `traceId` na thread executora (`13.428` eventos capturados em `artifacts/jfr-quarkus.txt`).
- **`quarkus.runtime`, `quarkus.application` e `quarkus.extension`:** registram versão, modo de execução (`JVM` ou nativo), perfil ativo e extensões carregadas (`6`, `6` e `48` eventos na gravação).

Esse contexto funciona tanto na JVM quanto em binários nativos (com `quarkus.native.monitoring=jfr`), casa diretamente com o template `Quarkus` do Cryostat e fica acessível em texto para agentes com `jfr print --categories Quarkus`:

![Eventos de framework capturados pelo quarkus-jfr no toolbox.jfr](quarkus-jfr-events.pt.svg)

### Memória além do heap (Heap Dump, NMT e GC logs)

Muitos `OOMKill` acontecem mesmo com o heap longe do limite. Por isso a análise de memória precisa de três camadas:

- **Heap Dump + Eclipse MAT:** gerado sob demanda via `jcmd <PID> GC.heap_dump leak.hprof`. No endpoint `POST /api/v1/audit/snapshots`, retemos 8 snapshots de 1 MB em uma lista estática sem política de eviction. Abrindo o dump no Eclipse MAT (ou em modo batch), a **Dominator Tree** aponta a cadeia exata até as raízes de GC.
- **Native Memory Tracking (NMT):** habilitado com `-XX:NativeMemoryTracking=detail` (adiciona cerca de 5% a 10% de overhead, portanto útil em diagnóstico e staging, não permanente). Na execução de `make measure TOOL=memory`, o relatório `nmt.txt` mostrou **429 MB committed** no total, quebrados em:
  - `Java Heap`: 280 MB
  - `GC`: 59 MB
  - `Code` (JIT / code cache): 17 MB
  - `Shared class space`: 14 MB
  - `Thread` (stacks nativas): 7 MB
  - `Class` e `Symbol`: 6 MB cada
  - `Native Memory Tracking`: 3 MB

![Distribuição de memória nativa comprometida por área no relatório de NMT](nmt-breakdown.pt.svg)

- **Logs de GC (`-Xlog:gc*`):** medem o total real de pausas que caíram dentro da janela de carga, separando tempo perdido em coleta de lixo de lentidão de código de negócio.

### Sistema operacional e escalonamento

Se a CPU está baixa e a latência continua alta, o gargalo pode estar na disputa por threads no sistema operacional. O comando `pidstat -t -u -w -p <PID> 1 30` mostra por thread o uso de CPU em user/kernel e a taxa de **trocas de contexto voluntárias e involuntárias** (`cswch/s` e `nvcswch/s`), evidenciando threads bloqueando em I/O ou sendo preemptadas por excesso de concorrência.

### Microbenchmarks para validar hipóteses (JMH)

Depois que o profiler aponta um suspeito, otimizar no escuro pode não trazer ganho real. O **JMH (Java Microbenchmark Harness)** isola uma hipótese com warmup controlado e proteção contra dead-code elimination.

No `SignatureVerifierBenchmark` da demo, comparamos instanciar `MessageDigest.getInstance("SHA-256")` a cada chamada (`perCallDigest`) contra reutilizar uma instância por thread (`reusedDigest`), em Java 25:

| Benchmark | `rounds = 1000` | `rounds = 40000` |
|---|---|---|
| `perCallDigest` | `10.684,5 ops/s` | `420,4 ops/s` |
| `reusedDigest` | `16.772,7 ops/s` | `422,1 ops/s` |

Com 1.000 iterações, reaproveitar o `MessageDigest` trouxe **~57% mais throughput**. Já com 40.000 iterações, o custo do loop de hashing domina e a diferença desaparece (`420,4` vs. `422,1 ops/s`). Sem o JMH, um desenvolvedor ou um agente poderia gastar tempo eliminando uma alocação de `MessageDigest` achando que resolveu um gargalo de 40.000 rounds.

![Comparativo JMH entre perCallDigest e reusedDigest para 1000 e 40000 rounds](jmh-comparison.pt.svg)

## O que muda com agentes (na prática)

Agentes de código não conseguem abrir uma interface gráfica do JMC ou clicar em nós de um flamegraph HTML de 94 KB nem ler um `.jfr` de 4,6 MB ou um `.hprof` de 31 MB diretamente no prompt sem estourar a janela de contexto.

Para que um agente faça análise de verdade, precisamos mudar o **contrato de entrega da evidência** em dois níveis.

### Nível 1: CLIs diretas e artefatos em texto estruturado (sem MCP)

Um ponto importante que muita gente esquece é que **agentes não precisam de um MCP para tudo**. Com acesso ao terminal, agentes operam ferramentas de linha de comando extremamente bem: conseguem disparar os mesmos comandos que um engenheiro usaria, combinar flags de saída em texto e filtrar o volume antes de colocar na janela de contexto.

Na prática, um agente pode tanto executar essas CLIs ao vivo quanto ler artefatos já materializados em `artifacts/`:

- **Inspeção de JVM e SO ao vivo:** rodar `jcmd <PID> Thread.print`, `jcmd <PID> VM.native_memory summary.diff`, `pidstat -t -u -w`, `ps -o rss=`, `curl -s localhost:8080/q/metrics` ou até `psql` com `EXPLAIN ANALYZE`, filtrando a saída com `grep`, `awk`, `jq` e `head`.
- **Profiling em texto enxuto:** gerar stacks colapsados com `asprof -o collapsed` (em vez de HTML pesado), extrair tabelas com `jfr summary` e `jfr print --events ...` ou acionar `jbang wrk2@hyperfoil` em um endpoint isolado.
- **Artefatos pré-gerados por scripts:** ler `jfr-summary.txt`, `jfr-quarkus.txt`, `jfr-custom.txt`, `nmt.txt`, `pidstat.txt` e os resumos Markdown/JSON de benchmark.

Só com CLIs bem direcionadas e esses arquivos em texto, um agente já responde perguntas como "qual evento customizado disparou mais?", "qual thread está acumulando `nvcswch/s`?" ou "quanto de memória nativa foi para `Thread` vs. `Code`?".

### Nível 2: MCPs especializados para binários e correlações complexas

Quando a investigação exige navegar em arquivos binários grandes (`.jfr`, `.hprof`), calcular dominator trees ou cruzar correlações TSA/USE e baselines sem gastar dezenas de chamadas de shell, entram servidores MCP projetados para **indexar e comprimir o resultado antes de devolver ao modelo**. Na demo, o arquivo `.mcp.json` registra dois servidores locais:

```json
{
  "mcpServers": {
    "jafar": { "command": "jbang", "args": ["jafar-mcp@btraceio", "--stdio"] },
    "memory-analyzer": { "command": "npx", "args": ["-y", "jvm-heap-dump-mcp"] }
  }
}
```

Executando os dois MCPs diretamente sobre os artefatos gerados pela demo, os resultados reais foram:

1. **[Jafar MCP](https://github.com/btraceio/jafar) (`toolbox.jfr`, 84.053 eventos):**
   - A chamada `jfr_diagnose` resumiu o arquivo inteiro em poucos kilobytes de JSON estruturado:
     - **CPU hotspot:** `sun/security/provider/ByteArrayAccess.i2bBig` concentrando **54,2%** das `1.634` amostras.
     - **GC:** `168` coletas somando **169,57 ms** (`1,01 ms` de média).
     - **Alerta automático:** `1.002` exceções lançadas no intervalo (`WARNING: High exception rate`), apontando um ponto de atenção que passaria batido se olhássemos apenas CPU.
   - Além do diagnóstico inicial, o Jafar expõe `jfr_use` (método USE), `jfr_tsa` (estados de thread) e `jfr_compare` / `profile_compare`, que permitem ao agente comparar uma gravação atual contra um baseline e relatar apenas regressões estatisticamente relevantes. Ele também lê arquivos HPROF, `pprof` e traces OTLP.

![Resumo da triagem automática do Jafar MCP via jfr_diagnose](agent-jafar-diagnose.pt.svg)

2. **[Heap Dump MCP (`jvm-heap-dump-mcp`)](https://github.com/Djaler/jvm-heap-dump-mcp) (`leak.hprof`, 31 MB em disco):**
   - `open_heap_dump` abriu a sessão mostrando **16,77 MB** de heap usado (`190.113` objetos, `7.963` classes, `3.130` GC roots).
   - `get_leak_suspects` (heurística automática do Eclipse MAT) respondeu `"No leak suspects found."`, porque 8 MB em um heap com margem ainda não disparavam o limiar padrão de suspeito de OOM.
   - Em seguida, `get_dominator_tree` listou os 10 maiores retentores e entregou a causa raiz na primeira linha:
     - `#1`: `dev.omatheusmesmo.demo.profiling.audit.AuditCacheService` com apenas **16 B** de shallow heap e **8,00 MB** de retained heap (**47,7% de todo o heap vivo**).

![Comparação entre get_leak_suspects e get_dominator_tree no Heap Dump MCP](agent-mat-dominator.pt.svg)

Esse contraste mostra um ponto prático importante: **um agente guiado por ferramentas certas não para na primeira resposta negativa**. Como a heurística automática não acusou suspeito, consultar a dominator tree revelou imediatamente a classe exata responsável pela retenção.

### Onde o agente brilha e onde o humano continua no controle

- **O que delegar para o agente:** triagem inicial de arquivos `.jfr` e `.hprof`, comparação entre gravação baseline e gravação de um PR (`jfr_compare`), correlação rápida entre múltiplos artefatos (`nmt.txt` + `pidstat.txt` + `jfr_diagnose` + código-fonte) e redação de hipóteses testáveis.
- **O que fica com o humano:** desenhar o experimento sem viés (carga em modelo aberto, isolamento de CPU, tempo de warmup), validar se a correção proposta faz sentido sob carga real e decidir trade-offs arquiteturais (por exemplo, trocar um `synchronized` global por lock por chave vs. estrutura lock-free ou particionamento).

## O que mais pode ser usado em produção

Um diagnóstico completo raramente termina na máquina local do desenvolvedor. Em produção, as restrições mudam: você não quer reiniciar um pod para investigar um incidente, nem pagar overhead alto de forma contínua:

- **JFR contínuo e em Kubernetes:** rodar `asprof` ad-hoc dentro de um pod restrito nem sempre é viável. O **Cryostat** resolve a coleta e o gerenciamento de gravações JFR em containers via sidecar ou operador, aproveitando o template `Quarkus` (inclusive em imagem nativa via `quarkus.native.monitoring=jfr`) para baixar o `.jfr` e seguir no mesmo fluxo no JMC ou no Jafar. Para telemetria contínua sem gravar arquivos em disco, o **JFR Event Streaming (JEP 349)** permite consumir eventos da própria JVM em tempo real.
- **Continuous profiling 24/7:** ferramentas como **Grafana Pyroscope**, **Parca**, **Elastic Universal Profiling**, **Datadog Continuous Profiler**, **AWS CodeGuru Profiler** e **Google Cloud Profiler** mantêm perfis históricos de CPU e alocação com sobrecarga mínima (tipicamente abaixo de 1% a 2%), permitindo comparar o flamegraph de ontem com o da janela do incidente. O ecossistema também converge para o sinal **OpenTelemetry Profiles (OTLP)**.
- **Profiling via eBPF (zero instrumentação na JVM):** quando você não pode nem adicionar flags ou agentes na aplicação, coletores baseados em eBPF no kernel Linux (**Parca Agent**, **Grafana Beyla / Pyroscope eBPF**, **Pixie**, além de **`perf`** e **`bpftrace`**) capturam stacks de kernel e user-space de fora do processo.
- **Diagnóstico ao vivo sem restart:** o **Arthas** (com comandos como `trace`, `watch`, `stack`, `thread -n` e `profiler`) permite inspecionar argumentos, retornos e gargalos de métodos específicos em uma JVM rodando sem reiniciar o processo, complementando os utilitários embutidos do JDK (`jcmd`, `jstat`, `jstack`).
- **Rede de segurança para OOM e GC em produção:** nenhum container deve subir sem captura automática em caso de colapso de heap (`-XX:+HeapDumpOnOutOfMemoryError`, `-XX:HeapDumpPath=/dumps/heap.hprof` apontando para um volume persistente, e `-XX:+ExitOnOutOfMemoryError` para o orquestrador reciclar o pod rápido), combinada com rotação de logs de GC (`-Xlog:gc*:file=/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=20M`) para análise posterior em ferramentas como **GCEasy** ou **GCViewer**.
- **Orquestração de laboratório e regressão contínua:** quando os benchmarks saem do notebook e vão para máquinas dedicadas, orquestradores como o **qDup** automatizam execuções remotas reproduzíveis, enquanto repositórios de resultados como o **Horreum** armazenam séries históricas e detectam regressões automaticamente a cada commit.
- **Observabilidade distribuída, APM e banco de dados:** nenhum profiler de JVM vai resolver uma query sem índice ou uma chamada HTTP externa travada. **OpenTelemetry** (traces distribuídos no **Grafana Tempo** ou **Jaeger**, métricas e logs), **Micrometer + Prometheus / VictoriaMetrics / Mimir + Grafana** (a demo já expõe `/q/metrics` e `/q/health/ready`, e **exemplars** ligam diretamente o p99 do gráfico ao `traceId`), APMs completos (**Dynatrace**, **New Relic**, **Instana**) e análise direta de banco (**`EXPLAIN ANALYZE`**, `pg_stat_statements`) fecham o ciclo. Do lado dos agentes, MCPs de Prometheus, Grafana e PostgreSQL permitem cruzar um pico de latência no endpoint Java com uma query lenta no mesmo raciocínio.
- **Visualização e comparação de flamegraphs:** além do HTML nativo do `async-profiler`, visualizadores como **[`speedscope`](https://github.com/jlfwong/speedscope)** e **differential flamegraphs** ajudam a comparar o antes e o depois de uma mudança em um único gráfico.

## Para reproduzir localmente

Todo o código do serviço de exemplo, os scripts de carga, profiling, NMT, TTFR, `pidstat`, JMH e a configuração de MCPs estão na branch `main` em [`quarkus/profiling-toolbox`](https://github.com/omatheusmesmo/demos/tree/main/quarkus/profiling-toolbox).

Com Java 25, JBang e Node.js instalados:

```bash
make test
make setup
make measure TOOL=startup
make run
DURATION=10 make profile TOOL=all
make stop
```

Depois disso, os arquivos estarão em `artifacts/`, prontos para você abrir no navegador/JMC/MAT ou apontar seu agente via MCP para investigar junto.

## Recursos

### Usados na demo e neste artigo

**MCPs configurados no `.mcp.json`:**

- [Jafar MCP](https://github.com/btraceio/jafar) (executado via `jbang jafar-mcp@btraceio --stdio` sobre `toolbox.jfr` com `jfr_diagnose`, `jfr_use`, `jfr_tsa`, `jfr_compare` e suporte a HPROF/pprof/OTLP)
- [jvm-heap-dump-mcp](https://github.com/Djaler/jvm-heap-dump-mcp) (registrado como `memory-analyzer` via `npx -y jvm-heap-dump-mcp`, executado sobre `leak.hprof` com `open_heap_dump`, `get_leak_suspects` e `get_dominator_tree`)

**Ferramentas executadas localmente:**

- [async-profiler](https://github.com/async-profiler/async-profiler) (`asprof` para `cpu.html`, `alloc.html` e `lock.html`, e `-agentpath` em `event=wall` para `startup.html`)
- [Hyperfoil](https://hyperfoil.io) (`jbang wrk2@hyperfoil` para carga em modelo aberto e harness compartilhado em `make bench`)
- [Quarkus JFR](https://quarkus.io/guides/jfr) (extensão `quarkus-jfr` + utilitários `jcmd` e `jfr` do JDK para eventos `quarkus.Rest`, `VirtualThreadPinned` e `profiling.toolbox.*`)
- [Eclipse MAT](https://eclipse.dev/mat) (motor por trás do `memory-analyzer` MCP e análise batch de `leak.hprof`)
- [OpenJDK JMH](https://github.com/openjdk/jmh) (`SignatureVerifierBenchmark` comparando `perCallDigest` e `reusedDigest`)
- [JBang](https://jbang.dev) (execução direta do `wrk2@hyperfoil` e do `jafar-mcp@btraceio`)

**Configurados na demo (exigem cluster ou infra externa):**

- [Cryostat](https://cryostat.io) (documentado em `docs/cryostat.md` para coleta JFR em pods Kubernetes)
- [qDup](https://github.com/Hyperfoil/qDup) e [Horreum](https://github.com/Hyperfoil/Horreum) (`lab/qdup.yaml` e `scripts/horreum.sh` prontos para laboratório remoto e regressão contínua)

**Código-fonte da demo:**

- [`omatheusmesmo/demos` (`quarkus/profiling-toolbox`)](https://github.com/omatheusmesmo/demos/tree/main/quarkus/profiling-toolbox)

### Outras ferramentas de produção e visualização

- [Grafana Pyroscope](https://grafana.com/oss/pyroscope/) e [Parca](https://www.parca.dev) (continuous profiling em produção e via eBPF)
- [Arthas](https://arthas.aliyun.com/en/) (diagnóstico ao vivo em JVMs sem reiniciar o processo)
- [OpenTelemetry](https://opentelemetry.io) (traces distribuídos, métricas, logs e exemplars)
- [speedscope](https://github.com/jlfwong/speedscope) (visualizador interativo de flamegraphs)
