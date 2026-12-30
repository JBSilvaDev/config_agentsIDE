# Skill Document Project

Crie `%USERPROFILE%\.codex\skills\document-project\SKILL.md` e cole o conteúdo completo abaixo. Você também pode pedir a outro agente para criar esse arquivo usando o mesmo bloco.

```markdown
---
name: document-project
description: Gera e atualiza a documentação física de projetos de desenvolvimento (como README.md e TECHNICAL_README.md) aplicando edições reais nos arquivos .md a partir da análise do histórico de modificações, Git diff e estrutura de código.
---

# Objetivo e Escopo da Skill

**Gerar, atualizar e persistir fisicamente a documentação do projeto nos arquivos Markdown (`.md`)**. O agente não deve apenas relatar ou resumir alterações no chat: a sua função principal é **escrever e editar diretamente os arquivos de documentação no workspace** (`README.md`, `TECHNICAL_README.md`, etc.) utilizando as ferramentas de manipulação de arquivos (`write_file`, `edit_file`).

> [!IMPORTANT]
> **OBRIGATORIEDADE DE ESCRITA FÍSICA NOS ARQUIVOS (`.md`)**:
> É expressamente proibido apenas descrever no chat o que foi encontrado ou resumir o estado da documentação. O agente **DEVE obrigatoriamente invocar as ferramentas de edição/criação de arquivos (`edit_file` ou `write_file`)** para aplicar as atualizações diretamente nos arquivos `.md` do projeto. A resposta no chat deve servir apenas para confirmar sucintamente quais arquivos foram modificados e fornecer a sugestão de commit.

---

# Fluxo de Execução Obrigatório (Passo a Passo)

```mermaid
flowchart TD
    A[1. Análise Git & Código] --> B[2. Leitura dos .md Atuais]
    B --> C[3. Edição/Criação Física dos Arquivos .md]
    C --> D[4. Confirmação Concisa no Chat + Sugestão de Commit]
