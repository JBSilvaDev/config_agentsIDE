## O que o Graphify pode fazer

O Graphify mapeia o código e os documentos de um projeto como um grafo consultável. Ele ajuda a explicar componentes e dependências, encontrar relações entre arquivos e traçar caminhos entre partes do sistema. No Codex, use $graphify . para analisar o projeto atual. O resultado inclui graph.html, GRAPH_REPORT.md e graph.json em graphify-out/. A extração estrutural do código é local; a análise semântica de documentos e mídia pode usar o modelo configurado no assistente.

# Instalar Graphify no Codex

Este guia registra a instalação do Graphify CLI e da skill para o Codex neste computador.

## Pré-requisitos instalados

- `uv` 0.14.0, instalado pelo WinGet (`astral-sh.uv`).
- Python 3.14.11, instalado e gerenciado pelo `uv`. O Graphify declara suporte a Python 3.11.5–3.14.

## Passo a passo

1. Instale o `uv` no Windows, se ainda não estiver instalado:

   ```powershell
   winget install --id astral-sh.uv --exact
   ```

2. Instale o Python 3.14 gerenciado pelo `uv`:

   ```powershell
   uv python install 3.14
   ```

3. Instale o pacote oficial `graphifyy` em um ambiente isolado:

   ```powershell
   uv tool install --python 3.14 graphifyy
   ```

   O pacote PyPI chama-se `graphifyy` (com dois `y` no final); o comando instalado chama-se `graphify`.

4. Registre a skill para o Codex:

   ```powershell
   graphify install --platform codex
   ```

5. Coloque o diretório de ferramentas do `uv` no PATH do shell:

   ```powershell
   uv tool update-shell
   ```

   Feche e abra o terminal para aplicar a atualização do PATH.

6. Se `graphify` ainda não for reconhecido, adicione a pasta padrão de executáveis do `uv` (`%USERPROFILE%\.local\bin`) ao PATH do usuário. Execute no PowerShell:

   ```powershell
   $graphifyBin = Join-Path $env:USERPROFILE '.local\bin'
   $userPath = [Environment]::GetEnvironmentVariable('Path', 'User')
   $pathEntries = @($userPath -split ';' | Where-Object { $_ })

   if (-not ($pathEntries | Where-Object { $_.TrimEnd('\\') -ieq $graphifyBin.TrimEnd('\\') })) {
       [Environment]::SetEnvironmentVariable('Path', (($pathEntries + $graphifyBin) -join ';'), 'User')
   }

   $env:Path = "$graphifyBin;$env:Path"
   ```

   Feche e abra o terminal para que novos processos usem o PATH atualizado. A última linha atualiza também a sessão atual.

## Resultado desta instalação

- Graphify CLI: `0.9.138`.
- Executáveis: `graphify` e `graphify-mcp`, em `C:\Users\<User>\.local\bin`.
- Skill do Codex: `C:\Users\<User>\.codex\skills\graphify\SKILL.md`.
- O instalador e a CLI foram executados com sucesso. Ainda não foi gerado um grafo do projeto.

## Como usar no Codex

Depois de abrir uma sessão nova do Codex, invoque a skill para criar o grafo deste projeto:

```text
$graphify .
```

O comando gera a pasta `graphify-out/` no projeto, com `graph.html`, `GRAPH_REPORT.md` e `graph.json`. A leitura estrutural do código é local; a análise semântica de documentos e mídia pode chamar o modelo configurado pelo assistente.

## Referência

- Repositório: <https://github.com/Graphify-Labs/graphify>
- Pacote PyPI oficial: <https://pypi.org/project/graphifyy/>
