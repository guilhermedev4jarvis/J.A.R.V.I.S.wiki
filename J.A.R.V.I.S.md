# 🤖 J.A.R.V.I.S. Project — Home Wiki (MARK LVI)

Bem-vindo à central de documentação do **Projeto J.A.R.V.I.S. (Just A Rather Very Intelligent System)**. Este espaço reúne as especificações técnicas, guias de engenharia e referências de módulos do assistente virtual autônomo baseado no ecossistema **MARK LVI (56)**.

O J.A.R.V.I.S. opera como um **Agent OS**, unificando visão computacional, pipelines de voz de baixa latência em tempo real e orquestração de APIs locais e em nuvem. O sistema foi projetado para atuar como uma extensão cognitiva de alta performance diretamente no seu sistema operacional.

---

## 🧭 Índice de Navegação

Para explorar os submódulos da inteligência artificial, selecione uma das seções técnicas abaixo:

### 🚀 [Guia de Instalação e Início Rápido](Guia-de-Instalação)
Aprenda a provisionar o nó local, clonar a árvore de dependências, configurar o ambiente isolado no `.env` e inicializar o runtime principal (`main.py`).

### ⚙️ [Matriz de Módulos de Ação (Actions)](Módulos-de-Ação)
Documentação técnica dos gatilhos de automação consumidos pelos modelos de linguagem (LLMs):
*   **Assistência de Código:** Manipulação autônoma de diretórios e geração de blocos sintáticos (`code_assist.py`).
*   **Orquestração CLI:** Scripts administrativos nativos via terminal seguro (`powershell_assist.py`).
*   **Pesquisa Avançada:** Motores de indexação recursiva na web com compilação de citações (`deep_research.py`).

### 🔌 [Ecossistema de Plugins Customizados](Desenvolvimento-de-Plugins)
Entenda como desenvolver novas habilidades respeitando a arquitetura modular do projeto utilizando o arquivo base `plugins/_template.py`.

### 📊 [Painel de Controle Visual (Dashboard)](Dashboard-Server)
Instruções de inicialização do servidor Flask local, interface de usuário baseada em HTML/CSS e chaves criptográficas (`server.py`).

---

## 🔒 Governança e Privacidade

O J.A.R.V.I.S. adota uma filosofia **local-first**. Embora utilize o *Gemini Live* por padrão, o núcleo do sistema possui pipelines integrados para processamento 100% offline via *Ollama, Whisper e Piper*, garantindo o isolamento completo de dados confidenciais e chaves de hardware sempre que necessário.

