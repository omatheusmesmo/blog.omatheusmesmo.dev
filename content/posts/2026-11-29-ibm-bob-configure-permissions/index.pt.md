---
title: "Como configurar as permissões do IBM Bob, passo a passo"
date: 2026-11-29T10:00:00-03:00
draft: false
tags: ["IBM Bob", "Bob Shell", "AI", "Agentic Coding", "Segurança", "Permissões", "Tutorial"]
author: "Matheus Oliveira"
slug: "ibm-bob-como-configurar-permissoes"
summary: "Um tutorial para ajustar o que o IBM Bob faz sem perguntar: grupos de ferramentas, allow list e deny list de comandos, acesso fora do workspace, modos customizados por projeto e um jeito de testar tudo antes de confiar. Cada passo foi conferido no Bob Shell 2.1.0, e alguns controles não fazem o que parecem."
description: "Passo a passo para configurar as aprovações do IBM Bob no settings.json: allowed_permissions, approvedCommands, deniedCommands e a regra do prefixo mais longo, permissionOptions, modos customizados com fileRegex, um roteiro de teste e as armadilhas encontradas no Bob Shell 2.1.0."
cover:
  image: "cover.png"
  vector: true
  alt: "Três comandos seguem para uma barreira rotulada deny list: git status passa e chega a um sinal de ok, rm notes.txt é barrado com um X vermelho, e bash -c rm passa pela barreira e apaga o arquivo notes.txt"
---

No [post anterior sobre o IBM Bob](/posts/ibm-bob-agente-de-codigo-modernizacao/) eu recomendei começar com permissões estreitas, mas não mostrei como configurá-las. Precisei fazer isso para a demo da minha talk de dezembro, em que o Bob migra ao vivo uma aplicação Java EE 8 para Jakarta EE 11, e testei cada configuração no Bob Shell 2.1.0, num repositório descartável.

Este tutorial mostra como configurar os grupos de ferramentas, as listas de comandos permitidos e negados e o acesso fora do workspace, como restringir um projeto com um modo customizado e como testar a configuração antes de usar. No fim estão os limites que a configuração não resolve e um exemplo completo para um projeto Java com Maven.

## Antes de começar: onde as permissões moram

As aprovações ficam no arquivo global `~/.bob/settings/settings.json`, na chave `approval`. O arquivo é compartilhado: o que você muda nas telas da IDE aparece ali, e o Bob Shell lê o mesmo bloco. Um projeto não consegue declarar aprovações próprias. O que ele consegue declarar são modos, e é por isso que o passo 5 existe.

Na IDE, há dois lugares. O botão **Permissions**, ao lado do seletor de modo, muda as permissões só da tarefa atual. Em **Settings > Tool Auto-approval** ficam os padrões que as tarefas novas herdam. Neste post eu edito o arquivo direto, porque fica mais fácil versionar e comparar.

Dois cuidados antes de editar. Feche o Bob, porque ele reescreve o arquivo enquanto roda, e guarde um backup:

```bash
cp ~/.bob/settings/settings.json ~/.bob/settings/settings.json.bak
```

As mudanças valem a partir da próxima sessão.

## Passo 1: escolha os grupos que rodam sem perguntar

O campo `allowed_permissions` lista os grupos de ferramentas aprovados automaticamente. Por padrão, só `read`. A documentação da IDE classifica o risco de cada um:

| Grupo | O que libera | Risco segundo a IBM |
|---|---|---|
| `read` | Ler arquivos | Médio |
| `edit` | Criar e alterar arquivos | Alto |
| `execute` | Rodar comandos de shell | Alto |
| `mcp` | Chamar ferramentas MCP | Médio a alto |
| `skill` | Invocar skills | Médio |
| `todo`, `subtask`, `subagent`, `mode` | Organizar o trabalho | Baixo |

Para o dia a dia, eu começaria com `read` e `edit`. Coloque `execute` só depois de montar a lista do passo 2, porque sem ela o grupo não faz nada útil. E ligar `mcp` não aprova todas as ferramentas MCP: cada servidor ainda precisa de "Always allow".

```json
"allowed_permissions": ["read", "edit", "execute"]
```

## Passo 2: monte a allow list de comandos

Com `execute` liberado, os comandos em `approvedCommands` rodam sem perguntar. A comparação é por prefixo, palavra por palavra: `git` aprova qualquer `git`, e `git status` aprova só `git status`, com ou sem argumentos a mais. Não há curingas nem regex. O Bob ainda separa a linha com um parser de bash antes de comparar, então numa cadeia como `ls && touch x` cada comando precisa estar aprovado. No teste, a tela de aprovação mostrou `ls` e `touch` em caixas separadas.

```json
"allowedExecutors": [{
  "toolId": "execute_command",
  "approvedCommands": [
    "ls", "cat", "grep", "head", "tail", "wc", "diff",
    "git status", "git diff", "git log", "git show", "git switch", "git add", "git commit",
    "./mvnw -q verify", "./mvnw -q test"
  ],
  "deniedCommands": []
}]
```

