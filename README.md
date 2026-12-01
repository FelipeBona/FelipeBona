<!--
  Felipe Bona Regis Karmann — GitHub profile (English + Português)
  Most of the work described here lives in private company repositories (Excel Engenharia Estrutural).
  Public-safe descriptions: no internal URLs, IDs or data.
-->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:005F87,100:00D9FF&height=200&section=header&text=Felipe%20Bona%20Regis%20Karmann&fontSize=40&fontColor=FFFFFF&fontAlignY=35&desc=Full%20Stack%20Developer%20%E2%80%A2%20Engineering%20Software%20%26%20Automation&descSize=17&descAlignY=57&animation=fadeIn" width="100%" alt="Felipe Bona Regis Karmann — Full Stack Developer"/>

<img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=500&size=18&duration=2600&pause=700&color=00D9FF&center=true&vCenter=true&width=760&height=44&lines=Desktop+apps+%E2%80%A2+Web+portals+%E2%80%A2+Cloud+databases;Software+para+engenharia+estrutural;Turning+manual+workflows+into+software;Python+%E2%80%A2+PostgreSQL%2FSupabase+%E2%80%A2+TypeScript+%E2%80%A2+Rust" alt="Typing animation"/>

<p>
  <a href="https://www.linkedin.com/in/felipe-bona-regis-karmann-174943213/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:felipebonaregiskarmann@gmail.com"><img src="https://img.shields.io/badge/E--mail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail"/></a>
  <a href="https://github.com/FelipeBona"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <img src="https://img.shields.io/badge/Blumenau%2C_SC_%E2%80%94_Brasil-2E7D32?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Blumenau, SC — Brasil"/>
</p>

<img src="https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-0D1117?style=flat-square" alt="English"/>
<img src="https://img.shields.io/badge/%F0%9F%87%A7%F0%9F%87%B7_Portugu%C3%AAs-0D1117?style=flat-square" alt="Português"/>
<img src="https://komarev.com/ghpvc/?username=FelipeBona&style=flat-square&color=00D9FF&label=profile+views" alt="Profile views"/>

<sub>Bilingual profile — each section is written in English and Portuguese.<br/>Perfil bilíngue — cada seção está em inglês e em português.</sub>

</div>

---

## 👋 About me · Sobre mim

<table>
<tr>
<th width="50%">🇺🇸 English</th>
<th width="50%">🇧🇷 Português</th>
</tr>
<tr>
<td valign="top">

I'm a **Full Stack Developer** and **Computer Science student at FURB** (Blumenau, Brazil). I build the software behind the daily operation of **Excel Engenharia Estrutural**, a structural engineering firm: desktop tools for engineers, the company ERP, client-facing web portals and the cloud database that connects them all.

I like taking a manual, error-prone process — an e-mail written by hand, a spreadsheet copied between teams, a drawing redrawn from a table — and turning it into a tool people actually **enjoy** using.

</td>
<td valign="top">

Sou **Desenvolvedor Full Stack** e **estudante de Ciência da Computação na FURB** (Blumenau, SC). Desenvolvo os sistemas que sustentam a operação da **Excel Engenharia Estrutural**: ferramentas desktop para os engenheiros, o ERP da empresa, portais web para clientes e o banco de dados na nuvem que integra tudo.

Gosto de pegar um processo manual e sujeito a erro — um e-mail escrito à mão, uma planilha copiada entre equipes, um desenho refeito a partir de uma tabela — e transformá-lo em uma ferramenta que as pessoas **gostam** de usar.

</td>
</tr>
</table>

```yaml
felipe:
  role:        Full Stack Developer @ Excel Engenharia Estrutural   # Desenvolvedor Full Stack
  education:   Computer Science — FURB                              # Ciência da Computação
  location:    Blumenau, SC, Brazil
  languages:   [Portuguese (native), English]                       # Português (nativo), Inglês
  builds:      [desktop apps, web portals, cloud databases, API integrations, CAD automation]
  main_stack:  [Python, PostgreSQL/Supabase, JavaScript/TypeScript, React, Rust]
  focus_now:   [cloud architecture, security by default, automated testing, CI/CD]
  open_to:     new challenges and collaborations                    # novos desafios e parcerias
```

