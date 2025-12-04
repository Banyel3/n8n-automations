# 🔄 n8n Workflow Automations

A collection of my personal n8n workflow automations, designed to streamline various tasks and integrate different services.

## 📋 About

This repository contains exported n8n workflows that I've built for personal and professional use. [n8n](https://n8n.io/) is a powerful workflow automation tool that allows you to connect various apps and services together.

## 📁 Repository Structure

```
n8n-automations/
├── workflows/          # Exported n8n workflow JSON files
├── LICENSE
└── README.md
```

## 📥 How to Import Workflows

1. Open your n8n instance
2. Go to **Workflows** → **Import from File**
3. Select the `.json` file from this repository
4. Configure any credentials or environment-specific settings
5. Activate the workflow

## ⚙️ Prerequisites

- A running n8n instance (self-hosted or cloud)
- Appropriate API credentials for the services used in each workflow
- Node.js (if self-hosting n8n)

## 🔧 Configuration

Most workflows require you to set up credentials for the services they connect to. After importing a workflow:

1. Open the workflow in the n8n editor
2. Click on nodes that show credential warnings
3. Add your own credentials for each service
4. Update any hardcoded values (URLs, IDs, etc.) to match your setup

## 🤝 Contributing

Feel free to:

- Open issues for suggestions or bugs
- Submit pull requests with improvements
- Fork and adapt workflows for your own use

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📬 Contact

- GitHub: [@Banyel3](https://github.com/Banyel3)

---

⭐ If you find these workflows useful, consider giving this repo a star!
