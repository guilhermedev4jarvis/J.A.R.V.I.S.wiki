# 🔌 Ecossistema de Plugins Customizados

O diretório `jarvis_project/plugins/` permite que o sistema J.A.R.V.I.S. seja expandido indefinidamente com habilidades específicas que não alteram o motor principal do agente (`core`).

## 🛠️ Como Criar um Novo Plugin
O projeto fornece uma estrutura padrão em `plugins/_template.py`. Para registrar uma nova habilidade:

1.  Crie um novo arquivo `.py` dentro de `jarvis_project/plugins/`.
2.  Defina a classe principal e os métodos de execução.
3.  Descreva os metadados e parâmetros esperados em formato JSON no cabeçalho do código (isso permite que a LLM compreenda o que o plugin faz).

## 📦 Plugins Inclusos de Fábrica
*   **`whatsapp_web.py`**: Automação de mensagens e leitura de notificações via navegador.
*   **`cotacao_dolar.py` / `clima.py`**: Consultas em tempo real de APIs financeiras e meteorológicas.
*   **`treinador_base/`**: Módulo integrado para metodologias de futebol e fichas de treinamento (Sub-13).

---
[⬅️ Voltar para a Página Inicial](Home)
