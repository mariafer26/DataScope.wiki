#  DataScope Project Wiki

##  Table of Contents

1. [Project Overview](#1-project-overview)  
   1.1 [Problem Description and Solution](#11-problem-description-and-solution)  
   1.2 [Members and Team Roles](#12-members-and-team-roles)  
   1.3 [Target Audience and Context](#13-Target-Audience-and-Context)  
   1.4 [Description of the Interaction Process](#14-Description-of-the-Interaction-Process)  
   1.5 [Glossary of Terms](#15-glossary-of-terms)
2. [Needs Assessment](#2-needs-assessment)  
   2.1 [Functional Requirements](#21-functional-requirements)  
   2.2 [Background Exploration](#22-background-exploration)
3. [User Story Mapping y Backlog del Producto](#3-User-Story-Mapping-y-Backlog-del-Producto)  
   3.1 [Story Mapping](#31-story-mapping)  
   3.2 [Backlog](#32-backlog)   
   3.3 [Sprint 1 Planning](#33-Sprint-1-Planning)  
4. [Architecture Desing](#4-architecture-design)  
   4.1 [Scope](#41-scope)  
   4.2 [System Dimensions and Non-Functional Requirements](#42-System-Dimensions-and-Non-Functional-Requirements)  
   4.3 [Domain Model](#43-Domain-Model)   
   4.4 [System Components Description](#44-System-Components-Description)  
   4.5 [System Component Diagram](#45-System-Component-Diagram) 
5. [Interface Design](#5-interface-design)  
   5.1 [Prototype](#51-prototype)  
   5.2 [Prototype testing](#52-prototype-testing)
6. [Client Agreements and Weeklies](#6-client-agreements-and-weeklies)  
   6.1 [Client Agreements](#61-client-agreements)  
   6.2 [Weeklies](#62-weeklies)  
7. [Sources and References](#7-Sources-and-References)
---

## 1. Project Overview

### 1.1 Problem Description and Solution
Organizations such as SMEs, foundations, and educational institutions often manage large amounts of structured data (relational databases, spreadsheets). However, they typically lack the technical knowledge or specialized personnel to analyze this data, and they don’t have tools that can translate complex data into clear and actionable insights. As a result, valuable information that could improve their decisions and operations is often wasted. In fact, according to Data Ladder, 45% of potential customers are filtered as bad leads, resulting in lost opportunities and decreased operational and productive efficiency.

Our solution is a web application developed with Django and Bootstrap that allows users to connect to relational databases or upload spreadsheets. Based on this data, users can ask questions in natural language (e.g., “Which month had the highest sales?”). A large language model (LLM) then translates these questions into SQL queries, executes them, and displays: result tables, automatic statistics, and intuitive visual graphs.

This solution enables users to “talk to the data” and “act on it” without needing to be experts in SQL queries, advanced Excel, or hiring a data analyst.



### 1.2 Members and Team Roles
| Full Name              | Institutional Email          | Role                   |
|------------------------|------------------------------|------------------------|
| Felipe Castro Jaimes   | fcastroj@eafit.edu.co        | Project Manager       |
| Maria Fernanda Álvarez | mfalvarezm@eafit.edu.co      | Developer             |
| Alberto Daniel Cervantes Forero| adcervantf@eafit.edu.co | Software Architect |
| Santiago Vélez         | svelezb6@eafit.edu.co        | Product Designer      |
| Juan Esteban           | jebarriost@eafit.edu.co      | Developer             |
| Andrés Alarcon         | afalarconr@eafit.edu.co      | Tester                |


---

### 1.3 Target Audience and Context

1. Small business owners: Individuals who own small businesses and need to better understand their data to make strategic decisions, but lack technical experience in data analysis or databases.
2. Foundation directors: Leaders who aim to leverage unstructured data, such as records or documents, to improve their programs and manage resources more effectively, without technical knowledge in data analysis.
3. School administrators: Individuals responsible for managing institutional information who want to extract useful insights from unstructured data (such as emails, reports, records) without needing specialized knowledge in databases.
4. Small entrepreneurs: Entrepreneurs who want to gain value from their unstructured data to better understand their customers or operations but lack technical skills in data analysis or database management.
5. People without technical knowledge in databases or data analytics: Users who want to access and understand important information from unstructured data using simple tools, without needing to learn about databases or advanced analytics.
6. Developers: Students who can collaborate on the backend, but whose goal in this project is to enable end users to extract insights without manually handling complex data.
7. System administrators: Individuals responsible for the technical support of the system, ensuring the platform operates correctly so users can make use of unstructured data without facing technical difficulties.

**Software Interacting with the System**

- MySQL, PostgreSQL, SQL Server
- Microsoft Excel, Google Sheets
- Web Interface (Django)

**Hardware Interacting with the System**

- Laptops and desktop computers
- Backend server
### Diagrama de contexto
<img width="784" height="536" alt="image" src="https://github.com/user-attachments/assets/e1aa883b-fbbd-4677-bf0c-096d98aa2fcb" />


---

### 1.4 Description of the Interaction Process

### **Standard user**
**Objective:** To consult and analyze their own data in a simple manner.


#### **Interaction flow:**
#### 1. Registration or login

* The user accesses the home page.

* They register with their name, email address, and password.

* They then log in with their email address and password.

#### 2. Data upload or connection

The user chooses between:

* Uploading a .csv or .xlsx file.

* Connecting to an external database (PostgreSQL, MySQL, SQLite).

* The system validates the file or the connected database.

* The user selects a table if there are multiple available.

#### 3. Natural language query

* The user types a question such as: “Which month had the highest sales?”

* The system interprets the question.

* An SQL query is generated automatically.

* The query is executed and the result is displayed.

#### 4. Visualization and analysis

* The system suggests a graph if the query allows it.

* The user can change the type of graph.

* Common metrics are displayed: mean, median, maximum, minimum.

#### 5. Additional actions

The user can:

* Export the result to PDF.

* Save the query as a favorite.

* View the history of questions asked.

### **Administrator**
**Objective:** Supervise and manage the system and users.


#### **Interaction flow:**
#### 1. Registration or login

* The user accesses the home page.

* They register with their name, email address, and password.

* Then logs in with their email address and password.

#### 2. User management

* View the list of registered users.

* Create, edit, or delete accounts.

* Assign roles to new users.

#### 3. Data supervision

* Access all databases, files, and queries in the system.

#### 4. Queries and analysis

* You can also use the analysis functionality, just like a standard user.

---

### 1.5 Glossary of Terms

|Term             | Definition                                                               |
|--------------------------|---------------------------------------------------------------------------|
| Relational databases| Organized data structures where information is stored in tables linked by primary and foreign keys. They use SQL (Structured Query Language) for management. |
| Excel / Spreadsheets| Software applications that allow you to organize, analyze, and manipulate data in tabular format, widely used by companies for accounting, logistics, and administrative tasks. |
| Natural language |A form of communication used by humans, such as Spanish or English. In the context of the challenge, it refers to allowing users to ask questions or query data in everyday language.|
| Query data | A request made to a database or file to extract specific information. It can be done using structured language like SQL or through natural language using AI. |
| Data specialists | Professionals with technical knowledge in data analysis, management, and visualization. This includes profiles such as data analysts, data engineers, and data scientists.|
|Artificial Intelligence (AI) |Field of computer science that seeks to develop systems capable of performing tasks that normally require human intelligence, such as interpreting natural language or making inferences. |
| SMEs |Acronym for Small and Medium-Sized Enterprises. These are organizations with a limited number of employees and revenue, and represent a large portion of the productive sector. |
| Non-profit foundations | Organizations whose primary objective is not economic profit, but rather social, environmental, or cultural impact, and which often lack technical resources. |

---

 
## 2. Needs Assessment
### 2.1. Functional Requirements
- Technique used for prioritizing each requirement → 'MoSCoW'
- Participants: All team members, through proposal and validation analysis of each requirement (via WhatsApp).

| Code  | Functional Requirement                        | Priority (MoSCoW)   |
|-------|-----------------------------------------------|---------------------|
| FR1   | User registration                             | Must                |
| FR2   | User login                                    | Must                |
| FR3   | Password recovery                             | Should              |
| FR4   | User role management                          | Could               |
| FR5   | Persistent session                            | Could               |
| FR6   | Upload of .csv or .xlsx files                 | Must                |
| FR7   | Connection to relational database             | Should              |
| FR8   | Validation of tabular structure               | Must                |
| FR9   | Selection of specific tables                  | Could               |
| FR10  | Natural language questions                    | Must                |
| FR11  | SQL conversion                                | Must                |
| FR12  | Display response to user                      | Must                |
| FR13  | NLP error handling                            | Should              |
| FR14  | Question and answer history                   | Should              |
| FR15  | Automatic chart generation                    | Should              |
| FR16  | Chart type selection                          | Should              |
| FR17  | Automatic basic metrics                       | Must                |
| FR18  | Export to PDF                                 | Could               |
| FR19  | Save favorite analyses                        | Should              |
| FR20  | User data security                            | Must                |
| FR21  | Activity log recording                        | Could               |
| FR22  | Responsive interface                          | Could               |
| FR23  | Switch active data source                     | Should              |

---
### 2.2 Background Exploration
#### 1. ChatGPT + Code Interpreter (Advanced Data Analysis)
- **URL:** [https://chat.openai.com/](https://chat.openai.com/)
- **Application screen:**
  ![ChatGPT Code Interpreter](https://github.com/user-attachments/assets/8742af35-1ec6-489e-98be-8ea204583511)
- **Description:**  
  This ChatGPT feature allows users to upload .csv or .xlsx files and ask questions in natural language to obtain automated analysis, graphs, or complex calculations. It uses advanced language models to interpret user intent and generate useful responses based on the uploaded data.

- **Main difference with the project to be developed:**  
 It requires a paid account (ChatGPT Plus) and does not allow direct connection to relational databases. In contrast, the proposed project focuses on democratizing free access to these features, especially for SME and foundation users, with direct connection to their own data sources.

#### 2. Wiz.AI – Chat with your data
- **URL:** [https://www.wiz.ai](https://www.wiz.ai)
- **Application screens:**
  
<img width="1435" height="698" alt="image" src="https://github.com/user-attachments/assets/e675235e-1a0f-48d3-b206-206b7462760e" />
<img width="1435" height="588" alt="image" src="https://github.com/user-attachments/assets/422edc60-6489-40d5-9b52-b6ddb1665651" />
<img width="1427" height="611" alt="image" src="https://github.com/user-attachments/assets/35e25101-0774-40cd-bccd-22e4de1acfe3" />
<img width="1414" height="723" alt="image" src="https://github.com/user-attachments/assets/20fd116c-b5e4-4da1-a522-b8d036aba8da" />

- **Description:**  
  Platform that allows you to ask questions in natural language about your own files or databases, with response visualization and export.

- **Main difference with the project to be developed:**  
  Focused on corporate clients with high prices. Our solution is designed for foundations and SMEs with fewer resources.

#### 3. YDataAI (Data Chatbot)
- **URL:** [https://ydata.ai](https://ydata.ai)
- **Application screens:**
<img width="1529" height="546" alt="image" src="https://github.com/user-attachments/assets/afe834ac-ad01-46bd-bd97-276ab24f0e11" />
<img width="1220" height="746" alt="image" src="https://github.com/user-attachments/assets/b6dc689a-9c8d-4ba4-a14b-4e6dcf57b20b" />
<img width="1261" height="754" alt="image" src="https://github.com/user-attachments/assets/e1ebf2de-6113-45c8-a6d4-08108328c69f" />
<img width="1564" height="561" alt="image" src="https://github.com/user-attachments/assets/82763365-0236-4a8a-8d89-389e0e52a8bc" />
<img width="1278" height="758" alt="image" src="https://github.com/user-attachments/assets/792eb54b-5435-4d97-9457-c70762c69a55" />

- **Description:**  
Platform that offers AI-powered data assistants to explore data sets, build pipelines, and perform exploratory analysis.

- **Main difference with the project to be developed:**  
  More geared toward technical profiles and data scientists. The proposed solution is simpler and geared toward non-technical users.

---

## 3. User Story Mapping y Backlog del Producto
### 3.1. Story Mapping
<img width="1718" height="700" alt="image" src="https://github.com/user-attachments/assets/3695a29f-64cf-4ac4-a30d-1edffbf37b7a" />


### 3.2. Backlog
[Github Projects Backlog - DataScope](https://github.com/users/mariafer26/projects/4)

### 3.3. Sprint 1 Planning
Check each functional requirement description to see its valuable and needed items.

[Github Projects Backlog View List - DataScope](https://github.com/mariafer26/DataScope/issues)

---
## 4. Architecture Design

### 4.1 Scope
The MVP will focus on implementing the solution's core functionality: allowing users to upload their data (.csv files or relational databases) and run natural language queries to obtain automated responses in tabular or graphical format.
The scope of the MVP includes the following functionalities:
- Registration, login, and basic role management.
- Uploading .csv or .xlsx files and connecting to external databases (PostgreSQL, MySQL, SQLite).
- Validation of tabular structures to ensure data readability.
- Selection of specific tables within multi-table databases.
- Processing of questions written in natural language.
- Automatic conversion of natural language questions to SQL queries.
- Display of results in text, tables, or basic graphs (such as bars, lines, or pie charts).
- History of questions asked and results obtained by user.
- Security to guarantee exclusive access to each user's personal data.
- Intuitive and responsive web interface, accessible from mobile and desktop devices.

This scope represents the minimum viable base of the complete solution, allowing us to validate its usefulness and functionality before including additional features in future versions.


### 4.2 System Dimensions and Non-Functional Requirements
<p>Expected System Times:</p>
<ul>
<li>Expected users per month: 50 – 100 users</li>
<li>Average concurrent users: 2 – 4 simultaneous users</li>
<li>Projected growth: 10–15% monthly during the first year</li>
</ul>
<p><strong>Load and Expected Performance</strong></p>

Metric | Estimated Value
-- | --
Queries per user | 5 to 20 per session
Backend requests per second | Estimated peak: 10–30 RPS (requests/sec)
Average size of uploaded databases | 2MB – 50MB
Ideal response time | ≤ 2 seconds for simple queries
Maximum response time | ≤ 5 seconds for complex queriess
Initial scalability support | Horizontal with containers (Docker)


<p><strong>Non-Functional Requirements</strong></p>
<p><strong>1. Security</strong></p>
<ul>
<li>Role-based access confirmation</li>
<li>Protection against SQL injections</li>
<li>Authentication via OAuth 2.0 (Google, GitHub, institutional email)</li>
</ul>
<p><strong>2. Usability</strong></p>
<ul>
<li>Clear visualizations (charts, tables, alerts)</li>
<li>Minimalist interface, aimed at non-technical users</li>
</ul>
<p><strong>3. Maintainability</strong></p>
<ul>
<li>Modular and well-documented code</li>
</ul>
<!-- notionvc: 65bf63f6-c27a-4c96-acab-7d261b0c9b4c -->


### 4.3 Domain Model
The diagram below represents the core entities and relationships within the DataScope system:

<img width="921" height="719" alt="image" src="https://github.com/user-attachments/assets/18a152b3-16b4-4598-bd1e-3ffe8928bca6" />

* Users can upload structured data through files (CSV, XLSX) or connect to relational databases, which are represented as data sources containing tables and columns
* They can then submit questions in natural language, which are automatically converted into SQL queries. These queries generate structured results and visual charts to enhance understanding
* Each query is stored in a user’s history and can be bookmarked as a favorite
* Users are assigned roles that define their permissions within the platform
* All key interactions, including logins, data uploads, and queries, are tracked via activity logs to ensure full traceability

### 4.4 System Components Description
This section outlines the core components of the DataScope system architecture. Each component fulfills a specific function, is modular, and communicates with others through well-defined interfaces. These components together enable users (especially non-technical profiles) to load, explore, query, and visualize their data with ease

| **Component**                 | **Description**                                                                                          | **Technologies**                                      |
|------------------------------|----------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| Frontend Web Interface       | Responsive interface where users can register, log in, upload data, submit queries in natural language, and view results through tables and charts | React.js or Vue.js, Tailwind CSS or Bootstrap         |
| Authentication & Role Management | Manages user registration, login, password recovery, persistent sessions, and role-based permissions      | Django Auth, JWT, Firebase Auth                        |
| API Backend                  | Handles client requests, manages NLP pipeline, executes SQL queries, and returns structured responses     | Django REST Framework, FastAPI                         |
| NLP Processor                | Translates natural language questions into SQL queries, and provides interpretation error handling and suggestions | OpenAI API (GPT-4), LangChain, spaCy                  |
| SQL Query Engine             | Executes generated SQL queries over connected data sources and returns raw results                        | SQLAlchemy, psycopg2, pandas                           |
| File Connector               | Handles .csv and .xlsx uploads, performs structural validation, and parses into tabular data              | pandas, openpyxl, xlrd                                 |
| Database Connector           | Allows users to connect external relational databases using their credentials                             | SQLAlchemy, psycopg2, MySQLClient                      |
| Chart Generator              | Automatically generates visualizations (bar, line, pie) based on query outputs                            | Plotly, Chart.js, Matplotlib                           |
| Export Module                | Allows users to export analysis results and charts as PDF files                                           | WeasyPrint, ReportLab                                  |
| Query History                | Stores a log of executed queries and their results for later access                                      | PostgreSQL, Django ORM                                 |
| Saved Analyses               | Enables bookmarking of important or repeated queries for future reuse                                     | Custom Django Model                                    |
| Activity Logger              | Records key system events and user actions for auditing and traceability                                 | Python logging, custom middleware                      |

Summary
DataScope is architected as a modular and scalable platform, where each component has a distinct responsibility and can evolve independently. This separation of concerns ensures maintainability, scalability, and long-term adaptability. From natural language processing to SQL execution and data visualization, the entire system is designed to empower users (particularly those without technical expertise) to interact with their data securely, intuitively, and effectively


### 4.5 System Component Diagram
The diagram illustrates the core components of the DataScope architecture and their interactions across the client, backend, external services, and database layers. The design is modular, layered, and focused on enabling non-technical users to explore structured data using natural language

<img width="954" height="294" alt="image" src="https://github.com/user-attachments/assets/f39052c2-fd84-45f6-babd-18b0ef14ad17" />

URL: https://ibb.co/z98FcmD


#### **Client Side**
Users interact through a responsive Single Page Application (SPA) developed with **React** or **Vue**, styled using **Tailwind CSS** or **Bootstrap**.  
The frontend handles:
- User input  
- File uploads  
- Displaying results (tables and charts)  

It communicates with the backend via **HTTP requests**.


#### **Backend – Web Application**
The core logic resides in the **API Backend**, built using **Django REST Framework** or **FastAPI**. Its responsibilities include:

- **User Authentication**  
  Manages login, registration, sessions, and role validation via **Django Auth** and **JWT**

- **File Uploads**  
  Allows uploading and validating `.csv` or `.xlsx` files through the **File Connector**

- **Database Connections**  
  Enables connecting to external relational databases (PostgreSQL, MySQL, SQL Server, etc.)

- **Natural Language Processing**  
  Converts user questions into SQL queries using the **NLP Processor**

- **Query Execution**  
  Executes SQL instructions using the **SQL Query Engine**

- **Data Visualization**  
  Generates charts automatically with **Plotly** or **Chart.js**

- **Exporting**  
  Allows exporting results and visualizations to PDF using **WeasyPrint** or **ReportLab**

- **Query Management**  
  Saves query history and bookmarks through **Django ORM** models

- **Activity Logging**  
  Tracks user actions and system events with a logging mechanism for traceability


#### **External System**
The **NLP Processor** communicates with the **OpenAI API** (e.g., GPT-4) to translate natural language questions into valid SQL queries.


#### **Database Layer**
All application data is stored in a **relational database system** such as **PostgreSQL** or **MySQL**. This includes:
- User accounts and roles  
- Uploaded data sources and metadata  
- SQL queries and results  
- Logs, saved queries, and activity history

## 5. Interface Design
### 5.1 Prototype
<img width="1405" height="735" alt="image" src="https://github.com/user-attachments/assets/564112b9-740c-4173-9877-74a1a73c9fce" />
<img width="873" height="721" alt="image" src="https://github.com/user-attachments/assets/22e04788-57b2-4c11-acf4-b78303fd3fd2" />
<img width="1327" height="714" alt="image" src="https://github.com/user-attachments/assets/569e63a6-8381-4f84-965f-e8c9fe639986" />



### 5.2 Prototype Testing (Test Cases)

### Initial Test Cases

| Test Case | Objective                                              | Input                                | Expected Result                                     | Actual Result       | Status        |
|-----------|--------------------------------------------------------|--------------------------------------|-----------------------------------------------------|---------------------|---------------|
| TC-01     | Register a new user                                    | Valid name, email, and password      | User successfully registered                         | In development       | Success/Fail   |
| TC-02     | Log in with valid credentials                          | Correct email and password           | Access to the user dashboard                         | In development       | Success/Fail   |
| TC-03     | Upload a valid .csv file                               | File with columns and rows           | File successfully uploaded and processed             | In development       | Success/Fail   |
| TC-04     | Ask a question like "What was the month with most sales?" | Natural language question            | Question processed and result displayed              | In development       | Success/Fail   |
| TC-05     | Generate a bar chart for sales by category             | Properly formatted tabular data      | Chart generated correctly                            | In development       | Success/Fail   |

### User Validation

**User evaluator:** Enrique  
**Test date:** 08/02/2025  
**Method:** In-person / remote demonstration

#### User Feedback:
- The design is intuitive and easy to use.
- The upload button should be more visible.
- The answers to the questions are easy to understand.

#### Prototype Acceptance:

✅ **Yes** – The user approves the initial design and development.  
⬜ **No** – The user requested changes.

## 6. Client Agreements and Weeklies
### 6.1 Client Agreements
- Weeklies Frequency: Once a week.
- Weeklies Schedule: Tuesday - 3:00PM.
- Meetings and Communication: Teams, Outlook and WhatsApp Group.
- Techonolgies: Defined on First and Second Meeting (Previously mentioned).


### 6.2 Weeklies
- Recording First Meeting (29/07/2025): [Sharepoint Weeklie #1](https://eafit.sharepoint.com/sites/p2grupo/Documentos%20compartidos/General/Recordings/Reuni%C3%B3n%20en%20General-20250729_160905-Grabaci%C3%B3n%20de%20la%20reuni%C3%B3n.mp4?web=1&referrer=Teams.TEAMS-WEB&referrerScenario=MeetingChicletGetLink.view)
- Image Evidence Meeting (29/07/2025): 
<img width="957" height="398" alt="image" src="https://github.com/user-attachments/assets/9649364d-f030-4bf1-af7b-c29bc33597d3" />

- Meeting on August 5th (But both parts forgot take evidence)
- Image Evidence Meeting (5/08/2025):
<img width="957" height="398" alt="image" src="https://github.com/user-attachments/assets/1bb5e2ad-050e-4c29-b62e-c66533310c3e" />

***
## 7. Sources and References
* https://www.gartner.com/en/information-technology/glossary/dark-data
* https://www.founderjar.com/big-data-statistics/
* https://dataladder.com/es/el-impacto-de-la-mala-calidad-de-los-datos-riesgos-retos-y-soluciones/
* https://chat.openai.com/