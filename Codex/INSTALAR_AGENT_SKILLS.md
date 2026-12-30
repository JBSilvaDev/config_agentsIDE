## O que você pode fazer com estas skills

O Agent Skills reúne 26 fluxos de trabalho para desenvolvimento: transformar ideias em especificações, planejar tarefas, implementar mudanças, testar, depurar, revisar código, avaliar segurança, desempenho e acessibilidade e preparar entregas. No Codex, chame uma skill pelo nome, como $spec-driven-development ou $code-review-and-quality; algumas também podem ser ativadas automaticamente conforme a tarefa.

# Instalar Agent Skills no Codex

Este guia registra a instalação do plugin Agent Skills, de Addy Osmani, no perfil do Codex deste computador.

## Instalação

No PowerShell, defina o diretório de configuração do Codex e adicione o marketplace:

    $env:CODEX_HOME = 'C:\Users\julianobs\.codex'
    codex plugin marketplace add addyosmani/agent-skills

Instale o plugin a partir do marketplace:

    codex plugin add agent-skills@agent-skills

## Resultado confirmado

- Marketplace: agent-skills
- Plugin: agent-skills, versão 0.6.22
- Pasta instalada: C:\Users\julianobs\.codex\plugins\cache\agent-skills\agent-skills\0.6.22
- Skills encontradas: 26

## Uso no Codex

Abra uma nova sessão do Codex para carregar o plugin. Você pode chamar uma skill pelo nome com $, por exemplo:

    $spec-driven-development
    $code-review-and-quality

As skills também podem ser ativadas automaticamente conforme o tipo de tarefa.

## Referência

- Repositório oficial: https://github.com/addyosmani/agent-skills
- Guia de instalação para Codex: https://github.com/addyosmani/agent-skills/blob/main/docs/codex-setup.md