---

## 🧭 The ecosystem · O ecossistema

> 🇺🇸 Most of my work is **one connected system**. Each box is a project described below.
> 🇧🇷 A maior parte do meu trabalho é **um sistema integrado**. Cada bloco é um projeto descrito abaixo.

```mermaid
flowchart LR
    subgraph DESK["🖥️ Desktop apps · Programas desktop"]
        G["Gantt Excel<br/>planning · planejamento"]
        E["ERP<br/>projects · status · materials · finance"]
        F["Phase Automation · Automação de Fases<br/>phases 1 → 5.4 + Term Manager"]
        D["DXF Manager · Gerenciador de DXF<br/>CAD automation"]
        B["Program Library · Biblioteca de Programas"]
    end
    subgraph CLOUD["☁️ Cloud · Nuvem (Supabase)"]
        DB[("PostgreSQL<br/>least-privilege roles")]
        EF["Edge Functions<br/>TypeScript"]
        ST["Storage<br/>versioned installers"]
    end
    subgraph WEB["🌐 Web (Vercel)"]
        P["Client Portal<br/>Portal do Cliente"]
        M["Management Dashboard<br/>Painel de Gestão"]
        I["Intranet"]
    end
    subgraph EXT["🔌 Integrations · Integrações"]
        X1["Dataplan API"]
        X2["WhatsApp Cloud API"]
        X3["Autentique<br/>e-signature · assinatura"]
        X4["Outlook / SMTP"]
    end
    G <--> DB
    E <--> DB
    F <--> DB
    B --> ST
    P --> EF
    M --> EF
    I --> EF
    EF <--> DB
    F --> X2
    F --> X3
    F --> X4
    E --> X1
    M --> X1
```

---

## 🚀 Featured projects · Projetos em destaque

> 🔒 🇺🇸 These are **private company repositories**, so there are no public links — I'm happy to give a walkthrough.
> 🔒 🇧🇷 São **repositórios privados da empresa**, por isso não há links públicos — posso apresentar em uma conversa.

<details open>
<summary><h3>📊 Gantt Excel — Planning & scheduling · Planejamento de projetos</h3></summary>

<table>
<tr><th width="50%">🇺🇸 English</th><th width="50%">🇧🇷 Português</th></tr>
<tr>
<td valign="top">

**Problem:** schedules for dozens of structural projects lived in spreadsheets on a network drive. Two people editing at once meant lost work, and no one had a single view of the team's workload.

**What it does**
- Interactive **Gantt charts** with filters by period, person, project and status
- **Multi-user editing** on a shared cloud database, with conflict protection
- **Workload analysis** and professional **Excel / PDF reports**
- Reads each project's floors from the ERP, so planning and delivery use the same data
- **Launcher with automatic updates** — one shortcut always opens the latest version, no Python or network drive needed
- Local cache and background database calls: the window never freezes

</td>
<td valign="top">

**Problema:** os cronogramas de dezenas de obras ficavam em planilhas na rede. Duas pessoas editando ao mesmo tempo perdiam trabalho, e ninguém tinha a visão da carga de toda a equipe.

**O que faz**
- **Gráficos de Gantt** interativos com filtros por período, responsável, projeto e status
- **Edição multiusuário** em banco na nuvem, com proteção contra conflitos
- **Análise de carga de trabalho** e **relatórios em Excel / PDF**
- Lê os pavimentos de cada obra do ERP: planejamento e entregas usam os mesmos dados
- **Launcher com atualização automática** — um atalho sempre abre a versão mais nova, sem Python e sem unidade de rede
- Cache local e banco em segundo plano: a tela nunca trava

</td>
</tr>
</table>

**Stack:** Python · Tkinter · matplotlib · openpyxl · ReportLab · PostgreSQL (Supabase) · PyInstaller · Inno Setup

</details>

<details>
<summary><h3>🏢 ERP — Excel Engenharia</h3></summary>

<table>
<tr><th width="50%">🇺🇸 English</th><th width="50%">🇧🇷 Português</th></tr>
<tr>
<td valign="top">

**Problem:** project management, project status, material estimates and finance were separate spreadsheets reconciled by hand.

