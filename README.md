# GA-TL-04 - API REST del SSDC

Proyecto de referencia: Sistema de Selección Docente y Convocatorias (SSDC).

## Preparación de mi parte

Soy Byron Daniel Loor Mendoza y tengo asignada la parte 1: estructura del contrato y dos endpoints de consulta. Coronel toma la parte 4: Postman, integración del documento y entrega.

Mi parte del contrato está en `docs/api/openapi.yaml`: `GET /api/v1/convocatorias/{convocatoriaId}/ranking` (RF-08) y `GET /api/v1/evaluaciones/{evaluacionId}/total` (RF-06). Los otros tres endpoints quedan a cargo del integrante 2. La captura de validación en Swagger Editor corresponde al integrante 3. El contrato documenta el diseño; no demuestra una API implementada ni pruebas de ejecución.

## Justificación de mi parte

Mantengo los recursos principales `convocatorias` y `evaluaciones` en plural y el prefijo `/api/v1` para expresar la versión. Uso GET porque ambas operaciones consultan información. `ranking` y `total` identifican vistas de esos recursos ya previstas en el diseño anterior del SSDC. Los identificadores UUID van en la ruta; estas consultas no necesitan cuerpo de solicitud.

Para el ranking reutilizo la paginación del contrato: `page` comienza en 0 y `size` admite entre 1 y 100 elementos, con 20 por defecto. Una consulta sin resultados devuelve `200` y una lista vacía; una convocatoria inexistente devuelve `404`. Uso `400` para parámetros inválidos, `401` para problemas del token y `500` para errores inesperados. Ambos endpoints heredan Bearer JWT y usan el esquema común de error. Sus ejemplos de éxito coinciden con los de la colección existente; los ejemplos de error del contrato incluyen la ruta consultada y un campo inválido pertinente.

## Importación en Postman

1. Abrir Postman y seleccionar **Import**.
2. Seleccionar `docs/api/ssdc.postman_collection.json` y `docs/api/ssdc.postman_environment.json`.
3. Seleccionar el entorno **SSDC - entorno local**.
4. Completar `base_url` con la dirección acordada, sin barra final. Las solicitudes usarán `{{base_url}}` seguido de la ruta exacta del contrato.
5. Completar `token` localmente cuando corresponda. Mantener vacíos los valores exportados al repositorio.

La colección está vacía por ahora. Su autenticación base es Bearer con `{{token}}`; las solicitudes públicas deberán configurarse sin autenticación según OpenAPI.

## Documento

`docs/ga-tl-04.tex` contiene únicamente la estructura de preparación. Coronel integra el documento con el contrato, las justificaciones y los aportes de todos. La declaración de IA la escribe cada integrante; todavía no se ha incorporado.

El PDF del SGA se preparará por separado con los datos identificativos confirmados y la URL completa del repositorio en una sola línea.
