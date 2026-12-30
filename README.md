# Instalação de plugins no Codex e no Antigravity

Este repositório reúne instruções e arquivos de configuração para instalar plugins e skills no Codex e no Antigravity (Google Gemini CLI).

## Codex

Os guias passo a passo estão na pasta [`Codex`](Codex/):

- [Ponytail](Codex/INSTALAR_PONYTAIL.md)
- [Graphify](Codex/INSTALAR_GRAPHIFY.md)
- [Agent Skills](Codex/INSTALAR_AGENT_SKILLS.md)
- [Document Project](Codex/INSTALAR_DOCUMENT_PROJECT.md)

Abra o guia do plugin que deseja instalar e execute os comandos indicados no PowerShell. Alguns guias definem `CODEX_HOME` para `C:\Users\<USUARIO>\.codex`; substitua `<USUARIO>` pelo nome da sua conta do Windows.

## Antigravity

A configuração está no arquivo [`Antigravity/config.zip`](Antigravity/config.zip). Para instalá-la no Windows:

1. Feche o Antigravity e qualquer sessão do Gemini CLI que esteja em execução.
2. Descompacte `config.zip`. O arquivo contém uma pasta chamada `config`.
3. Copie o conteúdo de dentro dessa pasta para `C:\Users\<USUARIO>\.gemini\`, substituindo `<USUARIO>` pelo nome da sua conta do Windows. O destino final deve conter, por exemplo, as pastas `plugins` e `skills` e os arquivos de configuração diretamente dentro de `.gemini`.
4. Se o Windows perguntar se deseja mesclar pastas ou substituir arquivos, confirme para aplicar a configuração. Se já houver configurações próprias em `.gemini`, faça uma cópia de segurança antes de substituir arquivos com o mesmo nome.
5. Abra novamente o Antigravity/Gemini CLI para carregar as configurações.

> **Importante:** copie o conteúdo da pasta `config` para `.gemini`; não deixe os arquivos dentro de um caminho adicional como `.gemini\config\`.

## Estrutura

```text
.
├── AGENTS.md
├── Antigravity/
│   ├── GEMINI.md
│   └── config.zip
├── Codex/
│   ├── INSTALAR_AGENT_SKILLS.md
│   ├── INSTALAR_DOCUMENT_PROJECT.md
│   ├── INSTALAR_GRAPHIFY.md
│   └── INSTALAR_PONYTAIL.md
└── README.md
```

## Mapa do repositório

O repositório reúne instruções e pacotes de configuração. `AGENTS.md` define orientações para agentes no repositório; `Antigravity/GEMINI.md` descreve as orientações do JBot para o Antigravity. Os guias em `Codex/` explicam instalações independentes, e `Antigravity/config.zip` reúne arquivos de configuração para o Antigravity/Gemini CLI. A referência técnica está em [`TECHNICAL_README.md`](TECHNICAL_README.md).

```text
AGENTS.md             → instruções do agente para este repositório
README.md             → índice e instalação dos pacotes
TECHNICAL_README.md   → estrutura e manutenção do repositório
Antigravity/GEMINI.md → instruções do JBot para Antigravity/Gemini CLI
Antigravity/config.zip → pacote de configuração para Antigravity/Gemini CLI
Codex/                → guias independentes de instalação
```