**What it does** — desktop modules sharing one PostgreSQL database:
- **Project Management** — projects, floors, phases and deliveries
- **Project Status** — where each project stands, at a glance
- **Material Quantities** — material estimates per project
- **Financial Movements** and **Dataplan closing** — time-tracking data from the Dataplan API
- **Sync** with Gantt Excel and the web dashboards: every team sees the same numbers

</td>
<td valign="top">

**Problema:** gestão de projetos, status, quantitativos e financeiro eram planilhas separadas, conciliadas à mão.

**O que faz** — módulos desktop sobre um único banco PostgreSQL:
- **Gestão de Projetos** — obras, pavimentos, fases e entregas
- **Status de Projeto** — a situação de cada obra em um painel
- **Quantitativo de Materiais** — estimativas de material por obra
- **Movimentação Financeira** e **Fechamento Dataplan** — apontamentos de horas pela API do Dataplan
- **Sincronização** com o Gantt Excel e os painéis web: todos veem os mesmos números

</td>
</tr>
</table>

**Stack:** Python · Tkinter · PostgreSQL / Supabase (SQL functions, roles, migrations) · REST APIs · PyInstaller · Inno Setup

</details>

<details>
<summary><h3>✉️ Project Phase Automation · Automação das Fases de Projeto</h3></summary>

<table>
<tr><th width="50%">🇺🇸 English</th><th width="50%">🇧🇷 Português</th></tr>
<tr>
<td valign="top">

**Problem:** at the end of each project phase, an engineer wrote the client e-mail by hand, attached files, looked up contacts, sent a WhatsApp message and logged the delivery — slow, inconsistent and easy to get wrong.

**What it does** — **ten guided programs**, one per phase (Prerequisites → Conceptual Review → Basic Review → Pre-Executive → Executive: blocks, base, typical floors, attic), plus a **Term Manager**:
- **Step-by-step wizard** (credentials → project → floors → contacts → details → send) that blocks sending until every required field is filled
- Client data from the company **registration form** in the cloud database: client, e-mails, WhatsApp, project name, phase and builder
- **Project search** by name, ID, builder, client, e-mail or phone — fills the form in one click
- **Floor selection** from the ERP, flagging **revisions** automatically
- Sends a **branded HTML e-mail**, a **WhatsApp message** and **logs the delivery in the ERP**
- **Term Manager:** compatibility and completion terms sent for **e-signature (Autentique)**, with signature tracking
- Versioned installers from cloud storage, with in-app update check
- All slow calls run **in the background** — the screen never freezes

</td>
<td valign="top">

**Problema:** ao fim de cada fase, o engenheiro escrevia o e-mail ao cliente à mão, anexava arquivos, procurava contatos, mandava WhatsApp e registrava a entrega — lento, sem padrão e fácil de errar.

**O que faz** — **dez programas guiados**, um por fase (Pré-Requisitos → Revisão Conceitual → Revisão Básico → Pré-Executivo → Executivo: blocos, embasamento, tipos, ático), mais o **Gestão de Termos**:
- **Assistente passo a passo** (credenciais → projeto → pavimentos → contatos → detalhes → envio) que só libera o envio com tudo preenchido
- Dados do cliente da **Ficha de Cadastro** no banco: cliente, e-mails, WhatsApp, nome da obra, fase e construtora
- **Pesquisa de obras** por nome, ID, construtora, cliente, e-mail ou telefone — preenche o formulário em um clique
- **Seleção de pavimentos** vinda do ERP, marcando **revisões** automaticamente
- Envia **e-mail HTML com a identidade da empresa**, **mensagem no WhatsApp** e **registra a entrega no ERP**
- **Gestão de Termos:** termos de compatibilização e finalização enviados para **assinatura eletrônica (Autentique)**, com acompanhamento
- Instaladores versionados na nuvem, com verificação de atualização no próprio programa
- Tudo que é lento roda **em segundo plano** — a tela nunca trava

</td>
</tr>
</table>

**Stack:** Python · Tkinter · PostgreSQL (Supabase, function-only least-privilege role) · WhatsApp Cloud API · Autentique API · SMTP · PyInstaller · Inno Setup

</details>

