# Pruebas automatizadas de software
## Entrega Semana 5
### Integrantes del equipo:
* Andrea Villamizar - af.villamizarr1@uniandes.edu.co
* Angello Villegas - a.villegasc2@uniandes.edu.co
* Nelson Leonel Fonseca - n.fonsecao@uniandes.edu.co
* Zamir Narro - j.narro@uniandes.edu.co

### Funcionalidades y escenarios seleccionados

| ID| Nombre Escenario |Funcionalidad | Responsable |
| --- | --- | --- | --- |
|EP01|Crear un borrador y publicar un post| Administración de post| Zamir Narro |
|EP02|Crear un tag, asignarlo a un post y ver en sitio| Administración de post| Zamir Narro |
|EP03|Crear 2 post con mismo titulo y verificar que URL sean distintas| Administración de post| Zamir Narro | 
|EP04|Crear post, verificar, eliminar post y verificar que no exista| Administración de post| Zamir Narro |
|EP05|Crear post, verificar, actualizar y verificar actualización| Administración de post| Zamir Narro |
|EP06|Creación de suscriptores desde el portal administrativo| Administración de suscriptores desde el portal administrativo | Andrea Villamizar|
|EP07|Eliminar suscriptor desde el portal administrativo | Administración de suscriptores desde el portal administrativo |Andrea Villamizar|
|EP08|Filtrar suscriptores| Administración de suscriptores desde el portal administrativo |Andrea Villamizar|
|EP09|Edición de suscriptores| Administración de suscriptores desde el portal administrativo |Andrea Villamizar|
|EP010|Editar descripción de portal principal| Gestión de información de portal principal |Andrea Villamizar|
|EP011|Creación de nueva página| Administración de páginas |Angello Villegas|
|EP012|Guardar Draft| Administración de páginas |Angello Villegas|
|EP013|Eliminación de nueva página| Administración de páginas |Angello Villegas|
|EP014|Editar página| Administración de páginas |Angello Villegas|
|EP015|Publicar page| Administración de páginas |Angello Villegas|
|EP016|Verificar que la creación de tags sea exitosa| Administración de tags|Nelson Leonel Fonseca|
|EP017|Verificar que la edición de tags sea exitosa| Administración de tags |Nelson Leonel Fonseca|
|EP018|Verificar que la eliminación de tags sea exitosa| Administración de tags |Nelson Leonel Fonseca|

### Resumen PRO y CONTRAS de Kraken y Cypress

#### Pros kraken
- Permite manejo de multiples usuarios
- Product owners, business analysts y stakeholders pueden escribir los casos de prueba
- Diseñado para el uso del formato Gherkin
#### Cons
- Baja compatibilidad con arquitecturas ARM
- La rehusaiblidad de los escenarios es menor en comparación con Cypress

#### Pros Cypress
- Framework bastante robusto, requiere poca configuración
- Permite el uso de patrón Page Object Model lo cual facilita el entendimiento de los test cases y la reusabilidad
#### Desventajas
- No es posible simular multiples usuarios
- Requiere conocimiento técnico para escribir y entender los casos de prueba


## Entrega Semana 6

### Funcionalidades y escenarios seleccionados

| ID| Nombre Escenario |Funcionalidad | Responsable |Herramienta VRT
| --- | --- | --- | --- | --- |
|EP02|Crear un tag, asignarlo a un post y ver en sitio| Administración de post| Zamir Narro |BackstopJS|
|EP03|Crear 2 post con mismo titulo y verificar que URL sean distintas| Administración de post| Zamir Narro | BackstopJS|
|EP06|Creación de suscriptores desde el portal administrativo| Administración de suscriptores desde el portal administrativo | Andrea Villamizar|ResembleJS|
|EP07|Eliminar suscriptor desde el portal administrativo | Administración de suscriptores desde el portal administrativo |Andrea Villamizar|BackstopJS|
|EP09|Edición de suscriptores| Administración de suscriptores desde el portal administrativo |Andrea Villamizar|BackstopJS|
|EP011|Creación de nueva página| Administración de páginas |Angello Villegas|BackstopJS|
|EP013|Eliminación de nueva página| Administración de páginas |Angello Villegas|BackstopJS|
|EP016|Verificar que la creación de tags sea exitosa| Administración de tags|Nelson Leonel Fonseca| BackstopJS|
|EP017|Verificar que la edición de tags sea exitosa| Administración de tags |Nelson Leonel Fonseca| BackstopJS|

### Resumen PRO y CONTRAS de BackstopJS y ResembleJS

#### Pros BackstopJS
- Provee una completa suite de pruebas y alta capacidad de customización
- Genera tras la ejecución un reporte interactivo detallado que resalta las diferencias
- Se puede configurar múltiples dispositivos y viewports. Es bueno para testing de responsive web design
- Puedes definir múltiples escenarios en el archivo de configuración. Estos escenarios también pueden incluir acciones
- Usa headless browser, lo cual lo hace ideal para integrar con herramientas de CI

