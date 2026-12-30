## O que o Ponytail pode fazer

O Ponytail orienta o agente a resolver tarefas de desenvolvimento com a menor mudança completa possível: entender o código envolvido, evitar abstrações e dependências desnecessárias e manter validações e tratamento de erros relevantes. Você pode pedir uma tarefa normalmente com Ponytail ativo, escolher o nível com /ponytail lite, /ponytail full ou /ponytail ultra, e voltar ao modo normal dizendo normal mode ou stop ponytail.

# Instalar o plugin Ponytail no Codex

Este guia registra a instalação feita neste computador usando o terminal PowerShell.

## Pré-requisito

O comando `codex` precisa estar disponível no `PATH`. Neste ambiente, o Codex não encontrou automaticamente a pasta de configuração, então definimos `CODEX_HOME` para a pasta existente do usuário:

```powershell
$env:CODEX_HOME = 'C:\Users\julianobs\.codex'
```

## Passo a passo

1. Abra um terminal PowerShell.

2. Defina a pasta de configuração do Codex:

   ```powershell
   $env:CODEX_HOME = 'C:\Users\julianobs\.codex'
   ```

3. Adicione o marketplace Ponytail:

   ```powershell
   codex plugin marketplace add DietrichGebert/ponytail
   ```

4. Instale o plugin a partir do marketplace:

   ```powershell
   codex plugin add ponytail@ponytail
   ```

## Resultado

Os dois comandos foram concluídos com sucesso. O marketplace foi registrado como `ponytail` e o plugin instalado como `ponytail` (versão `5.4.0`) sob a pasta de plugins do Codex.

Para usar o plugin nesta conversa, tente mencioná-lo pelo nome. Se ele não estiver disponível, abra uma nova sessão do Codex para carregar a instalação.
