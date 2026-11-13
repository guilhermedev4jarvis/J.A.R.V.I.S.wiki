# 🤖 J.A.R.V.I.S. Project — Home Wiki (MARK LXI)

Bem-vindo à central de documentação oficial do **Projeto J.A.R.V.I.S. (Just A Rather Very Intelligent System) — MARK LXI (61)**. Este espaço reúne as especificações técnicas, guias de engenharia, contratos de tools e referências arquiteturais do assistente virtual autônomo de desktop.

O **J.A.R.V.I.S. — MARK LXI** opera como um **Agent OS** multiplataforma (Windows, macOS e Linux), unificando visão computacional, pipelines de voz de baixa latência em tempo real (Gemini Live) e execução **100% local/air-gapped** (Ollama, Whisper e Piper). O sistema foi projetado para atuar como uma extensão cognitiva de alta performance diretamente no seu sistema operacional, sem telemetria obrigatória ou servidores externos proprietários.

---

## 🧭 Índice de Navegação

Para explorar os submódulos e a engenharia do **MARK LXI**, selecione uma das seções técnicas abaixo:

* 🚀 **[Guia de Instalação e Início Rápido](Guia-de-Instalacao-e-Inicio-Rapido)** — Requisitos, dependências modulares, configuração de chaves `.env` e execução.
* 🧠 **[Arquitetura Core e Motores de IA](Arquitetura-Core-e-Motores-de-IA)** — Funcionamento do Agent OS, Gemini Live, fallback local (Ollama/Whisper/Piper) e lazy loading.
* 🔐 **[Biometria do Dono e Segurança](Biometria-do-Dono-e-Seguranca)** — Autenticação sequencial facial e vocal (`threshold 0.75`), `owner_gate`, sandbox e redaction.
* ⚙️ **[Matriz de Módulos de Ação (Actions)](Matriz-de-Modulos-de-Acao)** — Documentação completa das tools de produtividade, visão, automação e desenvolvimento.
* 🧩 **[Ecossistema de Plugins e Extensibilidade](Ecossistema-de-Plugins-e-Extensibilidade)** — Contrato padrão `TOOL`, `core.outcome` e como criar novas ações customizadas.
* 📊 **[Painel de Controle Visual e Autonomia](Painel-de-Controle-Visual-e-Autonomia)** — Dashboard local, APIs REST, `mission_planner`, `context_triggers` e loop proativo.
* 🛡️ **[Governança, Dados e Privacidade](Governanca-Dados-e-Privacidade)** — Armazenamento local em `memory/`, auditoria, licença **CC BY-NC 4.0** e autoria.

---

### 🔗 Links Rápidos do Ecossistema
* **Repositório Oficial:** [github.com/guilhermedev4jarvis/J.A.R.V.I.S](https://github.com/guilhermedev4jarvis/J.A.R.V.I.S)
* **Landing Page:** [guilhermesdevschool.github.io/J.A.R.V.I.S/](https://github.io)
* **Autoria:** Guilherme (`@guilhermedev4jarvis`)
