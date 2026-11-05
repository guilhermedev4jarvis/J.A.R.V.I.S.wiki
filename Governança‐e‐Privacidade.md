# 🔒 Governança e Privacidade

O ecossistema J.A.R.V.I.S. MARK LVI foi desenhado sob as premissas de **Soberania Digital** e arquitetura **local-first**. Você tem total controle de para onde seus dados são enviados.

## 🛡️ Camadas de Privacidade de Dados

### 1. Execução Híbrida e Local
*   **Nuvem:** Por padrão, o sistema integra o *Gemini Live* para processamento rápido de conversas.
*   **Isolamento Local:** Em cenários de privacidade estrita, J.A.R.V.I.S. chaveia para ferramentas locais. O reconhecimento de fala (`stt.py`) roda via **Whisper**, a inteligência textual via **Ollama**, e a síntese de voz (`tts.py`) via **Piper** — mantendo todos os dados confidenciais estritamente dentro do seu hardware.

### 2. Governança de Recursos
A pasta `config/resource_governor.json` impede que o agente cause picos de estresse térmico ou consumo exagerado em sua máquina, definindo limites para o consumo de memória RAM, threads ativas e processamento de CPU.

### 3. Proteção Jurídica e Uso
O projeto é distribuído sob a licença **Creative Commons BY-NC 4.0**, permitindo modificações completas de código apenas para uso pessoal e não comercial.

---
[⬅️ Voltar para a Página Inicial](Home)
