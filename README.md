# 🤖 DIO Agent

> Seu mentor com Inteligência Artificial para aprender mais e melhor na [DIO](https://dio.me).

O **DIO Agent** é um agente de IA que acompanha você na sua jornada de estudos. Ele conhece as experiências da DIO (Bootcamps, Formações, Cursos, Desafios e muito mais) e ajuda você a estudar, praticar e planejar a sua carreira.

Esta versão também apresenta uma especialização em **cibersegurança**, desenvolvida como parte do desafio de projeto da DIO.

---

## ✨ Três palavras para começar

- 🧠 **Agente de IA:** um chatbot responde perguntas. Um agente vai além: lê, planeja e executa passos para ajudar você a alcançar um objetivo.
- 🖥️ **Harness:** é o programa onde o agente roda.
- 🧩 **Skill:** é uma habilidade do agente, descrita em um guia passo a passo.

Esses e outros termos estão no [Glossário](docs/glossary.md).

---

## 🚀 Comece em 3 passos

### 1️⃣ Instale um harness

Recomendamos o **Google Antigravity**, mas qualquer harness compatível da lista funciona.

| Harness | Documentação oficial |
|---------|----------------------|
| Google Antigravity | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

### 2️⃣ Baixe o DIO Agent e abra no harness

- **Com Git:** `git clone https://github.com/digitalinnovationone/dio-agent.git`
- **Sem Git:** clique em Code → Download ZIP e extraia a pasta.

Abra no harness a pasta que contém o arquivo `AGENTS.md`.

### 3️⃣ Converse

Fale naturalmente com o agente e utilize os modelos de prompt disponíveis neste README.

---

## 🧩 As skills do agente

| Skill | Para que serve |
|-------|----------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza os estudos. |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Ajuda a resolver desafios. |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos de forma didática. |
| [Pesquisa na web](skills/web-search/SKILL.md) | Pesquisa informações atuais. |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Analisa portfólios. |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Orienta a carreira AI Builder. |
| **[Análise de vulnerabilidades](skills/vulnerability-analysis/SKILL.md)** | Identifica vulnerabilidades, avalia riscos e recomenda correções de segurança. |

---

## 🔐 Especialização em Cibersegurança

Esta especialização foi desenvolvida para transformar o DIO Agent em um mentor de cibersegurança, auxiliando estudantes na identificação, compreensão e correção de vulnerabilidades.

### Objetivos

- Identificar e explicar vulnerabilidades.
- Compreender riscos e possíveis impactos.
- Avaliar confidencialidade, integridade e disponibilidade.
- Recomendar medidas de correção.
- Orientar a validação segura das correções.

### Arquivos criados e modificados

| Arquivo | Alteração |
|---------|-----------|
| `skills/vulnerability-analysis/SKILL.md` | Nova skill com processo de análise de vulnerabilidades. |
| `skills/vulnerability-analysis/README.md` | Documentação da nova habilidade. |
| `agent/knowledge/security-basics.md` | Base de conhecimento sobre fundamentos de segurança. |
| `agent/persona.md` | Inclusão da especialização em cibersegurança na persona. |
| `AGENTS.md` | Registro da nova skill na tabela de habilidades. |
| `README.md` | Documentação desta especialização e dos testes realizados. |

### Testes realizados

**1. Leitura e reconhecimento da especialização**

O Hermes Agent leu os arquivos `AGENTS.md`, `agent/persona.md`, `agent/knowledge/security-basics.md` e `skills/vulnerability-analysis/SKILL.md`.

O agente identificou corretamente sua especialização e apresentou as cinco etapas de análise de vulnerabilidades.

**2. Cenário de servidor Ubuntu**

Foi apresentado ao agente um cenário de servidor Ubuntu exposto à internet.

O agente recomendou verificações iniciais de inventário, firewall e atualizações, além de alertar sobre autorização, backup e preservação do acesso SSH.

### Ferramentas utilizadas

- Visual Studio Code.
- Hermes Agent v1.0.7.
- PowerShell.
- GitHub.
- Markdown.

### Execução

Com o Hermes instalado e a pasta do projeto aberta no terminal:

```powershell
hermes
```

O agente pode ser consultado sobre os arquivos e a especialização criada.

### Referências de segurança

- [OWASP](https://owasp.org/)
- [CWE](https://cwe.mitre.org/)
- [MITRE ATT&CK](https://attack.mitre.org/)

### Uso responsável

As análises práticas devem ocorrer somente em ambientes próprios ou com autorização explícita. O objetivo é promover o aprendizado e a correção segura de vulnerabilidades.

---

## 📝 Modelos de prompt

**🗺️ Plano de estudos**

```text
Quero montar um plano de estudos.
- Meu objetivo:
- Meu nível hoje:
- Tempo disponível:
```

**🔓 Destravar desafio**

```text
Estou travado em um Desafio da DIO.
- O que o desafio pede:
- Onde eu travei:
- Meu código ou repositório:
Me ajuda a destravar sem dar a resposta pronta.
```

**💡 Explicar conceito**

```text
Me explica o conceito de [assunto].
- Meu nível:
```

**🔐 Análise de vulnerabilidades**

```text
Quero analisar uma vulnerabilidade.
- Sistema ou aplicação:
- Objetivo da análise:
- Ambiente autorizado:
Me ajude a identificar os riscos e compreender como corrigir a falha.
```

---

## 🔄 Mantenha o DIO Agent atualizado

Se você utilizou Git, rode `git pull` no terminal, dentro da pasta do projeto. Se baixou o ZIP, baixe novamente.

---

## 🗂️ Estrutura do repositório

```text
dio-agent/
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── agent/
│   ├── persona.md
│   └── knowledge/
│       └── security-basics.md
├── skills/
│   ├── study-plan/
│   ├── unblock-challenge/
│   ├── explain-concept/
│   ├── web-search/
│   ├── portfolio-review/
│   ├── ai-builder-path/
│   └── vulnerability-analysis/
│       ├── SKILL.md
│       └── README.md
└── docs/
    ├── glossary.md
    └── youcom-mcp.md
```

---

## 🤝 Contribua

Tem uma ideia de skill? Veja [como criar uma skill](skills/README.md) e abra um pull request.

---

## 💬 Sobre este projeto

O DIO Agent foi criado para acompanhar estudantes nos Bootcamps e Formações da DIO. Esta especialização amplia suas capacidades educacionais com conhecimentos de cibersegurança, análise de vulnerabilidades e boas práticas de proteção.

Bons estudos! 🚀