#### Desventajas BackstopJS
- La configuración inicial requiere más trabajo
- Está optimizado para Chrome. Su soporte para otros browsers es limitado

#### Pros ResembleJS
- Es flexible ya que trabaja tanto en el browser como en Node, por ello puede ser usado en amplio rango de aplicaciones
- No es un testing framework y se puede integrar en otras herramientas de testing
- Su API es sencilla y fácil de usar
- No requiere mayor configuración inicial
- Se puede configurar su nivel de tolerancia para las comparaciones

#### Desventajas ResembleJS
- Se limita a comparación de imágenes
- Su configuración es manual porque es solo una librería

#### Decisiones sobre la implementación
Aquí se pueden encontrar explicaciones sobre las diferentes decisiones tomadas durante el proceso de automatización 
[Link al video](https://drive.google.com/file/d/1Lscn8HZc_NKJn4h0A0oo2GJ5OToFIetE/view)

### Indicendias:
https://github.com/jnarro-miso/ghost-issue-tracker/issues
1. [[BUG] Defecto visual: vista previa no es visible durante la edición de la página](https://github.com/jnarro-miso/ghost-issue-tracker/issues/21)
2. [[BUG] Defecto visual: No se evidencia la funcionalidad "filtrar miembros" ](https://github.com/jnarro-miso/ghost-issue-tracker/issues/22)
3. [[BUG] Defecto visual: lista de páginas no tiene botón de edición](https://github.com/jnarro-miso/ghost-issue-tracker/issues/23)
4. [[BUG] Defecto visual: No se confirma la eliminación de un usuario. ](https://github.com/jnarro-miso/ghost-issue-tracker/issues/24)
5. [[BUG] Defecto visual: en la vista de páginas el filtro de tipo de acceso fue removido](https://github.com/jnarro-miso/ghost-issue-tracker/issues/25)

## Entrega Semana 7
### ¿Cómo se generaron los 120 escenarios?
_Descripción de las estrategias usadas y cómo se integran estas estrategias en los escenarios de pruebas. Se debe evidenciar en la descripción que se usan las tres estrategias solicitadas: pool de datos a-priori, pool de datos (pseudo) aleatorio dinámico y escenario aleatorio._

***

**_Los escenarios del #01 al #10 expuestos en la siguiente tabla y ubicados en estos documentos del repo [10Escenarios-a-piori.cy.js](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-a-piori.cy.js), [10Escenarios-pseudoAleatorio.cy.js](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-pseudoAleatorio.cy.js), [10Escenarios-aleatorios.cy.js](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-aleatorios.cy.js)_** fueron seleccionados en base a la evidente necesidad de datos para su ejecución. Para abordar estas necesidades, se implementaron tres estrategias de generación de datos solicitadas: a priori, (pseudo)aleatoria y totalmente aleatoria.

Para el caso de los datos a priori en estos escenarios, se ha utilizado una API generada por Mockaroo, la cual proporciona tres conjuntos de datos que incluyen campos como "name", "email", "note", "nameTag", "colorTag" y "descriptionTag". Estos datos se inicializan en la función "before()" del documento correspondiente, garantizando así la disponibilidad de un pool de datos establecido antes del inicio de la ejecución de los escenarios, cumpliendo con la definición de datos a priori.

La estrategia de generación de datos (pseudo)aleatorios para estos escenarios se implementó utilizando la biblioteca Faker. Se generó una semilla utilizando "faker.seed()", lo que permitió replicar los mismos conjuntos de datos en diferentes ejecuciones. Esto garantiza la consistencia de los datos generados y cumple con la definición de datos (pseudo)aleatorios.

Por último, la estrategia de generación de datos totalmente aleatorios para estos escenarios también se llevó a cabo con Faker. En este caso, cada dato necesario para los escenarios se genera aleatoriamente en el momento de su solicitud. Esto asegura que cada ejecución produzca conjuntos de datos únicos y cumple con la definición de datos aleatorios.
### Funcionalidades y escenarios seleccionados

|  No | Nombre Escenario |A-priori| (pseudo) aleatorio |aleatorio| Responsable |
| --- | --- | --- | --- | --- |--- |
|Escenario #01|Creación de suscriptores desde el portal administrativo correctamente.| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-a-piori.cy.js)| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-pseudoAleatorio.cy.js) | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-aleatorios.cy.js) |Andrea Villamizar |
|Escenario #02|Creación de suscriptores desde el portal administrativo suministrando correo inválido.| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-a-piori.cy.js)| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-pseudoAleatorio.cy.js) | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-aleatorios.cy.js) |Andrea Villamizar |
|Escenario #03|Edición de suscriptores correctamente.| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-a-piori.cy.js)| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-pseudoAleatorio.cy.js) | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-aleatorios.cy.js) |Andrea Villamizar |
|Escenario #04|Edición de suscriptores incorrecto.| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-a-piori.cy.js)| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-pseudoAleatorio.cy.js) | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-aleatorios.cy.js) |Andrea Villamizar |
|Escenario #05|Editar descripción de portal principal| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-a-piori.cy.js)| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-pseudoAleatorio.cy.js) | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-aleatorios.cy.js) |Andrea Villamizar |
|Escenario #06|Invitar un colaborador (staff) correctamente.| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-a-piori.cy.js)| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-pseudoAleatorio.cy.js) | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-aleatorios.cy.js) |Andrea Villamizar |
|Escenario #07|Invitar un colaborador (staff) con datos incorrectos| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-a-piori.cy.js)| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-pseudoAleatorio.cy.js) | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-aleatorios.cy.js) |Andrea Villamizar |
|Escenario #08|Editar las Social Accounts| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-a-piori.cy.js)| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-pseudoAleatorio.cy.js) | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-aleatorios.cy.js) |Andrea Villamizar |
|Escenario #09|Agregar tags correctamente.| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-a-piori.cy.js)| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-pseudoAleatorio.cy.js) | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-aleatorios.cy.js) |Andrea Villamizar |
|Escenario #10|Agregar tags con datos erróneos.| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-a-piori.cy.js)| [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-pseudoAleatorio.cy.js) | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/10Escenarios-aleatorios.cy.js) |Andrea Villamizar |
| Escenario 11 | Creación de nueva página | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | No | Angello Villegas |
| Escenario 12 | Eliminación de nueva página | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | No | Angello Villegas |
| Escenario 13 | Guardar Draft | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | No | Angello Villegas | 
| Escenario 14 | Editar página | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | No | Angello Villegas |
| Escenario 15 | Publicar página | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | No | Angello Villegas |
| Escenario 16 | Add tag to page | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | No | Angello Villegas |
| Escenario 17 | Add more than one tag to page | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | No | Angello Villegas |
| Escenario 18 | change default URI to page | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | No | Angello Villegas |
| Escenario 19 | Words counter works correctly | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | No | Angello Villegas |
| Escenario 20 | Excerpt text with 299 chars | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 21 | Excerpt text with 300 chars | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 22 | Excerpt text with 301 chars | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 23 | Set publish date in correct format | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 24 | Set publish date in incorrect format | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 25 | Set publish hour in incorrect format | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 26 | Add Facebook card title 299 chars long | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 27 | Add Facebook card title 300 chars long | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 28 | Add Facebook card title 301 chars long | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 29 | Add Facebook card description 499 chars long | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 30 | Add Facebook card description 500 chars long | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 31 | Add Facebook card description 501 chars long | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 32 | Add X card title 299 chars long | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 33 | Add X card title 300 chars long | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 34 | Add X card title 301 chars long | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 35 | Add X card Description 499 chars long | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 36 | Add X card Description 500 chars long | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 37 | Add X card Description 501 chars long | No | No | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | Angello Villegas |
| Escenario 38 | Set uri with special characters | Si | No | No | Angello Villegas |
| Escenario 39 | Set uri with white spaces | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | No | No | Angello Villegas |
| Escenario 40 | Set invalid URL to metadata cononical URL | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | No | No | Angello Villegas |
| Escenario 41 | Set valid URL to metadata cononical URL | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | No | No | Angello Villegas |
| Escenario 42 | Set publish date to date that has already passed | [Si](https://github.com/jnarro-miso/ghost-e2e/blob/main/cypress/e2e/pages.cy.js) | No | No | Angello Villegas |



### Incidencias (10):
https://github.com/jnarro-miso/ghost-issue-tracker/issues
1. [[BUG] Se permite caracteres especiales en el "nombre" al momento de crear un suscriptor](https://github.com/jnarro-miso/ghost-issue-tracker/issues/27)
2. [[BUG] Se permite enviar la invitación a colaboradores a correos que no cumplen con formato válido para correo.](https://github.com/jnarro-miso/ghost-issue-tracker/issues/28)
3. [[BUG] Se permite caracteres especiales en el "nombre" y "correo" al momento de editar un suscriptor](https://github.com/jnarro-miso/ghost-issue-tracker/issues/29)
4. [[BUG] Se permite crear tags con nombre, slug y descripción con caracteres especiales](https://github.com/jnarro-miso/ghost-issue-tracker/issues/30)
5. [[BUG] Metadata de la página permite URLs mal formateadas](https://github.com/jnarro-miso/ghost-issue-tracker/issues/26)
6. [[BUG] Sección "New page" permite horas de publicación invalidas](https://github.com/jnarro-miso/ghost-issue-tracker/issues/31)
7. [[BUG] Sección "New Page" permite asignar fechas de publicación que ya pasaron](https://github.com/jnarro-miso/ghost-issue-tracker/issues/32)
8. [[BUG] Slug de tag se recorta al llegar al máximo de caracteres](https://github.com/jnarro-miso/ghost-issue-tracker/issues/33)
9. [[BUG] Permite crear tag con un emoji como nombre](https://github.com/jnarro-miso/ghost-issue-tracker/issues/34)
10. [[BUG] Botón de Publicar no desaparece al limpiar campos de post](https://github.com/jnarro-miso/ghost-issue-tracker/issues/35)