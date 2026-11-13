# 🚀 Guia de Instalação e Início Rápido — MARK LXI (61)

Este guia descreve o processo completo para preparar o ambiente, instalar as dependências modulares e inicializar o **J.A.R.V.I.S. — MARK LXI (61)** em **Windows, macOS ou Linux**.

---

## 📋 Pré-requisitos

* **Python:** Versão `3.10` ou superior recomendada.
* **Git:** Para clonagem e controle de versão do repositório.
* **Hardware de Áudio/Vídeo:** Microfone e webcam (necessários para biometria facial/vocal e comandos de voz).
* **Opcional (Modo Offline):** [Ollama](https://ollama.com) instalado localmente com o modelo padrão `qwen2.5-coder:7b`.

---

## 🛠️ Passo 1: Clonagem e Ambiente Virtual

Clone o repositório oficial e crie um ambiente virtual isolado para evitar conflitos de pacotes:

```bash
git clone https://github.com
cd J.A.R.V.I.S

# Criação do ambiente virtual
python -m venv .venv

# Ativação no Windows (PowerShell)
.\.venv\Scripts\Activate.ps1

# Ativação no Linux / macOS
source .venv/bin/activate
```

---

## 📦 Passo 2: Instalação Modular de Dependências

O **MARK LXI** divide suas bibliotecas em três níveis para evitar consumo desnecessário de disco e memória:

1. **Núcleo Leve (Obrigatório):** Interface HUD, orquestração básica e integração em nuvem.
   ```bash
   pip install -r requirements.txt
   ```
2. **Offline e Voz Local (Opcional):** Suporte para STT/TTS locais (Whisper, Piper) e wake word.
   ```bash
   pip install -r requirements-local.txt
   ```
3. **Completo / Visão e GPU (Opcional):** Recursos pesados de visão computacional, OCR avançado e processamento de dados.
   ```bash
   pip install -r requirements-heavy.txt
   ```

---

## 🔑 Passo 3: Configuração de Chaves (.env)

Para utilizar o motor padrão **Gemini Live**, configure sua chave de API na raiz do projeto criando um arquivo `.env` (nunca envie este arquivo para o GitHub):

```env
MARK_GEMINI_API_KEY=sua_chave_api_aqui
GEMINI_API_KEY=sua_chave_api_aqui
```

*(Alternativamente, as credenciais podem ser gerenciadas via `config/api_keys.json` ou através do painel de configurações na interface).*

---

## ▶️ Passo 4: Execução e Testes

Para iniciar o **J.A.R.V.I.S. — MARK LXI**:

```bash
python main.py
```

Para validar a integridade dos módulos e contratos antes de alterações:

```bash
python -m pytest tests/ -q
```

---
⬅️ **[Voltar para a Home](Home)** | ➡️ **[Próxima: Arquitetura Core e Motores de IA](Arquitetura-Core-e-Motores-de-IA)**
