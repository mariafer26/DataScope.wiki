#  Wiki del Proyecto

##  Tabla de Contenidos

1. [Generalidades del proyecto](#1-generalidades-del-proyecto)  
   1.1 [Descripción del Problema](#11-descripción-del-problema)  
   1.2 [Personas y Roles](#12-personas-y-roles)  
   1.3 [Público Objetivo y Contexto](#13-público-objetivo-y-contexto)  
   1.4 [Descripción del Proceso de Interacción](#14-descripción-del-proceso-de-interacción)  
   1.5 [Glosario de Términos](#15-glosario-de-términos)
2. [Determinación de necesidades](#2-determinación-de-necesidades)  
   2.1 [Requisitos Funcionales](#21-requisitos-funcionales)  
   2.2 [Exploración de antecedentes](#22-exploración-de-antecedentes)
3. [User Story Mapping y Backlog del Producto](#3-User-Story-Mapping-y-Backlog-del-Producto)  
   3.1 [Story Mapping](#31-story-mapping)  
   3.2 [Backlog](#32-backlog)   
   3.3 [Story Mapping](#31-story-mapping)  
   3.2 [Sprint 1 Planning](#33-Sprint-1-Planning)  
4. [Diseño de la arquitectura](#4-diseño-de-la-arquitectura)  
   4.1 [Alcance](#41-alcance)  
   4.2 [Dimensiones del sistema y requisitos no funcionales](#42-Dimensiones-del-sistema-y-requisitos-no-funcionales)  
   4.3 [Modelado del dominio](#43-modelado-del-dominio)   
   4.4 [Descripción de los componentes](#44-descripción-de-los-componentes)  
   4.5 [Diagrama de componentes del sistema](#45-diagrama-de-componentes-del-sistema) 
5. [Diseño de Interfaces](#5-diseño-de-interfaces)  
   5.1 [Prototipo](#51-prototipo)  
   5.2 [Prueba de prototipo](#52-prueba-de-prototipo)
---

## 1. Generalidades del proyecto

### 1.1 Descripción del Problema
Organizaciones como PYMEs, fundaciones e instituciones educativas suelen manejar grandes cantidades de datos estructurados (bases de datos relacionales, hojas de cálculo). Sin embargo, no cuentan con conocimientos técnicos o personal especializado para analizarlos ni tienen herramientas que traduzcan datos complejos en insights claros y útiles. Debido a esto se desaprovecha información valiosa que podría mejorar sus decisiones y operaciones. Inclusive, según 'Datta Ladder' el 45% de los clientes potenciales se filtran como clientes malos ocasionando así, pérdida de oportunidades y reducción de la eficiencia operativa y productiva.

Nuestra solución es una aplicación web desarrollada con Django y Bootstrap, que permita conectarse a bases de datos relacionales o cargar hojas de cálculo, en base a esta plantear preguntas en lenguaje natural (ej. “¿Cuál fue el mes con más ventas?”). Luego usar un modelo de lenguaje natural (LLM) que traduzca esas preguntas a SQL, para finalmente ejecutar la consulta y mostrar: Tablas de resultados, estadísticas automáticas y Gráficos visuales e intuitivos.
Esta solución nos permite “hablar con los datos” y “hacer algo con ellos” sin necesidad de ser experto en consultas SQL, Excel avanzado o contratar un analista.



### 1.2 Personas y Roles
| Nombre Completo        | Correo Institucional         | Rol                   |
|------------------------|------------------------------|------------------------|
| Felipe Castro Jaimes   | fcastroj@eafit.edu.co        | Project ManagerOwne   |
| Maria Fernanda Álvarez |                              | Desarrollador         |
| Alberto Daniel Cervantes Forero| adcervantf@eafit.edu.co | Arquitecto de Software|
| Santiago               |                              | Diseñador de Producto |
| Juan Esteban           | jebarriost@eafit.edu.co                             | Desarrollador         |
| Andrés Alarcon         | afalarconr@eafit.edu.co      | Tester                |


---

### 1.3 Público Objetivo y Contexto
1. **Dueños de pymes:** Personas que poseen pequeños negocios y necesitan entender mejor sus datos para tomar decisiones estratégicas, pero sin experiencia técnica en análisis de información ni bases de datos.
2. **Directores de fundaciones:** Líderes que buscan aprovechar datos no estructurados, como registros o documentos, para mejorar sus programas y gestionar mejor sus recursos, sin conocimientos técnicos en análisis de datos.
3. **Administradores escolares:** Encargados de gestionar información institucional, que desean extraer insights útiles de datos no estructurados (como correos, informes, registros), sin necesidad de conocimientos especializados en bases de datos.
4. **Pequeños empresarios:** Emprendedores que quieren sacar valor de sus datos no estructurados para entender mejor a sus clientes o operaciones, pero sin habilidades técnicas en análisis de datos o bases.
5. **Personas sin conocimientos técnicos en bases de datos ni en analítica de datos:** Usuarios que desean acceder y entender información importante en datos no estructurados mediante herramientas sencillas, sin tener que aprender sobre bases de datos o análisis avanzado.
6. **Desarrolladores :** estudiantes que pueden colaborar en el backend, pero cuyo objetivo en este proyecto es facilitar a los usuarios finales la extracción de insights, sin que tengan que manejar datos complejos manualmente.
7. **Administradores del sistema :** Encargados del soporte técnico del sistema, que aseguran que la plataforma funcione correctamente para que los usuarios puedan aprovechar sus datos no estructurados sin complicaciones técnicas
### **Software que Interactuarán con el Sistema**
* MySQL, PostgreSQL, SQL Server.
* Microsoft Excel, Google Sheets.
* Interfaz Web (Django)
### **Hardware que Interactuarán con el Sistema**
* Computadoras portátiles y de escritorio.
* Servidor Backend
### Diagrama de contexto
<img width="784" height="536" alt="image" src="https://github.com/user-attachments/assets/e1aa883b-fbbd-4677-bf0c-096d98aa2fcb" />


---

### 1.4 Descripción del Proceso de Interacción

### **Usuario estándar**
**Objetivo:** Consultar y analizar sus propios datos de manera sencilla.


#### **Flujo de interacción:**
#### 1. Registro o inicio de sesión

* El usuario accede a la pagina principal.

* Se registra con nombre, correo y contraseña.

* Luego inicia sesión con su correo y contraseña.

#### 2. Carga o conexión de datos

El usuario elige entre:

* Subir un archivo .csv o .xlsx.

* Conectar a una base de datos externa (PostgreSQL, MySQL, SQLite).

* El sistema valida el archivo o la base conectada.

* El usuario selecciona una tabla si hay múltiples disponibles.

#### 3. Consulta en lenguaje natural

* El usuario escribe una pregunta como: “¿Cuál fue el mes con más ventas?”.

* El sistema interpreta la pregunta.

* Se genera una consulta SQL automáticamente.

* Se ejecuta la consulta y se muestra el resultado.

#### 4. Visualización y análisis

* El sistema sugiere un gráfico si la consulta lo permite.

* El usuario puede cambiar el tipo de gráfico.

* Se muestran métricas comunes: media, mediana, máximo, mínimo.

#### 5. Acciones adicionales

El usuario puede:

* Exportar el resultado en PDF.

* Guardar la consulta como favorita.

* Consultar el historial de preguntas realizadas.

### **Administrador**
**Objetivo:** Supervisar y administrar el sistema y a los usuarios.


#### **Flujo de interacción:**
#### 1. Registro o inicio de sesión

* El usuario accede a la pagina principal.

* Se registra con nombre, correo y contraseña.

* Luego inicia sesión con su correo y contraseña.

#### 2. Gestión de usuarios

* Visualiza la lista de usuarios registrados.

* Crea, edita o elimina cuentas.

* Asigna roles a los nuevos usuarios.

#### 3. Supervisión de datos

* Accede a todas las bases de datos, archivos y consultas del sistema.

#### 4. Consultas y análisis

* Puede usar también la funcionalidad de análisis, igual que el usuario estándar.

---

### 1.5 Glosario de Términos

| Término                  | Definición                                                                 |
|--------------------------|---------------------------------------------------------------------------|
| Bases de datos relacionales| Estructuras organizadas de datos donde la información se almacena en tablas relacionadas entre sí mediante claves primarias y foráneas. Utilizan SQL (Structured Query Language) para su gestión. |
| Excel / Hojas de cálculo | Aplicaciones de software que permiten organizar, analizar y manipular datos en formato tabular, muy usadas por empresas para tareas contables, logísticas o administrativas. |
| Lenguaje natural | Forma de comunicación que usan los seres humanos, como el español o el inglés. En el contexto del reto, se refiere a permitir que los usuarios formulen preguntas o consultas a los datos en un lenguaje cotidiano. |
| Consulta a datos | Petición que se realiza a una base de datos o archivo para extraer información específica. Puede hacerse mediante lenguaje estructurado como SQL o a través de lenguaje natural con IA. |
| Especialistas de datos | Profesionales con conocimientos técnicos en análisis, gestión y visualización de datos. Incluye perfiles como analistas de datos, ingenieros de datos o científicos de datos. |
| Inteligencia Artificial (IA) | Campo de la informática que busca desarrollar sistemas capaces de realizar tareas que normalmente requieren inteligencia humana, como interpretar lenguaje natural o hacer inferencias. |
| PYMES | Sigla de Pequeñas y Medianas Empresas. Son organizaciones con un número limitado de empleados y facturación, y representan una gran parte del sector productivo. |
| Fundaciones sin ánimo de lucro | Organizaciones cuyo objetivo principal no es obtener ganancias económicas, sino generar impacto social, ambiental o cultural, y que muchas veces carecen de recursos técnicos. |

---

 
## 2. Determinación de necesidades
### 2.1. Requisitos Funcionales
- Técnica usada para la construcción de la prioridad de cada requisito -> 'MoSCoW'
- Participa: Todos los integrades mediante proposición y análisis de validéz de cada requisito (Vía WhatsApp).

| Código | Requisito Funcional                         | Prioridad (MoSCoW) |
|--------|---------------------------------------------|---------------------|
| FR1    | Registro de usuarios                        | Must                |
| FR2    | Inicio de sesión de usuario                 | Must                |
| FR3    | Recuperación de contraseña                  | Should              |
| FR4    | Gestión de roles de usuario                 | Could               |
| FR5    | Sesión persistente                          | Could               |
| FR6    | Subida de archivos .csv o .xlsx             | Must                |
| FR7    | Conexión a base de datos relacional         | Should              |
| FR8    | Validación de estructura tabular            | Must                |
| FR9    | Selección de tablas específicas             | Could               |
| FR10   | Preguntas en lenguaje natural               | Must                |
| FR11   | Conversión a SQL                            | Must                |
| FR12   | Mostrar respuesta al usuario                | Must                |
| FR13   | Manejo de errores NLP                       | Should              |
| FR14   | Historial de preguntas y respuestas         | Should              |
| FR15   | Generación automática de gráficos           | Should              |
| FR16   | Selección del tipo de gráfico               | Should              |
| FR17   | Métricas básicas automáticas                | Must                |
| FR18   | Exportación a PDF                           | Could               |
| FR19   | Guardar análisis favoritos                  | Should              |
| FR20   | Seguridad de datos de usuario               | Must                |
| FR21   | Registro de logs de actividad               | Could               |
| FR22   | Interfaz responsiva                         | Could               |
| FR23   | Cambiar fuente de datos activa              | Should              |

---
### 2.2 Exploración de antecedentes
#### 1. ChatGPT + Code Interpreter (Advanced Data Analysis)
- **URL:** [https://chat.openai.com/](https://chat.openai.com/)
- **Pantalla de la aplicación:**
  ![ChatGPT Code Interpreter](https://github.com/user-attachments/assets/8742af35-1ec6-489e-98be-8ea204583511)
- **Descripción:**  
  Esta función de ChatGPT permite a los usuarios cargar archivos .csv o .xlsx y realizar preguntas en lenguaje natural para obtener análisis automáticos, gráficos o cálculos complejos. Utiliza modelos avanzados de lenguaje para interpretar la intención del usuario y generar respuestas útiles basadas en los datos cargados.
- **Diferencia principal con el proyecto a desarrollar:**  
  Requiere una cuenta paga (ChatGPT Plus) y no permite la conexión directa a bases de datos relacionales. En contraste, el proyecto propuesto está enfocado en democratizar el acceso gratuito a estas funcionalidades, especialmente para usuarios de pymes y fundaciones, con conexión directa a sus fuentes de datos propias.

#### 2. Wiz.AI – Chat with your data
- **URL:** [https://www.wiz.ai](https://www.wiz.ai)
- **Pantallas de la aplicación:**
  
<img width="1435" height="698" alt="image" src="https://github.com/user-attachments/assets/e675235e-1a0f-48d3-b206-206b7462760e" />
<img width="1435" height="588" alt="image" src="https://github.com/user-attachments/assets/422edc60-6489-40d5-9b52-b6ddb1665651" />
<img width="1427" height="611" alt="image" src="https://github.com/user-attachments/assets/35e25101-0774-40cd-bccd-22e4de1acfe3" />
<img width="1414" height="723" alt="image" src="https://github.com/user-attachments/assets/20fd116c-b5e4-4da1-a522-b8d036aba8da" />

- **Descripción:**  
  Plataforma que permite hacer preguntas en lenguaje natural sobre propios archivos o bases de datos, con visualización de respuestas y exportación.

- **Diferencia principal con el proyecto a desarrollar:**  
  Enfocada en clientes corporativos, con precios elevados. Nuestra solución está pensada para fundaciones y pymes con menos recursos.


#### 3. YDataAI (Data Chatbot)
- **URL:** [https://ydata.ai](https://ydata.ai)
- **Pantallas de la aplicación:**
<img width="1529" height="546" alt="image" src="https://github.com/user-attachments/assets/afe834ac-ad01-46bd-bd97-276ab24f0e11" />
<img width="1220" height="746" alt="image" src="https://github.com/user-attachments/assets/b6dc689a-9c8d-4ba4-a14b-4e6dcf57b20b" />
<img width="1261" height="754" alt="image" src="https://github.com/user-attachments/assets/e1ebf2de-6113-45c8-a6d4-08108328c69f" />
<img width="1564" height="561" alt="image" src="https://github.com/user-attachments/assets/82763365-0236-4a8a-8d89-389e0e52a8bc" />
<img width="1278" height="758" alt="image" src="https://github.com/user-attachments/assets/792eb54b-5435-4d97-9457-c70762c69a55" />

- **Descripción:**  
 Plataforma que ofrece asistentes de datos con IA para explorar conjuntos de datos, construir pipelines y realizar análisis exploratorios.

- **Diferencia principal con el proyecto a desarrollar:**  
  Más orientada a perfiles técnicos y científicos de datos. La solución planteada es más simple y orientada a usuarios sin conocimientos técnicos.

---

## 3. User Story Mapping y Backlog del Producto
### 3.1. Story Mapping

### 3.2. Backlog
[Github Projects Backlog - DataScope](https://github.com/users/mariafer26/projects/4)

### 3.3. Sprint 1 Planning
Revisar la descripción de cada requerimiento funcional para así observar sus ítems necesarios.

[Github Projects Backlog View List - DataScope](https://github.com/mariafer26/DataScope/issues)

---
## 4. Diseño de la arquitectura

### 4.1 Alcance
El MVP se enfocará en implementar el núcleo funcional de la solución: permitir que los usuarios carguen sus datos (archivos .csv o bases de datos relacionales) y realicen consultas en lenguaje natural para obtener respuestas automáticas en formato tabular o gráfico.
Dentro del alcance del MVP se incluyen las siguientes funcionalidades:
- Registro, inicio de sesión y gestión básica de roles.
- Carga de archivos .csv o .xlsx y conexión a bases de datos externas (PostgreSQL, MySQL, SQLite).
- Validación de estructuras tabulares para asegurar la legibilidad de los datos.
- Selección de tablas específicas dentro de bases de datos con múltiples tablas.
- Procesamiento de preguntas escritas en lenguaje natural.
- Conversión automática de preguntas en lenguaje natural a consultas SQL.
- Visualización de resultados en texto, tabla o gráficos básicos (como barras, líneas o pastel).
- Historial de preguntas realizadas y resultados obtenidos por usuario.
- Seguridad para garantizar el acceso exclusivo a los datos personales de cada usuario.
- Interfaz web intuitiva y responsiva, accesible desde dispositivos móviles y de escritorio.

Este alcance representa la base mínima viable de la solución completa, permitiendo validar su utilidad y funcionamiento antes de incluir funcionalidades adicionales en versiones futuras.


### 4.2 Dimensiones del sistema y requisitos no funcionales
**Descripción de tiempos esperados en el sistema:**
* cantidad de usuarios esperados por mes: 50 - 100 usuarios
* usuarios concurrentes promedio: 2- 4 usuarios simultáneos
* Crecimiento proyectado: 10–15% mensual durante el primer año

### Cargas y rendimiento esperado

Métrica | Valor estimado
-- | --
Consultas por usuario | 5 a 20 por sesión
Peticiones al backend por segundo | Pico estimado: 10–30 RPS (requests/sec)
Tamaño promedio de BD cargadas | 2MB – 50MB
Tiempo de respuesta ideal | ≤ 2 segundos por consulta simple
Tiempo máximo de respuesta | ≤ 5 segundos para consultas complejas
Soporte inicial de escalabilidad | Horizontal con contenedores (Docker)


### Requisitos no funcionales
**1. Seguridad**
* Validación de acceso por roles.
* Protección contra inyecciones SQL
* Autenticación con OAuth2.0 (Google, GitHub, correo institucional)

**2. Usabilidad**
* Visualizaciones claras (gráficas, tablas, alertas)
* Interfaz minimalista, orientada a usuarios no técnicos.

**3. Mantenibilidad**
* Código modular y documentado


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

## 5. Diseño de Interfaces
### 5.1 Prototipo

### 5.2 Prueba de prototipo (casos prueba)

### Casos de prueba iniciales


| Caso de Prueba | Objetivo                                              | Entrada                             | Resultado Esperado                                | Resultado Obtenido | Estado       |
|----------------|-------------------------------------------------------|-------------------------------------|---------------------------------------------------|---------------------|--------------|
| CP-01          | Registrar un nuevo usuario                            | Nombre, correo, contraseña válidos  | Usuario registrado exitosamente                   | En desarrollo       | Éxito/Fallo  |
| CP-02          | Iniciar sesión con credenciales válidas               | Correo y contraseña correctos       | Acceso al panel de usuario                         | En desarrollo       | Éxito/Fallo  |
| CP-03          | Subir archivo .csv válido                             | Archivo con columnas y filas        | Archivo aceptado y cargado correctamente           | En desarrollo       | Éxito/Fallo  |
| CP-04          | Escribir una pregunta como “¿Cuál fue el mes con más ventas?” | Pregunta en lenguaje natural        | Consulta procesada y resultado visible             | En desarrollo       | Éxito/Fallo  |
| CP-05          | Generar gráfico de barras para ventas por categoría   | Datos tabulares adecuados           | Gráfico generado correctamente                     | En desarrollo       | Éxito/Fallo  |


### Validación con el usuario
Usuario evaluador: Enrique

Fecha de prueba: 02/08/2005

Método: Demostración presencial / remota 

Comentarios del usuario:
- El diseño es intuitivo y fácil de usar
- Sería bueno que el botón de carga esté más visible
- Los resultados de las preguntas se entienden bien.

Aceptación del prototipo:

Sí – El usuario aprueba el diseño y el desarrollo inicial.

No – El usuario solicitó ajustes.































































































































































































































































































































































































































































































































































































































































































































































































































































