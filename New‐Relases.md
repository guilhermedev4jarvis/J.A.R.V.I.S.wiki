# 🚀 New Releases — J.A.R.V.I.S. — MARK LXI (61)

Bem-vindo ao registro oficial de lançamentos e atualizações arquiteturais do **J.A.R.V.I.S. (Just A Rather Very Intelligent System) — MARK LXI (61)**.

---

## 📦 Release Atual: `MARK LXI (61)` — *Agent OS Edition*
**Status:** `SYSTEMS NOMINAL` · **Pacote Verificado:** `JARVIS_MARK_LXI_verified.zip` · **Ano:** 2026

A geração **MARK LXI (61)** transforma o assistente em um ecossistema autônomo *offline-first* e multiplataforma (**Windows, macOS e Linux**), eliminando a dependência obrigatória de nuvem e introduzindo camadas avançadas de biometria e integração com engines de desenvolvimento.

### ✨ Principais Novidades desta Versão

* **🔐 Biometria Dupla Sequencial (`owner_gate`):**
  * Fluxo obrigatório no boot: **Reconhecimento Facial** (`core/face_auth.py`) seguido de **Autenticação de Voz** (`core/voice_auth.py`) com *threshold* padrão de **`0.75`**.
  * Feedback visual via overlay na UI e alertas de voz TTS (*“Começando biometria facial.”* / *“Começando biometria de voz.”*).
  * Suporte opcional a *wake words* locais (`"Jarvis"`, `"J.A.R.V.I.S."`, `"Mark LXI"`, `"Hey Jarvis"`) sem envio de áudio de espera para a nuvem [0.1.4, cite: 3].

* **🧠 Arquitetura Híbrida (Gemini Live + 100% Local/Air-Gapped):**
  * Operação padrão em tempo real via **Google Gemini Live API**.
  * Chaveamento instantâneo em **⚙ → ENGINE & PROVIDERS** para execução totalmente offline via **Ollama** (modelo padrão: `qwen2.5-coder:7b`), **Whisper** (STT) e **Piper** (TTS).

* **🎮 Engine Bridges & Dev Copilot (`code_studio` + `git_voice_copilot`):**
  * Integração direta com fluxos de trabalho para **Roblox**, **Blender** e **Godot**.
  * Controle de versionamento por voz (`status`, `diff`, `commit` e `push`) protegido pelo `owner_gate`.
  * Recursos de processamento e *upscale* visual (`2K`, `4K`, `4×`).

* **🤖 Autonomia Proativa e Missões Multi-etapas:**
  * Novo orquestrador `mission_planner` (`plan / run / resume`) combinado ao `context_triggers` e ao loop assíncrono `actions/proactive.py`.
  * Integração externa via `webhook_bridge` (**Discord**, **ntfy** e **Home Assistant**) e vigilância ativa com `intruder_alert`.

* **👁️ Visão Multimodal e Timeline Privada:**
  * Análise contextual de interface via `screen_context_advisor` (Gemini Vision) e extração rápida com `screenshot_ocr`.
  * Histórico local `screen_memory_timeline` com ofuscação automática de dados sensíveis (`core/redaction.py`).

* **📊 Dashboard Web Local & APIs Autenticadas:**
  * Interface web responsiva (`dashboard/server.py` + `dashboard/static/app.html`) para controle de missões, gatilhos, mixer de áudio por aplicativo (`app_audio_mixer`) e monitoramento do guardião.

---

## ⚡ Instalação Rápida da Release

### 1. Perfil Core + Local (Leve + Voz Offline)
```bash
pip install -r requirements.txt
pip install -r requirements-local.txt
python main.py
```

### 2. Perfil Heavy / Completo (Visão Computacional, GPU e Dados)
```bash
pip install -r requirements.txt
pip install -r requirements-heavy.txt
python main.py
```

---

## ⚖️ Licença e Autoria
* **Autor:** Guilherme (`@guilhermedev4jarvis`)
* **Licença:** **CC BY-NC 4.0** (Uso comercial não permitido sem autorização expressa do autor — consulte `LICENSE` e `AUTORIA.md`).

---
⬅️ **[Voltar para Home](Home)** | 🗺️ **[Ver Índice de Navegação](Índice-de-Navegação)**
