<div align="center">

# 🏢 Busca de Startups · Interface

**Aplicação Streamlit para pesquisar, filtrar e analisar startups, conectada a uma API FastAPI com NLP.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![AgGrid](https://img.shields.io/badge/AgGrid-tabela%20interativa-1a1b27?style=for-the-badge)

</div>

## 📌 Sobre

Front-end do projeto de busca de startups. O usuário faz login, descreve o que procura em linguagem natural e recebe as startups mais relevantes, ranqueadas pela API [BACKEND_STARTUPS](https://github.com/Juauvitorsm/BACKEND_STARTUPS). Cada empresa tem um dashboard próprio.

## ✨ Funcionalidades

- **Login e cadastro** com token JWT guardado na sessão
- **Busca em linguagem natural** com filtro por fase da startup
- **Lista completa** em tabela interativa (AgGrid) com ordenação, filtros e seleção de linha
- **Dashboard por empresa** com informações fundamentais, indicadores financeiros, operação e contato, e status de inovação
- **Menu lateral** para navegar entre as páginas

## 🏗️ Como se conecta

```mermaid
flowchart LR
    U[Usuário] --> ST[Streamlit<br/>este repositório]
    ST -->|requests + JWT| API[API FastAPI<br/>BACKEND_STARTUPS]
    API --> DB[(PostgreSQL)]
```

## 🚀 Como rodar

```bash
git clone https://github.com/Juauvitorsm/streamlit_startups.git
cd streamlit_startups
pip install -r requirements.txt

# crie um arquivo .env com o endereço da API:
# API_URL=http://localhost:8000

streamlit run app.py
```

Suba antes a API do [BACKEND_STARTUPS](https://github.com/Juauvitorsm/BACKEND_STARTUPS).

## 🧰 Stack

Python · Streamlit · Pandas · streamlit-aggrid · streamlit-option-menu · Requests · python-dotenv

---

<div align="center">

Feito por **João Vitor Sousa Martins** · [LinkedIn](https://www.linkedin.com/in/joao-vitor-sousa-martins/) · [GitHub](https://github.com/Juauvitorsm)

</div>
