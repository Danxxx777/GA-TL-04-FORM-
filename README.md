# GA-TL-04 - API REST del SSDC

Proyecto de referencia: Sistema de Selección Docente y Convocatorias (SSDC).

## Preparación de mi parte

Soy Byron Daniel Loor Mendoza y tengo asignada la parte 4: colección de Postman, integración del documento y preparación del PDF del SGA.

Tengo preparada la base de la colección y del entorno en `docs/api/`. Todavía debo incorporar las cinco solicitudes y sus ejemplos cuando el equipo comparta el contrato OpenAPI. No he ejecutado pruebas ni validado el contrato en Swagger Editor.

## Importación en Postman

1. Abrir Postman y seleccionar **Import**.
2. Seleccionar `docs/api/ssdc.postman_collection.json` y `docs/api/ssdc.postman_environment.json`.
3. Seleccionar el entorno **SSDC - entorno local**.
4. Completar `base_url` con la dirección acordada, sin barra final. Las solicitudes usarán `{{base_url}}` seguido de la ruta exacta del contrato.
5. Completar `token` localmente cuando corresponda. Mantener vacíos los valores exportados al repositorio.

La colección está vacía por ahora. Su autenticación base es Bearer con `{{token}}`; las solicitudes públicas deberán configurarse sin autenticación según OpenAPI.

## Documento

`docs/ga-tl-04.tex` contiene únicamente la estructura de preparación. Para cerrarlo necesito el contrato, las justificaciones y los aportes de mis compañeros. La declaración de IA la escribe cada integrante; todavía no se ha incorporado.

El PDF del SGA se preparará por separado con los datos identificativos confirmados y la URL completa del repositorio en una sola línea.