<details>
<summary><h3>🌐 Web portals · Portais web — Client Portal, Management Dashboard, Intranet</h3></summary>

<table>
<tr><th width="50%">🇺🇸 English</th><th width="50%">🇧🇷 Português</th></tr>
<tr>
<td valign="top">

**Problem:** clients asked by e-mail "where is my project?", managers merged reports from several systems, and company news was scattered across group chats.

**What it does**
- **Client Portal** — clients log in and follow their own projects: phases, deliveries and documents. Admin area to invite clients (temporary password, password change on first access) and choose which projects each one sees.
- **Management Dashboard** — combines ERP, Gantt and Dataplan data, with its own accounts, permissions and PDF reports.
- **Intranet** — company portal for desktop and phone: news, team, birthdays, schedules and deliveries, with versioned content, sessions and an audit log.

</td>
<td valign="top">

**Problema:** clientes perguntavam por e-mail "como está meu projeto?", gestores juntavam relatórios de vários sistemas e os avisos da empresa se perdiam em grupos de mensagens.

**O que faz**
- **Portal do Cliente** — o cliente entra e acompanha os próprios projetos: fases, entregas e documentos. Área administrativa para convidar clientes (senha temporária, troca no primeiro acesso) e definir quais projetos cada um vê.
- **Painel de Gestão** — reúne dados do ERP, do Gantt e do Dataplan, com usuários próprios, permissões e relatórios em PDF.
- **Intranet** — portal interno para computador e celular: notícias, equipe, aniversariantes, escalas e entregas, com conteúdo versionado, sessões e registro de auditoria.

</td>
</tr>
</table>

**Stack:** JavaScript / TypeScript · Vercel serverless functions · Supabase (PostgreSQL + Edge Functions) · pdf-lib · Playwright (end-to-end tests)

</details>

<details>
<summary><h3>🏗️ Excel Estrutural — Structural engineering suite · Suíte de engenharia estrutural <sup>prototype · protótipo</sup></h3></summary>

<table>
<tr><th width="50%">🇺🇸 English</th><th width="50%">🇧🇷 Português</th></tr>
<tr>
<td valign="top">

**Idea:** bring modelling, detailing, CAD and BIM for structural projects into one suite built around how the team really works.

- **Central hub** that opens each tool standalone or linked to a project
- **Modelling** and **Detailing** of structural elements, exchanging floors between them
- **EX CAD** — DWG/DXF/SVG viewing, conversion and PDF output
- **EX BIM** — IFC / 3D view of the project
- Every tool works on its own; integration is optional

</td>
<td valign="top">

**Ideia:** reunir lançamento, detalhamento, CAD e BIM de projetos estruturais em uma suíte pensada no fluxo real da equipe.

- **Central** que abre cada programa sozinho ou ligado a uma obra
- **Lançamento** e **Detalhamento** de elementos estruturais, trocando pavimentos entre si
- **EX CAD** — visualização, conversão e PDF de DWG/DXF/SVG
- **EX BIM** — visualização IFC / 3D da obra
- Cada programa funciona sozinho; a integração é opcional

</td>
</tr>
</table>

**Stack:** Python · Rust (CAD/BIM components) · WGSL (GPU shaders) · DXF / IFC

</details>

<details>
<summary><h3>📐 DXF Manager · Gerenciador de DXF — CAD automation</h3></summary>

<table>
<tr><th width="50%">🇺🇸 English</th><th width="50%">🇧🇷 Português</th></tr>
<tr>
<td valign="top">

**Problem:** hours spent on repetitive CAD tasks — rescaling drawings, redrawing tables, drawing floor diagrams.

- **DXF Analyzer** — layers, entity types and commands in a drawing
- **DXF Scaler** — one file or a whole folder
- **Vertical floor diagram** generated from the structural software's table
- **Excel → DXF** — spreadsheets become CAD tables
- **Variable rebar block** — X/Y points into a drawing, with variable bar lengths calculated
- **DXF cleanup** and batch processing

</td>
<td valign="top">

**Problema:** horas em tarefas repetitivas de CAD — escalar desenhos, redesenhar tabelas, montar esquemas de pavimentos.

