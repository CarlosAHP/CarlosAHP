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

<table>
  <tr>
    <td align="center" width="88"><img src="https://cdn.simpleicons.org/openjdk/437291" width="40" height="40" alt="Java" /><br/>Java 17</td>
    <td align="center" width="88"><img src="https://cdn.simpleicons.org/junit5/25A162" width="40" height="40" alt="JUnit 5" /><br/>JUnit 5</td>
    <td align="center" width="88"><img src="assets/rest-assured.svg" width="40" height="40" alt="Rest Assured" /><br/>Rest Assured</td>
    <td align="center" width="88"><img src="https://cdn.simpleicons.org/cucumber/23D96C" width="40" height="40" alt="Cucumber" /><br/>Cucumber</td>
    <td align="center" width="88"><img src="assets/serenity.svg" width="40" height="40" alt="Serenity BDD" /><br/>Serenity</td>
    <td align="center" width="88"><img src="https://cdn.simpleicons.org/apachemaven/C71A36" width="40" height="40" alt="Maven" /><br/>Maven</td>
    <td align="center" width="88"><img src="https://cdn.simpleicons.org/postman/FF6C37" width="40" height="40" alt="Postman" /><br/>Postman</td>
  </tr>
</table>

**APIs y datos**

<table>
  <tr>
    <td align="center" width="88"><img src="https://cdn.simpleicons.org/python/3776AB" width="40" height="40" alt="Python" /><br/>Python</td>
    <td align="center" width="88">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/flask/FFFFFF" />
        <img src="https://cdn.simpleicons.org/flask/000000" width="40" height="40" alt="Flask" />
      </picture>
      <br/>Flask
    </td>
    <td align="center" width="88"><img src="https://cdn.simpleicons.org/postgresql/4169E1" width="40" height="40" alt="PostgreSQL" /><br/>PostgreSQL</td>
    <td align="center" width="88"><img src="https://cdn.simpleicons.org/supabase/3ECF8E" width="40" height="40" alt="Supabase" /><br/>Supabase</td>
    <td align="center" width="88">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/pandas/E70488" />
        <img src="https://cdn.simpleicons.org/pandas/150458" width="40" height="40" alt="pandas" />
      </picture>
      <br/>pandas
    </td>
  </tr>
</table>

**Entrega**

<table>
  <tr>
    <td align="center" width="88"><img src="https://cdn.simpleicons.org/git/F05032" width="40" height="40" alt="Git" /><br/>Git</td>
    <td align="center" width="88"><img src="https://cdn.simpleicons.org/githubactions/2088FF" width="40" height="40" alt="GitHub Actions" /><br/>Actions</td>
  </tr>
</table>

También he construido APIs en [Java](https://github.com/CarlosAHP/web_api_empleado_java) y [C#](https://github.com/CarlosAHP/web_api_Empleados). Ese contexto sirve para probar el contrato conociendo cómo está armado el servicio.

---

## Actividad

<div align="center">
  <img src="https://github-readme-stats-one-bice.vercel.app/api?username=CarlosAHP&show_icons=true&theme=dracula&hide_border=true" alt="Estadísticas de GitHub de Carlos Alfonso" />
  <br/><br/>
  <img src="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=CarlosAHP&layout=compact&langs_count=6&theme=dracula&hide_border=true" alt="Lenguajes más usados por Carlos Alfonso" />
</div>

---

## Contacto

[LinkedIn](https://www.linkedin.com/in/carlos-hernandez-34163a1a8/) · [alfonsocarlos200@gmail.com](mailto:alfonsocarlos200@gmail.com) · [github.com/CarlosAHP](https://github.com/CarlosAHP)
