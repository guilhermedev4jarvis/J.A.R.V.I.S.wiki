# 📊 Painel de Controle Visual (Dashboard)

O J.A.R.V.I.S. inclui uma interface de usuário visual e segura executada através de um servidor web local baseado em Flask no diretório `jarvis_project/dashboard/`.

## 🌐 Componentes da Interface
*   **`server.py`**: Inicializa o microsserviço local e gerencia as rotas web seguras.
*   **`static/app.html`**: Painel interativo com gráficos de consumo de hardware, logs em tempo real e controle de estado do agente.
*   **`static/login.html`**: Camada de proteção de segurança com criptografia integrada via `crypto-js.min.js`.

## ⚙️ Como Inicializar o Dashboard
Por padrão, o servidor web é disparado junto ao `main.py`. Caso queira executá-lo em modo de desenvolvimento isolado, rode:
```bash
python jarvis_project/dashboard/server.py
```
A interface estará acessível via navegador através do endereço local `http://localhost:5000` (ou a porta mapeada nas suas configurações).

---
[⬅️ Voltar para a Página Inicial](Home)
