# n8n Automation Suite — Patrick Kurt O. Villamer

A curated collection of production-ready **n8n + AI workflow automations** built for real-world business operations, marketing, CRM engagement, and incident response.

Each folder in this repository is a self-contained automation project with its own importable `workflow.json`, architecture diagram, setup requirements, and testing guide.

---

## 📂 Automation Projects

| Project | Domain | Key Integrations | Nodes | Status |
| :--- | :--- | :--- | :---: | :---: |
| **[restaurant-growth-engine](./restaurant-growth-engine/)** | F&B Marketing, Review Triage & Loyalty CRM | `n8n`, `Gemini 2.5 Flash`, `Google Sheets`, `Gmail`, `RSS` | 20 | Ready |

---

## 🚀 How to Use Any Workflow in This Repo

1. **Install or open n8n** (n8n Cloud or self-hosted via Docker: `docker run -it --rm -p 5678:5678 n8nio/n8n`).
2. Open the project folder you want to run and read its `README.md` for required credentials and environment variables.
3. In n8n, go to **Workflows → Add Workflow → ⋯ Menu → Import from File** and select that project's `workflow.json`.
4. Connect your OAuth credentials (e.g., Google Sheets, Gmail) and click **Test Workflow**.

---

## 👤 Author
**Patrick Kurt O. Villamer** — Full-Stack & AI Automation Engineer  
[Portfolio](https://portfolio.pkov.online) · [GitHub](https://github.com/temqest) · [LinkedIn](https://linkedin.com/in/patrick-villamer-15267b36a)