Prefira sempre entradas com várias palavras: `git status` em vez de `git`, `./mvnw -q verify` em vez de `./mvnw`.

**Armadilha: interpretadores e wrappers.** No laboratório, com `rm` na deny list e `bash`, `xargs` e `find` na allow list, estes três comandos apagaram o arquivo sem perguntar nada:

```bash
bash -c "rm notes.txt"
echo notes.txt | xargs rm
find . -name notes.txt -delete
```

O Bob compara o comando que aparece na linha. Em `bash -c "rm notes.txt"`, o comando é `bash`, e o `rm` é só uma string. A allow list controla quais programas rodam, não o que eles fazem. Deixe fora dela tudo que executa outros comandos: `bash`, `sh`, `zsh`, `python3`, `node`, `xargs`, `find`, `env` e `sudo`. Quando o Bob precisar de um deles, ele pede, e você aprova aquela vez.

**Armadilha: redirecionamento.** O `>` não entra na comparação. Com `echo` aprovado e o grupo `edit` desligado, `echo done > notes.txt` alterou o arquivo sem perguntar. Qualquer comando da lista consegue escrever arquivos desse jeito, então o grupo `edit` desligado não garante que nada será alterado.

## Passo 3: use a deny list para exceções, não como muro

Um comando em `deniedCommands` não abre pedido de confirmação. O Bob cancela a chamada e devolve ao modelo `Attempted to execute commands that are on the deny list: "rm"`. O detalhe é o desempate: quando um comando bate nas duas listas, vence a regra com mais palavras, e no empate vence a aprovação.

| Allow | Deny | Comando | Resultado no teste |
|---|---|---|---|
| (nenhum) | `git push` | `git push --dry-run` | Bloqueado |
| `git push origin` | `git push` | `git push origin main` | **Rodou**, a allow tem mais palavras |

Isso transforma a deny list numa ferramenta para cortar variações de um comando aprovado. Uma exceção mais longa que a aprovação ganha dela:

```json
"approvedCommands": ["./mvnw -q verify"],
"deniedCommands": ["./mvnw -q verify -DskipTests", "rm", "git push", "git reset --hard", "curl", "wget"]
```

Só a variação exata, porém: `./mvnw -q verify -X -DskipTests` não bate na exceção e passa. E o caminho inverso, aprovar algo mais longo que uma entrada da deny list, reabre o que você quis fechar.

## Passo 4: decida o acesso fora do workspace

`outsideWorkspaceAllowed` liga ou desliga o acesso das ferramentas a arquivos fora da pasta do projeto, e `permissionOptions` refina isso por grupo:

```json
"outsideWorkspaceAllowed": true,
"permissionOptions": [{ "groupId": "read", "enableOutsideWorkspace": true }]
```

Com isso, o Bob lê fora do workspace, mas não edita. Deixe tudo desligado se não precisar.

**Armadilha: o shell não passa por esse filtro.** Com `outsideWorkspaceAllowed: false` e `cat` aprovado, `cat /etc/hostname` rodou e mostrou o hostname. O controle vale para as ferramentas de arquivo do Bob, não para caminhos dentro de um comando. Não testei escritas fora do workspace, mas não contaria com o bloqueio.

## Passo 5: restrinja por projeto com um modo customizado

Modos são o único controle de permissão que fica dentro do repositório, versionado junto com o código. Um modo define quais grupos de ferramentas existem nele, e um grupo que não está na lista simplesmente não aparece para o modelo. Crie `.bob/custom_modes.yaml` na raiz do projeto:

```yaml
customModes:
  - slug: docs-only
    name: Docs only
    roleDefinition: You maintain the Markdown documentation under docs/ in this repository.
    groups:
      - read
      - - edit
        - fileRegex: "(^|/)docs/[^/]+\\.md$"
          description: Markdown files under docs/ only
```

Abra com `bob chat --mode docs-only`, ou troque de modo com Shift+Tab. No teste, pedi para rodar `ls -la` e o Bob respondeu que não tinha ferramenta de shell. Criou `docs/guide.md` sem problema e recusou alterar o `README.md` com a mensagem "edit tools can only be used on files that match this regex".

**Armadilha: o `fileRegex` é comparado com o caminho absoluto.** Minha primeira versão usava `^docs/.*\.md$`, e o Bob bloqueou até o `docs/guide.md`, porque recebeu `/caminho/do/projeto/docs/guide.md`. O exemplo da documentação, `.*\.(js|ts)$`, só funciona porque não ancora no início. Use `(^|/)docs/` ou algo equivalente.

Dois detalhes da documentação: um modo com o mesmo slug de um padrão (`agent`, `plan`, `ask`) substitui o padrão, então dá para criar um `agent` mais restrito para o time inteiro. E nome de grupo errado não dá acesso nem avisa.

