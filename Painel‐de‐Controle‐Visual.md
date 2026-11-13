# 📊 Painel de Controle Visual (Dashboard) — MARK LXI (61)

O módulo `dashboard/server.py` fornece uma interface web local (`dashboard/static/app.html`) para monitoramento e controle via navegador:

* **Recursos:** Gerenciamento de missões, rotinas, timeline de tela e mixer de áudio/guardião.
* **Endpoints REST (`/api/...`):** Disponibiliza rotas autenticadas como `/api/missions`, `/api/triggers`, `/api/timeline`, `/api/audio` e `/api/guardian`.
* **Loop Proativo:** Executado via `actions/proactive.py` para avaliação de gatilhos e webhooks.

---
⬅️ **[Anterior: Ecossistema de Plugins](Ecossistema-de-Plugins-Customizados)** | ➡️ **[Próxima: Governança e Privacidade](Governança-e-Privacidade)**
