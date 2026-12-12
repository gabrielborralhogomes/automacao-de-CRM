# 🤖 CRM MVP — Automação de Leads e Negócios

<p align="center">
  <img src="https://img.shields.io/badge/n8n-243763?style=for-the-badge&logo=n8n&logoColor=white" />
  <img src="https://img.shields.io/badge/Gmail-%23EA4335.svg?style=for-the-badge&logo=gmail&logoColor=white" />
  <img src="https://img.shields.io/badge/Google%20Gemini-8E75E7?style=for-the-badge&logo=google&logoColor=white"](https://img.shields.io/badge/DeepSeek-4D6BFE?style=for-the-badge&logo=deepseek&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="[https://img.shields.io/badge/Java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)" />
  <img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" />
  <img src="https://img.shields.io/badge/Status-Proprietario-red?style=for-the-badge" />
</p>

> O código-fonte é proprietário e confidencial. Este repositório serve como referência de portfólio.
> The source code is proprietary. This repository serves as a portfolio reference only.

Automação em n8n que monitora uma caixa Gmail e processa e‑mails enviados por colaboradores do time comercial, extraindo dados estruturados com IA e criando/atualizando automaticamente **Contatos, Leads e Negócios** no CRM — com respostas automáticas de sucesso ou erro ao remetente.

---

## 🔄 Fluxo

```
Gmail Trigger (polling 1 min)
  → Busca API do colaborador no banco de dados
  → AI Agent + Structured Output Parser (DeepSeek) – extrai dados estruturados
  → Busca / cria Contato no CRM
  → Fluxo por tipo: cria ou atualiza o Lead ou Negócio
  → Comentário na timeline
  → Responder email em caso de erro estrutural
```

## 🛠️ Tecnologias

| Categoria | Tecnologias |
|---|---|
| Automação | n8n (Gmail Trigger, HTTP Request, Switch/IF, Code) |
| E-mail | Gmail Trigger |
| IA | DeekSeek — AI Agent + Structured Output Parser (extração estruturada) |
| CRM | REST API do CRM (webhook inbound por colaborador)|
| Bando de Dados | Redis |
| Linguagens | JavaScript e Python |

## 👤 Autor

**Gabriel Paulino**
- GitHub: [@gabrielborralhogomes](https://github.com/gabrielborralhogomes98)
- LinkedIn: [gabrielborralho](https://www.linkedin.com/in/gabrielborralho)
- E-mail: gabrielborralho98@gmail.com

---

> *Este projeto é proprietário e este repositório serve apenas como referência de portfólio. Detalhes críticos de arquitetura e implementação foram omitidos para proteger a propriedade intelectual do sistema.*
> *This project is proprietary, and this repository serves as a portfolio reference only. Critical architectural and implementation details have been omitted to protect the system's intellectual property.*