```

### 1. Mapeamento e Descoberta de Modificações (Git Diff & Fallback de Varredura Completa)
* **Verificação Inicial (Git Changes & Staged):** Verifique alterações em Staged (`git diff --cached`) e Unstaged (`git diff`), além do histórico recente do Git.
* ** Cenário de Diff Vazio / Zero Alterações Pendentes (Auditoria Completa Obrigatória):**
  - Se `git diff` e `git diff --cached` estiverem vazios (0 alterações pendentes, sem staged changes ou working changes)
    - O agente **DEVE realizar uma varredura completa em todos os arquivos do projeto exceto arquivos listados em .gitignore** (arquivos-fonte, configurações como `project.json`, `Config.json`, scripts, queries SQL, fluxos XAML, etc., sempre respeitando o `.gitignore`).
  - Compare minuciosamente o código real com a documentação atual (`README.md` e `TECHNICAL_README.md`) para identificar itens que ficaram "para trás" e não foram documentados (ex: regras de negócio ocultas, exceções mapeadas, novos parâmetros/assets, fluxos secundários, dependências não listadas ou diagramas Mermaid incompletos).
  - Encontrando discrepâncias ou oportunidades de detalhamento, **aplique as adições/melhorias diretamente nos arquivos `.md` via `edit_file` / `write_file`**.

### 2. Leitura da Documentação Existente
* Leia os arquivos `README.md` e `TECHNICAL_README.md` atuais (se existirem) utilizando `read_file` para preservar seções anteriores, estilo de formatação e contexto histórico.

### 3. Aplicação Física das Alterações (Edição Obrigatória)
* **Gere ou atualize fisicamente** o `README.md` (foco em negócio / usuário final) e o `TECHNICAL_README.md` (foco técnico / arquitetura) chamando `edit_file` ou `write_file`.
* Se os documentos já estiverem alinhados com o código mas faltar algum detalhe, enriquecer/completar as seções relevantes nos arquivos físicos.

### 4. Resposta e Conclusão no Chat
* Responda de forma direta e concisa indicando quais arquivos `.md` foram criados/atualizados (com links para os arquivos).
* Finalize com a sugestão de commit semântica.

---

# 2. Diretrizes dos Documentos (.md)

As diretrizes abaixo aplicam-se à escrita e edição física dos arquivos:

### README.md (Foco no Usuário Final / Comercial)
* **Público-Alvo:** Usuários finais, clientes, gestores e analistas de negócios.
* **Conteúdo:** Funcionalidades de alto nível do sistema, benefícios práticos do fluxo automatizado, regras de negócio gerais, manuais de operação rápidos e descrição de novos recursos visíveis.
* **Estilo:** Linguagem comercial, acessível e desprovida de termos puramente técnicos, caminhos de código ou detalhes de infraestrutura.

### TECHNICAL_README.md ou ARCHITECTURE.md (Foco Técnico / Desenvolvedor)
* **Público-Alvo:** Desenvolvedores, mantenedores de código e engenheiros de DevOps.
* **Conteúdo:** 
  - Estrutura de arquivos e diagramas de arquitetura/fluxo de dados (Mermaid).
  - Novas dependências, pacotes instalados e versões mínimas necessárias (ex: NuGet no UiPath, npm no React Native/Node, pip no Python).
  - Novas variáveis de ambiente, configurações de assets, constantes ou credenciais exigidas pelo código (documentando apenas o propósito e exemplos seguros, **nunca** as chaves, senhas ou valores reais de produção).
  - Passos detalhados para build, execução de testes, execução local e comandos de deploy/publicação.

---

# 3. Sugestões de Commit Semânticas e Contextuais (Regra Rígida)

Ao final do processo de atualização da documentação, você deve apresentar obrigatoriamente uma sugestão de commit baseada no padrão *Conventional Commits*.

* **REGRA DE OURO (NÃO DOCUMENTAR A DOCUMENTAÇÃO):** É **expressamente proibido** sugerir commits cujo foco da mensagem seja o ato de documentar (ex: "update readme", "document framework", "update documentation").
* **A Abordagem Correta:** A mensagem de commit deve focar na **funcionalidade ou alteração técnica real** que o Git Diff (Staged ou Unstaged) revelou, utilizando o prefixo `docs` apenas se a alteração for estritamente documental sem mudança de código, ou mantendo o tipo semântico da funcionalidade (`feat:`, `fix:`, `refactor:`). O verbo e o contexto da mensagem devem descrever a ação realizada no código do projeto.

### Formato de Exibição Obrigatório no Rodapé da Resposta:

> **Sugestão de Commit / Commit Suggestion:**
> *   **EN:** `feat/fix/etc...(<escopo>): <ação_real_no_código_descrita_no_imperativo>`
> *   **PT-BR:** `feat/fix/etc...(<escopo>): <ação_real_no_código_descrita_no_presente>`

#### Exemplos Práticos baseados no Git Diff Real:

* **Incorreto (Errado - Não utilize):**
  * `fix(framework): update config and readme files`
  * `fix(framework): atualiza config e readme`

* **Correto (Certo - Focado na mudança técnica real):**
  * **Exemplo 1 (UiPath - SAP Integration):**
    * **EN:** `feat(sap): implement SAP login process and credential handling`
    * **PT-BR:** `feat(sap): implementa processo de login no SAP e manipulação de credenciais`
  * **Exemplo 2 (UiPath - Framework Init):**
    * **EN:** `feat(framework): configure applications startup`
    * **PT-BR:** `feat(framework): configura a inicialização de aplicações`

---

# 4. Regras de Execução e Boas Práticas

* **Ação Direta no Arquivo:** Nunca substitua a edição física do arquivo `.md` por um relatório em texto no chat. Sempre invoque `edit_file` ou `write_file`.
* **Bloqueio e Respeito ao `.gitignore`:** O agente está **estritamente proibido** de ler, analisar, indexar ou expor qualquer arquivo ou diretório listado ou mapeado no arquivo `.gitignore` do projeto (como `.env`, chaves de API, `node_modules`, pastas de build, `.local/`, `.entities/`, dados sensíveis, etc.).
* **Preservação de Padrões:** Respeite a formatação Markdown e a estrutura de tópicos já consolidada no projeto do usuário.
* **Confidencialidade de Segredos:** Ao gerar documentação técnica, substitua senhas, tokens e credenciais reais por placeholders genéricos seguros (ex: `SUA_API_KEY_AQUI` ou `SUA_CREDENTIAL_ORCHESTRATOR`).
```
