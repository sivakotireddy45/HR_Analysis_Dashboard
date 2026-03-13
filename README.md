## Building an Dashboard to improve employee performance and improve employee retention(reduce attrition) for an HR.

***KPI -- Key Performance Indicators***
**A KPI is a measurable value used to track how well a business or process is performing compared to its goals.**
*Power BI uses KPI visuals to show whether a target is achieved, improving, or declining.*

### Components of KPI in PowerBI
**1)Indicator --- Actual Value**
**2)Target --- Goal to achieve**
**3)Trend --- Shows progress over time**

### DashBoard setup
**Points to consider to build Dashboard and to build KPIs**
***1)Scope of the Project(Why and How many employees are leaving the company on various factors)***
***2)KPIs support story(the KPIs need to explain the dashboard)***

**Creating the pivot tables for KPIs**
<img width="253" height="106" alt="image" src="https://github.com/user-attachments/assets/de084357-692d-423c-8428-5cff13eea239" />

<img width="605" height="360" alt="image" src="https://github.com/user-attachments/assets/6939d3ec-d91d-43a7-b10c-3297d38a3154" />

<img width="608" height="356" alt="image" src="https://github.com/user-attachments/assets/bcfa2252-bff3-48cd-a283-d6a292b23a6e" />

<img width="608" height="368" alt="image" src="https://github.com/user-attachments/assets/2c50edab-775e-42b3-929b-514b27c7a70f" />

**How to clean data and process it**
*1)Check for null values by going to **Transform data -> View -> Column Quality ->Check error percentage***
*2)Check if the ID is repeated more than once(It is primary key) and select all columns and press remove duplicates*
*3)To find spelling mistakes check one by one coloumn by applying filter*
<img width="435" height="479" alt="image" src="https://github.com/user-attachments/assets/985ebaf5-ace4-4330-aac1-6d9546e6b649" />
*Here Travel_Rarely repeated twice with differently. So, we need to replace the value with either one*
*4)Finally we need to check the type of the columns and change it if by default PowerBI not identified(select all columns -> Transform data -> detect datatypes)*







