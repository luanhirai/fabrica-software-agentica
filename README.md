# Fábrica de software agêntica

Estudo de desenvolvimento de software com **agentes de IA especializados**. Cada agente cuida de uma etapa, da análise de requisitos aos testes, e uma pessoa aprova a especificação antes de o código ser escrito.

## Como funciona

```mermaid
flowchart LR
    A[Analista de requisitos] --> B{Aprovação humana}
    B --> C[Arquiteto]
    C --> D[Planejador]
    D --> E[Desenvolvedor]
    E --> F[Revisor de código]
    F --> G[QA]
    G --> H[Pull Request]
```

Um orquestrador distribui as tarefas entre os agentes. Há também um agente de documentação, que organiza os registros.

## Regras do processo

- A especificação vem antes do código e precisa de aprovação
- Cada funcionalidade é feita em uma branch própria
- As etapas são feitas em sequência e param se alguma falhar
- O trabalho termina em um Pull Request revisado

## Tecnologias

- **Agentes:** OpenAI Codex e GitHub Spec Kit
- **Aplicação de demonstração:** Node.js, Express e EJS

A aplicação é simples de propósito: mostra o IP e a hora do servidor e serve de base para testar o processo. As demandas da demonstração estão em [`prompts/demo.md`](prompts/demo.md).

## Como rodar a aplicação

```bash
git clone https://github.com/luanhirai/fabrica-software-agentica.git
cd fabrica-software-agentica
npm install
npm start
```

Abra `http://localhost:3000`.

Para usar os agentes, abra o projeto no Codex e siga o [`prompts/orquestrador.md`](prompts/orquestrador.md).

## Estrutura

```
AGENTS.md         Regras do projeto e do processo
.codex/agents/    Perfil de cada agente
.agents/skills/   Skills do GitHub Spec Kit
prompts/          Instruções do orquestrador e da demonstração
artifacts/        Modelos de registro das execuções
```

## Autor

Luan Hirai · [LinkedIn](https://br.linkedin.com/in/luan-hirai) · [GitHub](https://github.com/luanhirai)