- **Analisador de DXF** — layers, tipos de entidade e comandos do desenho
- **Escalador de DXF** — um arquivo ou uma pasta inteira
- **Esquema vertical** de pavimentos gerado a partir da tabela do software estrutural
- **Excel → DXF** — planilhas viram tabelas no CAD
- **Bloco variável** — pontos X/Y viram desenho, com cálculo dos ferros variáveis
- **Tratamento de DXF** e processamento em lote

</td>
</tr>
</table>

**Stack:** Python · Tkinter · ezdxf · Shapely · openpyxl

</details>

<details>
<summary><h3>🧰 Other internal tools · Outras ferramentas internas</h3></summary>

| Tool · Ferramenta | 🇺🇸 What it does | 🇧🇷 O que faz | Stack |
|---|---|---|---|
| **Program Library** · Biblioteca de Programas | Internal "app store": catalog of company programs with versions, users and silent installs — at the office or from home | "Loja de apps" interna: catálogo de programas com versões, usuários e instalação silenciosa — no escritório ou em casa | Python · React · Vite · Supabase |
| **Info Fase** | Tracks the documents each phase requires (Yes / No / N/A), with charts and PDF / PNG / XLSX / CSV export | Controla os documentos exigidos em cada fase (Sim / Não / N/A), com gráficos e exportação PDF / PNG / XLSX / CSV | Python · Tkinter · matplotlib · openpyxl |
| **Structural calculators** · Calculadoras estruturais | Torsion, progressive collapse, pile caps, cantilevers | Torção, colapso progressivo, blocos, balanços | Python · HTML |
| **ADM Online** | Time-off / vacation scheduling and expense reimbursement | Folgas, férias e reembolso de despesas | Python · Tkinter |

</details>

---

## 📈 Contribution snapshot · Contribuições

> 🇺🇸 Commits I authored in company repositories (all private), counted from git history.
> 🇧🇷 Commits de minha autoria nos repositórios da empresa (todos privados), contados no histórico do git.

| Project · Projeto | Commits | Since · Desde |
|---|---:|---|
| Gantt Excel | 950 | 09/2025 |
| Phase Automation · Automação de Fases | 832 | 04/2025 |
| General tools & Program Library · Ferramentas gerais e Biblioteca | 689 | 10/2024 |
| ERP | 508 | 11/2025 |
| Web portals · Portais web | 433 | 07/2025 |
| DXF Manager · Gerenciador de DXF | 314 | 09/2024 |
| ADM Online | 119 | 11/2024 |
| Info Fase | 99 | 10/2025 |
| Excel Estrutural *(prototype · protótipo)* | 72 | 10/2026 |
| Structural calculators · Calculadoras | 20 | 08/2025 |
| **Total** | **≈ 4,000** | |

---

## 🛠️ Tech stack · Tecnologias

<div align="center">

**Languages · Linguagens**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

**Desktop & data · Desktop e dados**

