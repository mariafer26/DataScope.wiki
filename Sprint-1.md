#  DataScope Project Wiki

##  Table of Contents 

## 1. [Executive Summary](#1-executive-summary)
- [Business description](#business-description)  
- [Founders / Management Team](#founders--management-team)  
- [Products / Services](#products--services)  
- [Target Market](#target-market)  
- [Competition](#competition)  
- [Short- and Long-Term Objectives](#short--and-long-term-objectives)  

## 2. [Business Description](#2-business-description)
- [History and Background](#history-and-background)  
- [Mission and Vision](#mission-and-vision)  
- [Values](#values)  

## 3. [Market Analysis](#3-market-analysis)
- [Market Research](#market-research)  
- [Market Segmentation](#market-segmentation)  
- [Target Customers](#target-customers)  
- [Competitor Analysis](#competitor-analysis)  

## 4. [Product or Service](#4-product-or-service)
- [Product / Service Description](#product--service-description)  
- [Value Proposition](#value-proposition)  
- [Product Life Cycle](#product-life-cycle)  

## 5. [Implementation](#5-implementation)
- [Timeline](#timeline)  
- [Key Milestones](#key-milestones)  
- [Required Resources](#required-resources)  

## 6. [Code Development](#6-code-development)
- [Functional Compliance](#1-functional-compliance)
- [Technical Development Management](#2-technical-development-management)


## 7. [Functional Test Case Design](#7-functional-test-case-design)
- [Test cases](#1-test-cases)
- [Testing and error execution](#2-testing-and-error-execution)
- [Connection HU-CPErrors](#3-Connection-HU-CPErros)

## 8. [Software Quality and Extras](#8-software-quality-and-extras)
- [Naming Standards](#1-naming-standards)
- [Static Code Analysis](#2-static-code-analysis)
- [Continuous Integration Pipeline](#3-continuous-integration-pipeline)
- [Security Analysis](#4-security-analysis)

## 9. [Meetings Evidence](#9-meetings-evidence)

## 10. [Sources and References](#10-sources-and-references)

***

# **Business Plan** 

## 1. Executive Summary

### Business description
DataScope is a web platform that transforms the way organizations access the information contained in their files and databases. Our product allows users to perform natural language queries on spreadsheets (Excel) or relational databases, obtaining immediate answers in the form of tables, statistics, and visualizations.

The problem we solve is the technical barrier that small and medium-sized businesses, foundations, and large organizations face when working with data: they currently rely on specialized SQL or analytics personnel to extract useful information, which generates high costs, long times, and delayed decisions.

DataScope's value proposition lies in democratizing access to data, eliminating the need for technical knowledge and giving any user the ability to quickly obtain clear and reliable information. This makes DataScope an innovative solution that combines artificial intelligence and ease of use, specifically designed for the Colombian and Latin American business context.

### Founders / Management Team
## Relevant Experience of the Team

The project team is composed of developers and engineers with solid academic and professional backgrounds. Each member contributes hands-on experience in areas such as:

- **Software Development (Python & Django):** Strong expertise in backend frameworks, database design, and API consumption.  
- **Frontend Development (HTML, CSS, JavaScript):** Ability to design and implement responsive, user-friendly interfaces.  
- **DevOps and CI/CD:** Experience with GitHub Actions pipelines, automated testing, and static code analysis to ensure high-quality standards.  
- **Security Practices:** Knowledge of tools like Bandit and secure coding practices to protect applications from vulnerabilities.  
- **Agile Methodologies:** Experience applying Scrum and Kanban for iterative development, improving adaptability and collaboration.  

This relevant experience ensures the team can meet technical requirements while also maintaining industry standards in software engineering.

---

## Coherence and Complementarity of Skills

The team’s composition emphasizes balance and complementarity:  

- **Backend & Infrastructure:** Developers specialized in Django and database management guarantee robust and scalable system foundations.  
- **Frontend & UX:** UI/UX-oriented developers ensure intuitive and visually coherent user experiences.  
- **Quality & Security:** Dedicated roles for testing, CI/CD pipeline integration, and security scanning strengthen reliability and trustworthiness of the project.  
- **Project Coordination & Agile Practices:** A management layer that ensures smooth coordination, sprint planning, and alignment of deliverables with project goals.  

This blend of skills creates a coherent, well-rounded team capable of covering the entire lifecycle of the project — from design to deployment and maintenance — ensuring both technical quality and strategic direction.


### Products / Services

**DataScope** is an artificial intelligence–based web platform that allows any user to query data in natural language, without requiring technical knowledge of SQL or programming.

Our main products and services include:

- **Data loading and management**: seamless integration with Excel files and relational databases.  
- **Natural language queries**: users ask simple questions and receive precise, context-aware answers.  
- **Automatic results visualization**: generation of tables, statistics, and graphs for quick interpretation.  
- **Access control and security**: user and role management to ensure privacy and reliability.  

DataScope’s innovation lies in its focus on simplicity. Unlike traditional Business Intelligence tools (such as Power BI or Tableau), which require technical skills or prior training, DataScope provides an **intuitive conversational interface** that reduces the learning curve to zero.

This product aligns with the needs of the target market (SMEs, non-profit foundations, and Latin American organizations) because it:

- **Reduces costs** by lowering dependence on specialized personnel.  
- **Accelerates decision-making** through faster and more accessible insights.  
- **Democratizes access to information**, enabling any employee to analyze data effectively.  


### Target Market

DataScope’s target market is primarily comprised of:

- **Small and medium-sized enterprises (SMEs)** in Colombia and Latin America that rely on Excel or databases to manage information but lack specialized data analysis teams.  
- **Foundations and non-profit organizations** that need to leverage their data for reporting but lack the resources to hire technical staff.  
- **Large companies** with complex internal processes seeking fast, accessible solutions to democratize access to information across their employees.  

#### Comparative Strengths
- **Accessibility and simplicity**: requires no technical knowledge, making adoption easier.  
- **Local focus**: specifically designed for the Latin American market, considering regional needs and constraints.  
- **Competitive cost**: reduces the need for hiring data analysts, providing a key advantage for SMEs and non-profits with limited budgets.  

#### Comparative Weaknesses
- **Competition with established tools**: strong market players such as Power BI, Tableau, or Google Data Studio.  
- **Dependence on digital infrastructure**: adoption may be slower in organizations with low levels of digitalization.  
- **Initial scalability challenges**: as an emerging product, DataScope must prove its stability and reliability against established solutions.  


### Competition

There are various solutions for data analysis and business intelligence (BI) on the market today, including tools such as Power BI, Tableau, Google Looker Studio, and advanced spreadsheets such as Excel and Google Sheets. These platforms offer a high level of functionality and visualization, but they have significant limitations for our business's target audience.

Our solution differs from these alternatives because it combines accessibility, simplicity, and low cost. Through a conversational approach in natural language, it allows users to interact directly with their data without the need for SQL or advanced statistics knowledge. In addition, it is specifically designed for SMEs, foundations, and universities, sectors that are typically underserved by traditional platforms due to their high costs or complexity. The application not only returns tables with query results, but also generates automatic statistics and visualizations tailored to the type of question, democratizing data analysis and allowing more organizations to leverage their information to make better decisions.

### Short- and Long-Term Objectives
#### Short-Term Goals
* Finalize integration with external databases: Complete the connection to external databases and table selection, allowing the user to connect to at least one type of external database and select the desired table. This will increase flexibility. (3 weeks)

* Strengthen security and user management: Implement role management and password recovery. The system will distinguish between admin and user roles and support email-based recovery. (5 weeks)

* Improve data export and reporting: Finish the function to export results to PDF, including charts and tables. The system will generate a valid PDF with at least one query exported with a table and a chart, enabling users to share and document their results. (3 weeks)

#### Long-Term Goals
* Scalability and robustness in data integration: Expand support to multiple data sources (PostgreSQL, MySQL, SQL Server, Google Sheets) and allow for seamless switching between them.

* Optimization of user experience and advanced visualization: Implement interactive and advanced visualizations (dashboards, dynamic filters) and allow users to save queries/analyses as favorites, using libraries like Plotly/Dash.

* Optimization of the natural language query engine: Improve the accuracy and robustness of the NL→SQL model with error handling, intelligent suggestions, and the option to select between different LLMs.

* Production deployment with a focus on usability and compatibility: Ensure a fully responsive web interface with support for various devices, performance optimization, and real-world user testing


***

## 2. Business Description

### History and Background
The DataScope project arises from the need to make data analysis more accessible for organizations that lack specialized technical staff. In many cases, small businesses, foundations, and school administrators have relevant data (sales, students, donations, inventories) but lack the tools and technical knowledge to transform it into useful information for decision-making.
The project’s development has been marked by several key milestones:

The beginning with Sprint 0, where it was defined that the main obstacle for many organizations was the lack of technical skills to manipulate and analyze data. The proposed solution was a platform capable of translating natural language questions into SQL queries, generating clear and visual results.

The construction of the Minimum Viable Product (MVP), which included the first functionalities: user registration and login, CSV/XLSX file upload, natural language query input, and results visualization in tables.

First completed functionalities, which achieved user registration and login, data upload from files, natural language questions, translation to SQL, and results visualization in tables. Basic statistics (maximum, minimum, average, median) were also automated.

The current stage, where the focus is on expanding the platform’s flexibility with external database connections, results export to PDF, and specific table selection.


### Mission and Vision

### Mission
Our mission is to make data analysis accessible, providing small and medium-sized organizations, foundations, and educational environments with an intuitive tool that transforms information into knowledge without the need for specialized technical skills.
With DataScope, anyone can ask questions in natural language and receive clear answers, accompanied by understandable metrics and visualizations, making it easier to make informed decisions and use data strategically in everyday activities.

### Vision
We envision ourselves as an accessible and reliable Business Intelligence platform, recognized for simplifying the way users interact with their data.
In the long term, we aim to establish ourselves as a solution that combines cutting-edge technology (AI and interactive visualization) with a simple, secure, accessible, and adaptable user experience, so that organizations of any size can leverage the value of their data to grow, innovate, and create impact.


### Values
DataScope exists to make data analysis accessible for organizations without specialized staff. These values guide the product and the way we work.

#### Accessibility first
We build for non-technical users. Interfaces, wording, and defaults must be understandable without SQL or analytics skills.  
**In practice:** simple upload flow, clear empty states, descriptive errors, and examples directly in the UI.

#### Clarity over complexity
Results should be immediately actionable: a readable table, basic statistics (mean, median, min, max), and a suggested chart when it helps.  
**In practice:** opinionated defaults instead of exposing raw technical options.

#### Data privacy & security
User data belongs to users. We protect it with role-based access, per-user isolation, and safe query execution.  
**In practice:** least-privilege defaults, secure credential handling, SQL-injection protection, and activity logging.

#### Reliability you can trust
The platform should “just work,” especially for small teams with limited resources.  
**In practice:** tests for core flows (upload → validate → query → results), error handling, and transparent messages when something goes wrong.

#### Continuous learning
We iterate based on real usage and feedback.  
**In practice:** weeklies, issue triage, and small, frequent improvements.

#### Integrity & transparency
We do not over-promise or “fake” results.  
**In practice:** if a question can’t be interpreted, the system explains why and suggests a valid alternative.

***

## 3. Market Analysis

### Market Research
#### Goal
Validate the need for a natural-language data tool for non-technical users in Colombia/LatAm and identify gaps relative to BI and LLM-based tools.

#### Method
- Desk research of BI and “chat-with-your-data” tools (Power BI, Tableau, Google Looker Studio; Wiz.ai, YData.ai; ChatGPT Code Interpreter).
- Problem interviews and one early prototype test (08/02/2025) with a target user (feedback: intuitive design; make the upload button more visible; answers easy to understand).
- Internal review of Sprint-1 behavior across the core flow (upload → preview → metrics → question).

#### Findings
- **Clear pain:** SMEs, foundations, and schools store data in Excel/relational DBs but rely on scarce/expensive analysts—decisions are delayed and costs rise.
- **BI adoption barrier:** powerful but complex and costly for small teams; training/setup time is non-trivial.
- **LLM tools:** strong for ad-hoc analysis but lack direct, safe connectors to user-owned relational databases and raise privacy concerns.
- **Minimum delightful output:** after a question, users expect a small readable table, basic statistics, and a reasonable default chart.
- **Local context matters:** Spanish UX, low-friction onboarding, and competitive pricing are decisive in LatAm.

#### Opportunities
- Win with simplicity + local focus (Spanish UX, pricing, support).
- Provide secure connectors and transparent SQL execution.
- Optimize the first 5 minutes: upload → see metrics + chart → ask another question.

#### Risks to manage
- Strong brand recognition of global BI vendors.
- Dependency on a single LLM provider (mitigate with backend abstraction and robust error handling).

### Market Segmentation
#### Priority segments and fit

| Segment                       | Typical Roles                     | Core Needs                                 | Pain Points                          | Buying Criteria                          | DataScope Fit                                                  |
|-------------------------------|-----------------------------------|--------------------------------------------|--------------------------------------|------------------------------------------|---------------------------------------------------------------|
| SMEs (Colombia/LatAm)         | Owner, Ops Lead, Accountant       | Quick answers from Excel/DBs; simple charts; export | No analysts; BI tools feel heavy/expensive | Low learning curve, fast value, fair price | NL questions, auto basic metrics, simple visualizations        |
| Foundations / NGOs            | Program Director, Grant Manager   | Reporting, donor KPIs, auditable results   | Limited budget/tech staff             | Privacy, traceability, affordability      | Roles, history, PDF export (planned), clear metrics            |
| Educational administration    | Registrar, Academic Coordinator   | Enrollment/grades/attendance views         | Many spreadsheets, little time        | Ease of use, reliable summaries           | Upload, validate, auto-metrics, visualizations                 |
| Departments in larger orgs (pilot teams) | Ops/Finance Leads                 | Self-serve insights without IT queue       | IT bottlenecks, long BI setup         | Fast deployment, minimal training         | Browser-based, no heavy stack, secure connectors               |


**Primary ICP for GTM:** SMEs and NGOs in LatAm managing CSV/XLSX (aligned with MVP file sizes noted in the project: ~2–50 MB) and small relational DBs, needing fast, trustworthy answers without hiring analysts.

### Target Customers

* Small business owners: Individuals who need to understand their data to make strategic decisions but lack technical expertise in data analysis or database management.
* Non-technical users: Individuals who want to access and understand important information from unstructured data using simple tools.
* Foundation directors: Leaders interested in leveraging unstructured data (such as records or documents) to improve programs and manage resources without technical knowledge in analysis.
### Key insights:
* Preference for simple, intuitive interfaces.
* Demand for actionable and understandable insights.
* Need for affordable, accessible solutions.
* Value placed on flexible data integration.
* Strong emphasis on stability, scalability, and support.

### Competitor Analysis

The data analysis tools market includes several established and emerging players. DataScope competes primarily with **Business Intelligence (BI) platforms** and **AI-based solutions**.

#### Main Competitors

1. **Power BI (Microsoft)**  
   - **Strengths**: Deep integration with Microsoft products, large user community, advanced visualizations, enterprise-level support.  
   - **Weaknesses**: Steep learning curve, requires technical knowledge for complex setups, increasing scalability costs.  

2. **Tableau (Salesforce)**  
   - **Strengths**: High-quality visualizations, advanced analytics, strong positioning among large enterprises.  
   - **Weaknesses**: High licensing costs, technical learning curve, more suitable for professional analysts.  

3. **Google Data Studio (Looker Studio)**  
   - **Strengths**: Native integration with Google Workspace, free basic version, easy report sharing.  
   - **Weaknesses**: Limited advanced features, dependent on stable internet, less customization compared to Tableau.  

4. **LLM-based solutions** (e.g., ChatGPT with Excel or SQL plugins)  
   - **Strengths**: Natural language queries, fast response generation, immediate cloud access.  
   - **Weaknesses**: Limited adaptation to local business contexts, security and privacy risks, reliance on external services.  

#### DataScope’s Advantages
- **Ease of use**: conversational interface with no learning curve.  
- **Local focus**: designed for Latin American companies with limited technological resources.  
- **Competitive cost**: affordable for SMEs and NGOs.  
- **Security and control**: user and role management tailored to small and medium-sized organizations.  

#### Competitive Challenges
- Competing with the global strength and recognition of brands like Microsoft, Salesforce, and Google.  
- Building trust in stability, reliability, and scalability as an emerging product.  



***

## 4. Product or Service

### Product / Service Description

**DataScope** is a web-based data analysis platform that enables natural language queries on Excel files and relational databases, delivering immediate results in the form of tables, statistics, and visualizations.

#### Key Features
- **Easy data loading**: seamless integration with Excel files and connection to relational databases.  
- **Natural language queries**: users can ask written questions conversationally and receive accurate answers.  
- **Automatic visualizations**: generation of tables, graphs, and statistics to facilitate information interpretation.  
- **User and role management**: access control and security to protect organizational data.  
- **Intuitive chat-like interface**: simple and user-friendly design that eliminates the learning curve.  

#### Key Customer Benefits
- **Time savings**: immediate responses without relying on technical staff.  
- **Cost reduction**: minimizes the need to hire specialized data analysts.  
- **Democratized access**: empowers any employee, regardless of technical background, to access valuable information.  
- **Improved decision-making**: agile and reliable data access to respond quickly to business needs.  
- **Local adaptation**: designed with the Latin American market in mind, prioritizing accessibility and simplicity.  

### Value Proposition

**DataScope** provides organizations with a fast, simple, and accessible way to extract insights from their data—without requiring SQL knowledge or complex analysis tools.  

#### Client Problem
SMEs, foundations, and companies in Latin America often store their data in Excel or relational databases, but face three main barriers:  

- **High costs** due to reliance on specialized personnel.  
- **Delays** in obtaining reports and actionable insights.  
- **Adoption challenges** with traditional BI tools (e.g., Power BI, Tableau) that demand technical training.  

#### Our Solution
DataScope overcomes these barriers with a **conversational platform** that enables natural language queries and delivers immediate answers in the form of tables, statistics, and visualizations.  

#### Unique Value Proposition
- **Democratized access to data**: any user can ask questions and obtain clear, reliable information.  
- **Reduced costs and time**: faster decision-making without depending on specialized analysts.  
- **Local focus**: designed with the specific needs and limitations of Latin American organizations in mind.  
- **Innovation**: combines simplicity and precision through the use of an LLM tailored for business data.  


***

## 5. Implementation

### Timeline

The development is expected to take approximately 4 months:

**1. Month 1 – Planning and design**
* Definition of functional and technical requirements.
* Design of the application architecture (backend in Django, frontend in Bootstrap, integration with LLM).
* Development of initial interface prototypes.

**2. Month 2 – Start of implementation**
* Development of the data intake module (Excel/CSV upload and connection to relational databases).
* Integration of the natural language engine to convert questions into SQL.
* First functional prototype with data loading.

**3. Month 3 – Sprint 2 delivery**
* Initial visualization of results in tables.
* Implementation of automatic graphs and statistics.
* Implementation of more LLMs.

**4. Month 4 – Final delivery**
* Correction of critical errors.
* Deployment in production environment.
* Technical documentation.
* Presentation of the final version of the application.

### Key Milestones

**Definition of requirements and architecture design (Month 1)**
This milestone ensures that the project starts on a solid foundation, including the specification of functionalities, the technical design of the architecture in Django and Bootstrap, as well as the initial interface prototypes. It serves as a guide for the following development phases.

**First functional prototype with data loading (Month 2)**
The implementation of the data ingestion module and initial integration with the natural language engine provide an early functional prototype. This milestone is key because it validates the technical feasibility of the project and allows for initial feedback.

**Sprint 2 delivery (Month 3)**
The incorporation of results tables, interactive graphs, and automatic statistics marks a fundamental milestone, as it brings the application closer to its core value proposition: offering users clear insights without the need for technical knowledge. The integration of multiple LLMs enhances the robustness of the system.

**Delivery and deployment of the final version (Month 4)**
This milestone represents the culmination of development, including critical bug fixes, technical documentation, and deployment in a production environment. It culminates with the official presentation of the final version of the application, ready for adoption by users.

### Required Resources
#### People

- **Backend Developer (Django, pandas).**  
  *Why:* file ingestion, validation, NL→SQL integration, query execution, and basic metrics (FR17 delivered).

- **Frontend/UI (Bootstrap).**  
  *Why:* clean upload flow, readable tables, metrics blocks, and simple charts; responsive layout.

- **LLM/NLP Integrator.**  
  *Why:* prompt design, safe SQL generation, and helpful error messaging/fallbacks.

- **QA/Tester.**  
  *Why:* validate core flows (upload → preview → metrics → question), negative cases, and usability feedback.

- **DevOps (part-time).**  
  *Why:* environment setup, secrets, logging; simple CI to run tests and lint checks.

#### Technology & Services

- **Web stack:** Django (current MVP with templates + Bootstrap).  
  *Justification:* fast iteration for auth, views, and forms.

- **Data/compute:** pandas, openpyxl/xlrd for CSV/XLSX; SQL connectors (e.g., psycopg2/MySQL client) per the architecture.  
  *Justification:* robust tabular processing and DB connectivity.

- **Relational DB (PostgreSQL/MySQL).**  
  *Justification:* store users/roles, histories, saved analyses.

- **LLM API (OpenAI, via server-side integration).**  
  *Justification:* NL→SQL translation with controlled execution.

- **Charts:** Chart.js or Plotly (as planned in architecture).  
  *Justification:* clear visual defaults for non-technical users.

- **Export:** WeasyPrint or ReportLab (planned).  
  *Justification:* PDF reporting for sharing/audits.

- **Hosting:** small cloud VM/container runtime sized to current load (projected 2–4 concurrent users, files around 2–50 MB).  
  *Justification:* matches non-functional requirements already defined.

- **CI/CD:** GitHub Actions for tests and lint.  
  *Justification:* keep MVP stable as the team commits.

#### Security & Compliance

- Secrets management (API keys, DB credentials).
- Role-based access and per-user data isolation.
- SQL-injection protection and safe execution.
- Activity logs for key actions (login, uploads, queries).

#### Deliverables already in Sprint 1 (MVP1)

- CSV/XLSX upload & validation (FR6, FR8).
- Data preview + basic statistics (FR17: mean, median, min, max).
- Natural-language question input and NL→SQL execution for simple cases (FR10, FR11 partial).
- Formatted results (tables; basic visuals planned/initial).
- Auth: registration and login (FR1, FR2).
- History groundwork (as per architecture/plan).

#### Out of scope for Sprint 1 (planned next)

- Additional external DB connectors beyond the first supported engine.
- Full PDF export experience.
- Advanced dashboards (filters, cross-charts).

---

## 6. Code Development

## Sprint 1 - Development

### 1. Functional Compliance (Sprint 1 → MVP1)

**Planned User Stories in Sprint 1:**

| FR     | Name                               | Status         | Notes                                           |
|--------|------------------------------------|----------------|------------------------------------------------|
| FR1    | User Registration                  | Completed      | Functional registration, data stored correctly |
| FR2    | User Login                         | Completed      | Successful login and redirection to dashboard  |
| FR6    | Upload CSV/XLSX Files              | Completed      | Files are uploaded and processed successfully  |
| FR8    | Tabular Structure Validation       | Completed      | Empty/invalid files rejected with error message|
| FR10   | Natural Language Questions         | Completed      | Input field and backend integration working, and excels analysis|
| FR11   | SQL Conversion (LLM)               | Partial        | Works for simple queries; needs improvement for complex cases|
| FR12   | Display Response to User           | Completed      | Results shown in formatted table with the responses storaged |
| FR17   | Automatic Basic Metrics            | Completed      | Mean, median, max, min displayed for numerics in a clean organized table |

**Conclusion:** MVP1 delivers most critical features according to what was assigned from the planning phase. Persistent sessions and LLM→SQL conversion require improvements in Sprint 2.


### 2. Technical Development Management

- **Version Control with Git**  
  Main branch `master` holds MVP1; development occurs in `main/...`  branches under GitHub Flow, also, each of the member via git can pull and push from their local branches.

- **Repository Integrity**  
  All MVP1 code is present in `master`, including `requirements.txt`, Django setup, static files, and others.

- **Commit Convention**  
  Not all, but some of the messages use prefixes such as `feat:`, `fix:`, `refactor:` for consistency and easier analysis and evaluation of errors. But also is a improvement goal for the next sprint.

- **Pull Requests & Code Reviews**  
  Merges only happen through PRs with revisions on each weeklie and internal meetings.




## 7. Functional Test Case Design

## 1. Test cases

All User Stories (US) from Sprint 1 include acceptance criteria and functional test cases (TC) documented in GitHub. Each test case is linked to its corresponding US and traced against its acceptance criteria. The acceptance criteria follow the Given / When / Then format. Here are some examples.

### FR1 – User Registration

- **Successful Registration**  
  Given the `/register` page, when I enter a valid name, email, and password and submit, then the account is created, a success message is displayed, and the user is redirected to the home page.

- **Form Validations**  
  Given the `/register` page, when I leave required fields empty or enter invalid formats (e.g., malformed email, short password), then specific error messages are shown per field and the account is not created.

- **Duplicate Email**  
  Given an already registered email, when I try to register it again, then the system rejects the registration and informs that the email already exists.

- **Persistence and Session**  
  Given a successful registration, when I log in again, then the user exists in the database and can access the system.


### FR2 – Login

- **Valid Login**  
  Given the `/login` page and a registered user, when I enter valid credentials, then I access the application (home or dashboard) and the session is maintained.

- **Invalid Login**  
  Given the `/login` page, when I enter incorrect credentials, then an error message is displayed and I remain on the same page.


### FR6/FR8 – File Upload and Data Preview

- **Supported Extensions**  
  Given the `/upload` page, when I upload a valid `.csv` or `.xlsx` file, then the system processes the file and displays a data preview.

- **Consistent Preview**  
  Given a file with headers and rows, when the preview is rendered, then headers appear as table headers and cells align with their respective columns.

- **Unsupported Format**  
  Given the `/upload` page, when I try to upload a format other than `.csv` or `.xlsx`, then an error message appears and the file is not processed.


### FR17 – Basic Metrics

- **Numeric Column Calculation**  
  Given a dataset with numeric columns, when the file is processed, then cards are displayed per column showing Mean, Median, Min, Max, and Count, ignoring nulls.

- **Formatting and Rounding**  
  Given numeric columns with decimals, when metrics are rendered, then values are rounded and use consistent formatting.


### FR12 – Display Response to User

- **Tabular Detection**  
  Given the backend returns a list of dictionaries or a list of lists, when the response is displayed, then a table is rendered with automatic headers.

- **Sorting**  
  Given a rendered table, when I click on a column header, then the table is sorted ascending/descending by that column.

- **Textual Response**  
  Given the backend returns a string, when the response is displayed, then it is rendered as a readable text block.


### FR10 – Natural Language Question

- **NLQ Input**  
  Given a field to write a question, when the user submits a valid question (e.g., “Which city has the most records?”), then the backend processes the query.

- **Dual Response**  
  Given a valid question, when the system responds, then the “answers” output is displayed.


## 2. Testing and error execution
Several test cases were executed using CSV/XLSX files, which can be found in the “media” section of the code repository on GitHub. Additionally, login and user registration functionalities were tested. These files were processed and delivered according to the previously defined requirements (Upload CSV/XLSX Files, Tabular Structure Validation, Natural Language Questions, Display Response to User, Automatic Basic Metrics).

### Test Evidence  
<img width="921" height="515" alt="image" src="https://github.com/user-attachments/assets/ce94bcd9-56bc-4765-866d-261d9f0ff93e" />
<img width="921" height="419" alt="image" src="https://github.com/user-attachments/assets/605b2fdf-dc0f-444f-bf58-c628595fed82" />
<img width="576" height="380" alt="image" src="https://github.com/user-attachments/assets/e3f1dc2f-942d-45d3-8089-7aaed4fed2c6" />
<img width="921" height="501" alt="image" src="https://github.com/user-attachments/assets/1f1511b3-52a4-4878-839c-5f70be58c973" />

## Bug Reports
<img width="921" height="492" alt="image" src="https://github.com/user-attachments/assets/b063b1da-3ffd-444e-b961-fe4e3e5bfad6" />

### BUG-001 — 403 “CSRF verification failed” on `/login/`

- **Area:** Authentication  
- **Environment:** Dev — Django 5.2.5, Python 3.13, SQLite, DEBUG=True  
- **Evidence:** 403 screen with message “CSRF token from POST incorrect.”

**Steps to Reproduce:**
1. Open `/login/`.
2. Enter username and password.
3. Submit the form.

**Expected Result:**
- If credentials are valid, log in and redirect to Home/Dashboard.
- If invalid, show error on the form and remain on the page.

**Actual Result:**
- 403 Response: “CSRF verification failed. CSRF token from POST incorrect.”

**Probable Causes:**
- Missing `{% csrf_token %}` inside `<form>` in `templates/login.html`.
- Submission via fetch/JS without sending CSRF token in `X-CSRFToken` header.
- Outdated token (e.g., navigating back after login).
- Incomplete CSRF configuration: domain/host not included in `CSRF_TRUSTED_ORIGINS`.

**Severity / Priority / Status:**
- Severity: High (blocks login)
- Priority: High
- Status: Fixed

<img width="979" height="508" alt="image" src="https://github.com/user-attachments/assets/8cc79609-b5f8-41c1-9ed3-c39c4044782f" />

### BUG-002 — OperationalError: no such table … on `/upload/`

- **Area:** File Upload / Data Preview (FR6/FR8)  
- **Environment:** Dev — Django 5.2.5, Python 3.13, SQLite, DEBUG=True  
- **Evidence:** trace showing `OperationalError: no such table: <app>_<model>`

**Steps to Reproduce:**
1. Open `/upload/`.
2. Select a `.csv` or `.xlsx` file.
3. Submit the form.

**Expected Result:**
- The file is processed and a data preview (first rows) and basic metrics are displayed.

**Actual Result:**
- 500 Error with `OperationalError: no such table: <app>_<model>`.

**Probable Causes:**
- A model was added/used (e.g., in a `ModelForm`, signal, or view) but migrations were not applied.
- The app was not listed in `INSTALLED_APPS` during migration.
- The `db.sqlite3` database was regenerated/cleaned and lacks required tables.

**Severity / Priority / Status:**
- Severity: High (blocks upload flow)
- Priority: High
- Status: Fixed

**Closure Criteria (Re-test):**
- Upload valid `.csv`/`.xlsx` files and confirm data preview is shown without 500 errors; flow should continue to basic metrics.


## 3. Connection HU-CPErrors

There is a logical and documented connection between requirements, tests, and errors. This guarantees end-to-end traceability and prevents the execution of out-of-scope tests. We maintain full traceability from User Story/Feature Request (US/FR) → Acceptance Criteria (AC) → Test Case (TC) → Evidence → Error (Issue/BUG).

###  Traceability

- Each TC explicitly references its corresponding US/FR and the AC it validates (using the Given/When/Then format).
- If a TC fails, it is reported in the bug section.
- Each Issue references the affected TC and US/FR, and includes supporting evidence.
- Cycle closure follows this flow:  
  `US → AC → TC → Evidence → Bug (optional) → Fix → Re-test → Closure`

### Control

Test cases are derived directly from the acceptance criteria of each US/FR and only cover the defined scope. No tests are executed unless they are mapped to a requirement. To ensure this:

- Each AC has at least one associated TC.
- Issues include the affected US/FR and TC in their title or tags (e.g., `area:auth`, `area:upload`, etc.).

---

## 8. Software Quality and Extras

### 1. Naming Standards

**Adherence to Python and Django Community Standards**

The project follows the **PEP 8 style guide**, which is the official Python Enhancement Proposal defining naming and formatting standards for Python code. Adhering to PEP 8 ensures that code is:

- **Readable**: Developers across teams can quickly understand variable names, functions, and class responsibilities without ambiguity.  
- **Consistent**: Codebases that follow PEP 8 look uniform, which lowers the cognitive load when navigating files or reviewing pull requests.  
- **Maintainable**: Following community standards ensures that new developers (even those unfamiliar with this specific project) can onboard faster.  

Examples of naming conventions observed in the codebase:  
- **Functions and variables** use `snake_case` (e.g., `def get_data():`, `uploaded_file`).  
- **Classes** use `CamelCase` (e.g., `class DataProcessor:`).  
- **Constants** (when used) follow `UPPER_CASE` (e.g., `MAX_UPLOAD_SIZE`).  
- **File and module names** are lowercase with underscores when necessary (e.g., `manage.py`, `urls.py`, `settings.py`).  
- **Django-specific conventions**:
  - Models are singular and use `CamelCase` (e.g., `class Report(models.Model):`).
  - Templates and static files follow descriptive, lowercase file naming (e.g., `dashboard.html`, `main.css`).  

These alignments demonstrate **clear adherence not only to Python PEP 8 but also to Django’s official guidelines**, which build upon PEP 8 to encourage predictable naming for models, apps, and views. This is critical when scaling the project or integrating with third-party Django apps, since the patterns will already match community expectations.


### 2. Static Code Analysis  

To ensure consistency, readability, and security across the codebase, we implemented **three static analysis tools** that follow Python and Django community standards:  

- **flake8** → validates PEP8 compliance, code quality, and naming conventions.  
- **black** → automatic code formatter that enforces style consistency.  
- **bandit** → static analyzer for security vulnerabilities in Python code.  

### Justification  

- **flake8** this allows the team to identify style issues and enforce naming conventions recommended by the Python community, also allows the team to automatically fix the conventions and improve them.  
- **black** removes subjectivity from code formatting, ensuring all developers produce code that looks the same. This saves time in code reviews by eliminating formatting discussions.  
- **bandit** allows to ensure that security checks are part of the development workflow, preventing common Python vulnerabilities (e.g., unsafe use of `eval`, insecure hash functions, hardcoded secrets).  

### Configuration  

We defined the following project-wide rules:  

- **flake8** (`.flake8` file):  
  ```ini
  [flake8]
  max-line-length = 120
  extend-ignore = E203, W503, E266, W501,
  exclude = 
      .git,
      __pycache__,
      venv,
      migrations,
      .venv,
      env,      
  ```

- **black** (`pyproject.toml`):  
  ```toml
  [tool.black]
  line-length = 88
  target-version = ['py311']
  ```

- **bandit** runs recursively on all Python files:  
  ```bash
  bandit -r .
  ```


### 3. Continuous Integration Pipeline   
We configured a **CI pipeline with GitHub Actions** to automate code quality checks.  

### Workflow File (`.github/workflows/ci.yml`)  

```yaml
name: CI Pipeline

on:
  push:
    branches:
      - master
  pull_request:
    branches:
      - master

jobs:
  lint-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'  # Or 3.12 depending on your project

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run flake8 (Linting)
        run: flake8 .

      - name: Run bandit (Security check)
        run: bandit -r .

      - name: Run tests
        run: pytest

```

### Enforcement  

- All push and pull Requests must pass **flake8**, **black**, and **bandit** checks.  
- A **branch protection rule** on `main` blocks merging unless:  
  - The pipeline is green.  
  - At least one peer review approves the PR.  

### 4. Security Analysis  

The project integrates **bandit** into the CI workflow. This ensures that every PR is scanned for vulnerabilities automatically.  

### Example of Security Issues Bandit Detects  

- Use of unsafe functions (`eval`, `exec`).  
- Insecure use of temporary files.  
- Hardcoded passwords or secrets.  
- Weak cryptographic functions.  

By embedding **bandit** directly into the pipeline, the project ensures that code with potential vulnerabilities is detected **before merging to main**.  
 

## 9. Meetings Evidence

### Weeklie: 12/8/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/6eeefbde-bbb8-4aae-86b0-ac727a3fe2b4" />
---

### Weeklie: 19/8/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/dfc3091c-b599-4e56-985b-6e9ae40f2c52" />
---

### Weeklie: 26/8/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/cad58547-f382-4bd7-89e1-06c9e67b705b" />
---

### Weeklie: 2/9/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/a5b92cea-2cbc-4801-b6ba-bc755652afdc" />
---

### Weeklie: 9/9/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/7833ad97-53ef-4076-bbeb-80fc202a3b15" />


### Agreements Update:
- Weeklies Frequency: Once a week.
- Weeklies Schedule: Tuesday - 5:00PM.
- Meetings and Communication: Teams, Outlook and WhatsApp Group.
- Techonolgies: Defined on First and Second Meeting (Previously mentioned).

## 10. Sources and References
* https://www.gartner.com/en/information-technology/glossary/dark-data
* https://www.founderjar.com/big-data-statistics/
* https://dataladder.com/es/el-impacto-de-la-mala-calidad-de-los-datos-riesgos-retos-y-soluciones/
* https://chat.openai.com/
* https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/
* https://black.readthedocs.io/en/stable/
* https://flake8.pycqa.org/en/latest/
* https://bandit.readthedocs.io/en/latest/