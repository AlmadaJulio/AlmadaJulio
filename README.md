# Olá, eu sou o Júlio Almada 👋

**Analista de Dados, Automação de Processos & Engenheiro de Sistemas Web Sob Medida**  
📍 Curitiba – PR, Brasil | 🌐 [julioalmada.dev](https://julioalmada.dev) | ✉️ [dev.almada@gmail.com](mailto:dev.almada@gmail.com)

---

### 💡 Sobre Mim

Combinando **mais de 10 anos de experiência em rotinas administrativas, financeiras, controladoria e gestão de projetos** (passagens por empresas como Bühler Group, Claretiano e IMatrix) com formação em **Gestão Pública** e **Análise e Desenvolvimento de Sistemas**, construo soluções tecnológicas que resolvem gargalos operacionais reais.

Meu foco é transformar processos manuais, planilhas desconexas e operações críticas em **dashboards analíticos** e **sistemas web leves, resilientes e focados no usuário**.

- 📊 **Análise de Dados & BI:** Modelagem de indicadores (KPIs), ETL, conciliação financeira, auditoria operacional e dashboards executivos.
- ⚙️ **Automação de Processos:** Eliminação de retrabalho com Python, SQL e Excel/VBA integrado a ERPs (SAP e TOTVS/Protheus).
- 🏗️ **Sistemas Sob Medida (Offline-First):** Aplicações web de alta disponibilidade em rede local (LAN) ou nuvem, sem dependências pesadas, pensadas para operar sem interrupções no dia a dia de empresas.

---

### 🚀 Cases Reais & Projetos em Destaque

#### 1. Sistema de Gestão de Fila e Atendimento em Tempo Real *(Em Produção)*
> **Contexto:** Operação de alto fluxo em rede de beleza e estética de grande porte em Curitiba (ambiente de shopping), com dezenas de profissionais e atendimento simultâneo.
- **O Problema:** Controle manual da ordem de atendimento ("da vez"), gerando gargalos na recepção, falta de visibilidade para a equipe e conflitos nas regras de prioridade de turno.
- **A Solução:** Aplicação web **offline-first** rodando em rede local com interface para Totem/Celular (login por PIN), Painel da Recepção, TV de chamadas em tempo real e relatórios gerenciais.
- **Engenharia & Qualidade:** Regras complexas de cota prioritária matinal e desempate automatizadas, **192 testes automatizados (`pytest`)**, tipagem estática (`mypy`), backup automático diário e deploy remoto seguro via Tailscale/SSH.
- **Stack:** `Python 3.12` • `FastAPI` • `SQLAlchemy` • `SQLite (WAL)` • `HTMX` • `Tailwind CSS`

#### 2. Backoffice Financeiro & RH Multiempresa *(Em Homologação)*
> **Contexto:** Gestão financeira e de pessoas centralizada para grupo empresarial com múltiplos CNPJs (Matriz/Filial) e unidades físicas distintas.
- **O Problema:** Descentralização de contas a pagar/receber, aprovações de compras informais e lentidão na conciliação de extratos bancários.
- **A Solução:** Sistema integrado com controle de acesso por perfil (Gerente/Assistente), fluxo completo de aprovação de orçamentos, importação e conciliação bancária (`OFX` e `CSV`) e trilha completa de auditoria.
- **Engenharia & Segurança:** Armazenamento monetário exato em centavos (`int`), prevenção de duplicidade por identificador bancário (`FITID`), criptografia `PBKDF2-HMAC-SHA256` e migrações transacionais seguras.
- **Stack:** `Python` • `FastAPI` • `Alembic` • `SQLite` • `Jinja2` • `Tailwind CSS`

#### 3. Auditoria de Ponto & Analytics Operacional (`Saúde do Ponto`)
> **Contexto:** Fechamento mensal de folha e controle de jornada operacional.
- **O Problema:** Horas gastas conferindo manualmente inconsistências de marcações de ponto e gerando espelhos individuais para assinatura.
- **A Solução:** Pipeline automatizado de ingestão e tratamento de dados com interface de conciliação rápida, cards de KPIs de absenteísmo/extras e geração em lote de relatórios em PDF.
- **Impacto:** Redução drástica no tempo de fechamento mensal e eliminação de erros manuais de conferência.
- **Stack:** `Excel VBA` • `Power Query` • `Power BI` • `SQL`

---

### 🛠️ Stack Tecnológica & Ferramentas

**Dados, BI & Automação**  
![Python](https://img.shields.io/badge/Python_3.12+-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Excel & VBA](https://img.shields.io/badge/Excel_%26_VBA-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![SAP](https://img.shields.io/badge/SAP-0FAAFF?style=flat-square&logo=sap&logoColor=white)
![TOTVS Protheus](https://img.shields.io/badge/TOTVS_Protheus-00A859?style=flat-square)

**Desenvolvimento Web & Arquitetura**  
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite_WAL-003B57?style=flat-square&logo=sqlite&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy_2.0-D71F00?style=flat-square)
![HTMX](https://img.shields.io/badge/HTMX-3366CC?style=flat-square)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Qualidade, Infra & DevOps**  
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Git & GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux & Nginx](https://img.shields.io/badge/Linux_%26_Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale_VPN-242424?style=flat-square)

---

### 📂 Repositórios Recomendados

- 📊 **[operational-analytics-dashboard](https://github.com/AlmadaJulio/operational-analytics-dashboard)** — Dashboards operacionais, modelagem de indicadores e análise de performance.
- 🧭 **[data-journey](https://github.com/AlmadaJulio/data-journey)** — Estudos aplicados, pipelines de dados, SQL analítico e projetos de engenharia de dados.

---

### 🤝 Vamos Conversar?

Estou aberto a oportunidades como **Analista de Dados / BI**, **Analista de Automação e Processos** e a **projetos de desenvolvimento de sistemas sob medida** para empresas em Curitiba e região.

[![Portfolio](https://img.shields.io/badge/Portfólio_Web-julioalmada.dev-2CB1A6?style=for-the-badge)](https://julioalmada.dev)
[![Email](https://img.shields.io/badge/Email-dev.almada@gmail.com-C9A24B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dev.almada@gmail.com)
