# 🚀 Guia de Instalação e Início Rápido

Siga este guia para configurar e inicializar o seu nó J.A.R.V.I.S. localmente. O sistema suporta Windows, macOS e Linux.

## 📋 Pré-requisitos
*   **Python:** Versão 3.10 ou superior.
*   **Node.js:** Versão 20 ou superior (necessário para submódulos de automação CLI).
*   **Acesso a Terminais:** Permissão administrativa para execução de scripts de terminal (PowerShell/Bash).

## 🛠️ Passo a Passo para Instalação

### 1. Clonar o Repositório
```bash
git clone https://github.com
cd J.A.R.V.I.S
```

### 2. Configurar as Variáveis de Ambiente
Duplique o arquivo de exemplo para criar a sua chave de configuração local:
```bash
cp jarvis_project/.env.example jarvis_project/.env
```
Abra o arquivo `.env` e adicione os seus tokens e chaves de provedores de IA (ex: Gemini Live, ElevenLabs ou endpoints locais).

### 3. Instalar as Dependências
```bash
pip install -r requirements.txt
```

### 4. Inicializar o J.A.R.V.I.S.
Execute o arquivo principal para ativar o ciclo de monitoramento e a escuta nativa:
```bash
python jarvis_project/main.py
```

---
[⬅️ Voltar para a Página Inicial](Home)