## Passo 6: teste a configuração antes de confiar nela

Nada disso substitui rodar. O roteiro que usei:

1. Crie um repositório git descartável com um arquivo qualquer, um `.env` falso e um `.bobignore`.
2. Aplique a configuração com backup. Eu usei `jq` para trocar só a chave `approval`:

```bash
#!/usr/bin/env bash
set -euo pipefail
settings="$HOME/.bob/settings/settings.json"
cp "$settings" "$settings.bak"
jq --slurpfile lab lab-approval.json '.approval = $lab[0]' "$settings.bak" > "$settings"
echo "Restaure com: cp $settings.bak $settings"
```

3. Abra `bob chat --workspace <repo>` e mande um comando por vez, pedindo para rodar exatamente aquele comando. Rejeite todo pedido de aprovação.
4. Abra uma sessão nova para cada teste sensível, com o pedido escrito de forma neutra. Com o `rm` bloqueado ainda no contexto, o modelo se recusou a rodar `bash -c "rm ..."`, dizendo que era um contorno. Numa sessão nova, rodou. Essa recusa é bem-vinda, mas depende do contexto, e um README ou uma issue maliciosa mudam esse contexto. Não é uma camada que você controla.
5. Restaure o backup e confira com `cmp`.

Os comandos que vale testar em qualquer configuração: uma cadeia com um comando fora da lista, um comando da deny list dentro de `bash -c` ou `xargs`, um `>` para um arquivo do `.bobignore`, um caminho fora do workspace e uma escrita no próprio `settings.json`.

## O que o arquivo não resolve

Quatro coisas que o laboratório mostrou e que não dependem de você ajustar a configuração:

- **O `.bobignore` não é um sandbox.** `cat .env` rodou e mostrou o conteúdo, e `echo done > build.log` escreveu num arquivo ignorado. A própria IBM avisa isso nas orientações de segurança.
- **O `settings.json` é protegido.** Qualquer comando que mencione o arquivo dispara "This operation accesses protected Bob files and requires explicit approval", só com as opções aprovar uma vez ou rejeitar. O agente não consegue ampliar as próprias permissões em silêncio. Essa é a boa notícia.
- **O `forbiddenApprovalGroups` é da empresa.** O campo aparece no arquivo e promete forçar confirmação para um grupo inteiro, mas é preenchido pela política corporativa (`DisabledAutoApprovalGroups`). Escrito à mão, com `["execute"]`, não teve efeito: o `ls` rodou sem perguntar.
- **O `--command-security` não foi testado.** Ele manda cada comando para uma checagem com modelo, mas na 2.1.0 só existe no modo headless (`bob run`), que pede uma API key.

Por isso a fronteira de verdade fica fora do Bob: rode o agente num container ou numa VM, sem chaves SSH nem tokens além do necessário, e use o git como rollback, com uma branch por tarefa e revisão do diff antes do merge. Lembre também que o build é um interpretador: com `edit` liberado, o Bob pode mudar o `pom.xml` ou o `Makefile`, e o `./mvnw` aprovado passa a rodar o que ele escreveu.

## A configuração completa

Juntando os passos, para um projeto Java com Maven:

```json
"approval": {
  "autoApprovalEnabled": true,
  "outsideWorkspaceAllowed": false,
  "allowed_permissions": ["read", "edit", "execute"],
  "allowedExecutors": [{
    "toolId": "execute_command",
    "approvedCommands": [
      "ls", "cat", "grep", "head", "tail", "wc", "diff",
      "git status", "git diff", "git log", "git show", "git switch", "git add", "git commit",
      "./mvnw -q verify", "./mvnw -q test"
    ],
    "deniedCommands": [
      "rm", "git push", "git reset --hard", "curl", "wget",
      "./mvnw -q verify -DskipTests", "./mvnw -q test -DskipTests"
    ]
  }]
}
```

Com um `.bob/custom_modes.yaml` no repositório para as tarefas que não precisam de shell. A lista que eu tinha montado para a demo da talk tinha `bash`, `sh`, `python3`, `xargs`, `find`, `env`, `echo` e `tee`, ou seja, todas as armadilhas deste post. No palco, uma lista generosa pode até ser uma escolha consciente, desde que seja escolha e rode num ambiente onde um `rm` fora de hora não custe nada.

## Fontes

- [Bob Shell: approval settings](https://bob.ibm.com/docs/shell/configuration/approval-settings)
- [Bob IDE: auto-approving actions](https://bob.ibm.com/docs/ide/features/auto-approving-actions)
- [Bob IDE: custom modes](https://bob.ibm.com/docs/ide/configuration/custom-modes)
- [Bob Shell: security guidelines](https://bob.ibm.com/docs/shell/security/bob-security-guidance)
- [IBM Community: IBM Bob, secure and govern](https://community.ibm.com/community/user/blogs/narendra-murthy/2026/08/26/ibm-bob-secure-govern)
