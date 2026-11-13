# 🧠 Arquitetura Core J.A.R.V.I.S. — MARK LXI (61)

Organizado como um *Agent OS local-first*, o repositório divide-se em `main.py`, `ui.py`, `actions/`, `core/`, `providers/`, `memory/`, `dashboard/`, `config/` e `tests/`.

* **Motores Híbridos:** Alterna via interface entre nuvem (Google Gemini Live API / STT nativo / TTS neural) e modo *air-gapped* local (**Ollama** para LLM, **Whisper** para áudio e **Piper** para síntese de voz).
* **Lazy Loading:** Módulos e *wake words* secundários são carregados sob demanda para otimizar a memória RAM.

---
⬅️ **[Anterior: Governança e Privacidade](Governança-e-Privacidade)** | ➡️ **[Próxima: Índice de Navegação](Índice-de-Navegação)**
