# Instalação de plugins no Codex e no Antigravity

Este repositório reúne instruções e arquivos de configuração para instalar plugins e skills no Codex e no Antigravity (Google Gemini CLI).

## Codex

Os guias passo a passo estão na pasta [`Codex`](Codex/):

- [Ponytail](Codex/INSTALAR_PONYTAIL.md)
- [Graphify](Codex/INSTALAR_GRAPHIFY.md)
- [Agent Skills](Codex/INSTALAR_AGENT_SKILLS.md)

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
├── Antigravity/
│   └── config.zip
├── Codex/
│   ├── INSTALAR_AGENT_SKILLS.md
│   ├── INSTALAR_GRAPHIFY.md
│   └── INSTALAR_PONYTAIL.md
└── README.md
```

## Mapa do repositório

O repositório é um pacote de documentação e configuração. Os três guias em `Codex/` descrevem instalações independentes; este README os reúne em um índice. `Antigravity/config.zip` é o pacote de configuração para o Antigravity.

```text
README.md
├── Codex/INSTALAR_PONYTAIL.md       → instalar e usar Ponytail
├── Codex/INSTALAR_GRAPHIFY.md       → instalar e usar Graphify
├── Codex/INSTALAR_AGENT_SKILLS.md   → instalar e usar Agent Skills
└── Antigravity/config.zip           → configuração de plugins e skills
```

O Graphify foi executado neste repositório. Ele detectou quatro documentos e nenhum arquivo de código; a extração semântica automática não foi concluída porque não há um backend de modelo configurado neste ambiente. O modo `--code-only` também não produz um grafo para este repositório, pois não há código-fonte. Portanto, o mapa acima resume as relações diretamente documentadas nos arquivos, sem alegar que foi gerado um `graph.json` completo.