![Tkinter](https://img.shields.io/badge/Tkinter-3776AB?style=for-the-badge&logo=python&logoColor=white)
![matplotlib](https://img.shields.io/badge/matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)
![openpyxl](https://img.shields.io/badge/Excel_(openpyxl)-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![ReportLab](https://img.shields.io/badge/PDF_(ReportLab)-B30B00?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)
![ezdxf](https://img.shields.io/badge/CAD_(ezdxf)-E51050?style=for-the-badge&logo=autodesk&logoColor=white)
![PyInstaller](https://img.shields.io/badge/PyInstaller-2B5B84?style=for-the-badge&logo=python&logoColor=white)
![Inno Setup](https://img.shields.io/badge/Inno_Setup-0078D6?style=for-the-badge&logo=windows&logoColor=white)

**Cloud, database & web · Nuvem, banco e web**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![REST API](https://img.shields.io/badge/REST_APIs-009688?style=for-the-badge&logo=fastapi&logoColor=white)

**Integrations & tools · Integrações e ferramentas**

![WhatsApp](https://img.shields.io/badge/WhatsApp_Cloud_API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)
![Outlook](https://img.shields.io/badge/Outlook_SMTP-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

**Also worked with · Também trabalhei com** <sub>(university & side projects · faculdade e projetos paralelos)</sub>

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

</div>

---

## 🧩 How I work · Como eu trabalho

| Principle · Princípio | 🇺🇸 In practice | 🇧🇷 Na prática |
|---|---|---|
| **Users first** · Usuário em primeiro lugar | Plain-language screens, step-by-step wizards, helpful empty states and help written for non-technical colleagues | Telas em linguagem simples, assistentes passo a passo, telas vazias que explicam o que fazer e ajuda escrita para quem não é da área |
| **Never freeze the screen** · Tela que não trava | Network, database and API calls run in the background; windows open instantly | Rede, banco e APIs rodam em segundo plano; as janelas abrem na hora |
| **Secure by default** · Seguro por padrão | Each app uses its own least-privilege database role that can only call the functions it needs | Cada programa usa um usuário de banco com permissão mínima, que só executa as funções de que precisa |
| **Test before shipping** · Testar antes de liberar | Automated UI checks against fake databases and mocked APIs — tests never touch production or send real messages | Testes automáticos de interface com banco falso e APIs simuladas — nunca tocam a produção nem enviam mensagens reais |
| **Ship safely** · Entrega segura | Versioned installers, automatic update checks and a simple rollback path | Instaladores versionados, verificação automática de atualização e caminho simples de volta |
| **Document as I go** · Documentar junto | A README for users and one for IT/support, plus SQL references | Um README para usuários e outro para TI/suporte, além de referências de SQL |

---

## 📊 GitHub stats · Estatísticas

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=FelipeBona&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&bg_color=0D1117&title_color=00D9FF&icon_color=00D9FF&text_color=C9D1D9&border_radius=10" alt="GitHub stats"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=FelipeBona&layout=compact&langs_count=8&hide_border=true&bg_color=0D1117&title_color=00D9FF&text_color=C9D1D9&border_radius=10" alt="Top languages"/>

<img src="https://github-readme-streak-stats.herokuapp.com?user=FelipeBona&hide_border=true&background=0D1117&stroke=00D9FF&ring=00D9FF&fire=FF6B00&currStreakLabel=00D9FF&sideNums=FFFFFF&sideLabels=C9D1D9&dates=8B949E" alt="GitHub streak"/>

<sub>🇺🇸 Public cards count only part of my work — most repositories are private.<br/>🇧🇷 Os cartões públicos mostram só parte do trabalho — a maioria dos repositórios é privada.</sub>

</div>

---

## 🌱 Currently learning · Estudando agora

| | 🇺🇸 English | 🇧🇷 Português |
|---|---|---|
| ☁️ | **Cloud architecture** — serverless, managed Postgres, storage and access policies | **Arquitetura em nuvem** — serverless, Postgres gerenciado, storage e políticas de acesso |
| 🔐 | **Security** — authentication flows, row-level security and auditing | **Segurança** — fluxos de autenticação, row-level security e auditoria |
| ✅ | **Testing & CI/CD** — end-to-end tests and release pipelines | **Testes e CI/CD** — testes ponta a ponta e pipelines de entrega |
| 🦀 | **Rust** — performance-critical CAD/BIM components | **Rust** — componentes de CAD/BIM que exigem desempenho |

---

## 📬 Let's talk · Vamos conversar

<div align="center">

🇺🇸 Interested in engineering software, automation or a full-stack project? I'd love to hear from you.<br/>
🇧🇷 Quer conversar sobre software para engenharia, automação ou um projeto full stack? Será um prazer.

<br/>

<a href="https://www.linkedin.com/in/felipe-bona-regis-karmann-174943213/"><img src="https://img.shields.io/badge/LinkedIn-Let%27s_connect_%C2%B7_Conectar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" height="34" alt="LinkedIn"/></a>
&nbsp;
<a href="mailto:felipebonaregiskarmann@gmail.com"><img src="https://img.shields.io/badge/E--mail-Write_to_me_%C2%B7_Escreva-EA4335?style=for-the-badge&logo=gmail&logoColor=white" height="34" alt="E-mail"/></a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00D9FF,50:005F87,100:0D1117&height=110&section=footer" width="100%" alt=""/>

<sub>© 2026 Felipe Bona Regis Karmann</sub>

</div>
