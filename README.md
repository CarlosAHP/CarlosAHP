# Carlos Alfonso

**QA Backend · Automatización de APIs**

Backend QA Engineer · API test automation · data reconciliation

Verifico servicios backend por el contrato HTTP y por los datos que devuelven: código de estado, cuerpo, casos negativos y diferencias entre fuentes. Automatizo esa verificación para que el fallo quede en un reporte, con el request y la respuesta, antes de llegar a quien usa el sistema.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/carlos-hernandez-34163a1a8/)
[![Email](https://img.shields.io/badge/Email-alfonsocarlos200@gmail.com-444?style=flat&logo=gmail&logoColor=white)](mailto:alfonsocarlos200@gmail.com)

Abierto a roles de **QA Backend**, **SDET** y automatización de APIs.

---

## Qué reviso en un backend

| Riesgo | Cómo lo cubro |
| --- | --- |
| El contrato HTTP cambió | Status, cuerpo y campos obligatorios en cada operación |
| El caso feliz es el único que pasa | Escenarios negativos (datos vacíos, error esperado) junto al flujo correcto |
| Nadie entiende el fallo | Gherkin para el escenario y reporte Serenity con request y respuesta |
| Dos fuentes no coinciden | Conciliación campo a campo, con tolerancia y reporte solo de diferencias |
| El API no se puede leer | Colección de Postman alineada a los mismos casos que el código |

---

## Trabajo que lo demuestra

### [Automatización de API con Rest Assured](https://github.com/CarlosAHP/QA_carlosalfonso)

Suite sobre una API REST pública. Cubre listar, crear, actualizar y borrar, más el registro sin datos obligatorios y su error.

Java 17 · Rest Assured 5 · Serenity BDD · Screenplay · Cucumber · JUnit 5 · Maven · Postman

Los escenarios viven en Gherkin. Las acciones y las validaciones están separadas (Tasks y Questions), así que un caso nuevo no reescribe toda la suite. El reporte de Serenity deja el HTTP completo de cada paso.

### [Conciliación Excel contra Supabase](https://github.com/CarlosAHP/Pandas_Excel_comparacion)

Compara el desglose financiero de un estado de cuenta en Excel contra las cotizaciones en Supabase. Marca coincidencias y diferencias por unidad, con tolerancia de redondeo de ±0.01, y exporta un reporte solo con lo que hay que revisar.

Python · pandas · Supabase · mapeo de campos en YAML · GitHub Actions

Es el mismo trabajo de QA de datos que se hace cuando un backend y un archivo de negocio no cuentan lo mismo.

### [API de laboratorio clínico](https://github.com/CarlosAHP/AppLaBackend)

API REST en Flask con PostgreSQL y autenticación JWT: pacientes, resultados, reportes y pagos. Incluye pruebas de integración de endpoints y documentación por recurso.

Python · Flask · PostgreSQL · JWT

Construir el servicio y probarlo es lo que permite leer un fallo desde el contrato y desde el código, no solo desde Postman.

---

## Stack que uso para calidad

**Automatización**  
![Java](https://img.shields.io/badge/Java_17-007396?style=flat&logo=openjdk&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit_5-25A162?style=flat&logo=junit5&logoColor=white)
![Rest Assured](https://img.shields.io/badge/Rest_Assured-5-8A2BE2?style=flat)
![Cucumber](https://img.shields.io/badge/Cucumber-23D96C?style=flat&logo=cucumber&logoColor=white)
![Serenity](https://img.shields.io/badge/Serenity_BDD-Screenplay-5C2D91?style=flat)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white)

**APIs y datos**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)

**Entrega**  
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

También he construido APIs en [Java](https://github.com/CarlosAHP/web_api_empleado_java) y [C#](https://github.com/CarlosAHP/web_api_Empleados). Ese contexto sirve para probar el contrato conociendo cómo está armado el servicio.

---

## Actividad

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=CarlosAHP&show_icons=true&theme=dracula&include_all_commits=true&count_private=true&hide_border=true&hide_title=true&hide=issues" alt="Estadísticas de GitHub de Carlos Alfonso" />
  <br/><br/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=CarlosAHP&layout=compact&langs_count=6&theme=dracula&hide_border=true" alt="Lenguajes más usados por Carlos Alfonso" />
</div>

---

## Contacto

[LinkedIn](https://www.linkedin.com/in/carlos-hernandez-34163a1a8/) · [alfonsocarlos200@gmail.com](mailto:alfonsocarlos200@gmail.com) · [github.com/CarlosAHP](https://github.com/CarlosAHP)
