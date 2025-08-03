#  Wiki del Proyecto

##  Tabla de Contenidos

1. [Primera Sección](#1-primera-sección)  
   1.1 [Descripción del Problema](#11-descripción-del-problema)  
   1.2 [Personas y Roles](#12-personas-y-roles)  
   1.3 [Público Objetivo y Contexto](#13-público-objetivo-y-contexto)  
   1.4 [Descripción del Proceso de Interacción](#14-descripción-del-proceso-de-interacción)  
   1.5 [Glosario de Términos](#2-glosario-de-términos)

---

## 1. Primera Sección
### 1.1 Descripción del Problema y Solución Propuesta
Organizaciones como PYMEs, fundaciones, instituciones educativas e incluso empresas de alto nivel suelen manejar grandes cantidades de datos estructurados (bases de datos relacionales, hojas de cálculo, etc). Sin embargo, no cuentan con conocimientos técnicos o personal especializado para analizarlos.Se desaprovecha información valiosa que podría mejorar sus decisiones y operaciones, inclusive de los 3,64 millones de clientes potenciales  de una empresa establecida generados cada año, el 45% de los clientes potenciales se filtran como clientes malos debido al mal uso y tratamiento de los datos. Ocasionando así en grandes oportunidades perdidas, perdida de ingreso y reducción de eficiencia en las operaciones. Además estas empresas no cuentan con herramientas que traduzcan datos complejos en insights claros y útiles.

Nuestra solución se basa en una aplicación web desarrollada con Django y Bootstrap, que permita conectarse a bases de datos relacionales o cargar hojas de cálculo y plantear preguntas en lenguaje natural. Se usará un modelo de lenguaje natural (LLM) que traduzca esas preguntas a SQL y al ejecutar la consulta en lenguaje natural, la app permitirá al usuario observar y analizar items como: tablas de resultados, estadísticas automáticas y gráficos visuales e intuitivo.
Esta solución nos permite “hablar con los datos” y “hacer algo con ellos” sin necesidad de ser experto en SQL, Excel avanzado o contratar un analista para obtener estos resultados.


### 1.2 Personas y Roles
- Felipe Castro Jaimes -> Scrum Master
- Santiago -> Diseñador de Producto
- Alberto -> Arquitecto
- Andrés -> Tester
- Maria Fernanda Álvarez -> Programador
- Juan -> Programador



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
![Captura de pantalla 2025-08-02 a la(s) 6.12.40 p. m..png](attachment:909739e0-b191-4273-9fff-1059b3205bc6:Captura_de_pantalla_2025-08-02_a_la(s)_6.12.40_p._m..png)

---

### 1.4 Descripción del Proceso de Interacción




---

## 1.5. Glosario de Términos

| Término                  | Definición                                                                 |
|--------------------------|---------------------------------------------------------------------------|
| Bases de datos relacionales| Estructuras organizadas de datos donde la información se almacena en tablas relacionadas entre sí mediante claves primarias y foráneas. Utilizan SQL (Structured Query Language) para su gestión.   |
|Excel / Hojas de cálculo  |Aplicaciones de software que permiten organizar, analizar y manipular datos en formato tabular, muy usadas por empresas para tareas contables, logísticas o administrativas. |
|Lenguaje natural  |Forma de comunicación que usan los seres humanos, como el español o el inglés. En el contexto del reto, se refiere a permitir que los usuarios formulen preguntas o consultas a los datos en un lenguaje cotidiano. |
| Consulta a datos | Petición que se realiza a una base de datos o archivo para extraer información específica. Puede hacerse mediante lenguaje estructurado como SQL o a través de lenguaje natural con IA. |
|Especialistas de datos  |Profesionales con conocimientos técnicos en análisis, gestión y visualización de datos. Incluye perfiles como analistas de datos, ingenieros de datos o científicos de datos.  |
| Inteligencia Artificial (IA) |Campo de la informática que busca desarrollar sistemas capaces de realizar tareas que normalmente requieren inteligencia humana, como interpretar lenguaje natural o hacer inferencias.  |
| PYMES | Sigla de Pequeñas y Medianas Empresas. Son organizaciones con un número limitado de empleados y facturación, y representan una gran parte del sector productivo. |
| Fundaciones sin ánimo de lucro | Organizaciones cuyo objetivo principal no es obtener ganancias económicas, sino generar impacto social, ambiental o cultural, y que muchas veces carecen de recursos técnicos. |
---

## 2. Segunda Sección
### 2.1 Requisitos funcionales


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

- **URL:** [https://www.wiz.ai)
- **Pantallas de la aplicación:**

  
<img width="1435" height="698" alt="image" src="https://github.com/user-attachments/assets/e675235e-1a0f-48d3-b206-206b7462760e" />
<img width="1435" height="588" alt="image" src="https://github.com/user-attachments/assets/422edc60-6489-40d5-9b52-b6ddb1665651" />
<img width="1427" height="611" alt="image" src="https://github.com/user-attachments/assets/35e25101-0774-40cd-bccd-22e4de1acfe3" />
<img width="1414" height="723" alt="image" src="https://github.com/user-attachments/assets/20fd116c-b5e4-4da1-a522-b8d036aba8da" />


- **Descripción:**  
  Plataforma que permite hacer preguntas en lenguaje natural sobre propios archivos o bases de datos, con visualización de respuestas y exportación.

- **Diferencia principal con el proyecto a desarrollar:**  
  Enfocada en clientes corporativos, con precios elevados. Nuestra solución está pensada para fundaciones y pymes con menos recursos.

#### 2. Wiz.AI – Chat with your data

- **URL:** [https://www.wiz.ai)
- **Pantallas de la aplicación:**

  
<img width="1435" height="698" alt="image" src="https://github.com/user-attachments/assets/e675235e-1a0f-48d3-b206-206b7462760e" />
<img width="1435" height="588" alt="image" src="https://github.com/user-attachments/assets/422edc60-6489-40d5-9b52-b6ddb1665651" />
<img width="1427" height="611" alt="image" src="https://github.com/user-attachments/assets/35e25101-0774-40cd-bccd-22e4de1acfe3" />
<img width="1414" height="723" alt="image" src="https://github.com/user-attachments/assets/20fd116c-b5e4-4da1-a522-b8d036aba8da" />


- **Descripción:**  
  Plataforma que permite hacer preguntas en lenguaje natural sobre propios archivos o bases de datos, con visualización de respuestas y exportación.

- **Diferencia principal con el proyecto a desarrollar:**  
  Enfocada en clientes corporativos, con precios elevados. Nuestra solución está pensada para fundaciones y pymes con menos recursos.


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

## 3. Tercera Sección






## 4. Diseño de la arquitectura
### 4.1 Alcance

El MVP se enfocará en implementar el núcleo funcional de la solución: permitir que los usuarios carguen sus datos (archivos `.csv` o bases de datos relacionales) y realicen consultas en lenguaje natural para obtener respuestas automáticas en formato tabular o gráfico.

Dentro del alcance del MVP se incluyen las siguientes funcionalidades:

- Registro, inicio de sesión y gestión básica de roles.
- Carga de archivos `.csv` o `.xlsx` y conexión a bases de datos externas (PostgreSQL, MySQL, SQLite).
- Validación de estructuras tabulares para asegurar la legibilidad de los datos.
- Selección de tablas específicas dentro de bases de datos con múltiples tablas.
- Procesamiento de preguntas escritas en lenguaje natural.
- Conversión automática de preguntas en lenguaje natural a consultas SQL.
- Visualización de resultados en texto, tabla o gráficos básicos (como barras, líneas o pastel).
- Historial de preguntas realizadas y resultados obtenidos por usuario.
- Seguridad para garantizar el acceso exclusivo a los datos personales de cada usuario.
- Interfaz web intuitiva y responsiva, accesible desde dispositivos móviles y de escritorio.

Este alcance representa la base mínima viable de la solución completa, permitiendo validar su utilidad y funcionamiento antes de incluir funcionalidades adicionales en versiones futuras.





