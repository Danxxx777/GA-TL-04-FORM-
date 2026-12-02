# GA-TL-04 - Diseño y documentación del API REST del SSDC

Aplicaciones Distribuidas (ISR-701), paralelo A. Periodo SPA 2026-2027.

Como grupo CGLS, documentamos el API REST de `ms-evaluacion`, el microservicio del Sistema de Selección Docente y Convocatorias (SSDC) que permite calificar postulantes, consultar sus puntajes y ranking, registrar entrevistas y generar informes.

## Integrantes y responsabilidades

- **Coronel Gómez Khriz Alexander:** parte 4, Postman, integración del documento y entrega.
- **Giraldo Cagua Diego José:** parte 2, operaciones de escritura y modelos de datos.
- **Loor Mendoza Byron Daniel:** parte 1, estructura del contrato y endpoints de consulta.
- **Silva Triviño John Jairo:** parte 3, autenticación, errores y validación del contrato.

Estas responsabilidades corresponden al reparto acordado. Registramos los aportes efectivamente realizados en el documento del taller y cada integrante realiza sus propios commits.

## Proyecto de referencia

Tomamos como base el [PFC SSDC](https://github.com/Johnst2000/ta-pfc-e1-ssdc-distribuido) y el diseño de servicios de la actividad anterior.

Repositorio de esta actividad: [GA-TL-04-FORM-](https://github.com/Danxxx777/GA-TL-04-FORM-).

## Archivos del taller

- `docs/api/openapi.yaml`: contrato OpenAPI 3.0.3 con los cinco endpoints.
- `docs/api/SSDC-ms-evaluacion.postman_collection.json`: colección de Postman.
- `docs/api/SSDC-local.postman_environment.json`: entorno con `baseUrl` y `token`.
- `docs/api/validacion-swagger.png`: captura de una revisión previa en Swagger Editor. Se actualizará tras validar el contrato de entrega.
- `docs/diseno-api.tex` y `docs/diseno-api.pdf`: documento de diseño, trazabilidad, aportes y declaraciones.

Los archivos `docs/ga-tl-04.tex`, `docs/ga-tl-04-preparacion.pdf` y los JSON cuyo nombre comienza por `ssdc.postman_` corresponden a la preparación inicial. Para integrar la entrega utilizamos los archivos enumerados arriba.

## Endpoints y requisitos

Usamos `http://localhost:8080` como URL de desarrollo prevista. Todas las rutas requieren Bearer JWT.

- `GET /api/v1/convocatorias/{convocatoriaId}/ranking`: ranking paginado de postulantes, RF-08.
- `GET /api/v1/evaluaciones/{evaluacionId}/total`: detalle y total de una evaluación, RF-06.
- `PUT /api/v1/evaluaciones/{evaluacionId}/criterios`: actualización de puntajes por criterio, RF-05 y RF-06.
- `POST /api/v1/entrevistas`: registro de una entrevista, RF-07.
- `POST /api/v1/convocatorias/{convocatoriaId}/informes`: generación de un informe, RF-09.

## Decisiones de diseño

Mantenemos los recursos principales en plural y el prefijo `/api/v1` para identificar la versión. Usamos GET para consultar, PUT para reemplazar los puntajes por criterio y POST para crear entrevistas e informes. `ranking` y `total` son vistas previstas en el diseño del SSDC. Las consultas GET reciben parámetros en la ruta o en la URL, sin cuerpo de solicitud.

En el ranking usamos `page` desde 0 y `size` entre 1 y 100, con 20 elementos por defecto. Una convocatoria existente sin resultados devuelve `200` con una lista vacía; una convocatoria inexistente devuelve `404`.

Documentamos `200` para consultas y actualización, `201` para creaciones, `400` para datos inválidos, `401` para un token ausente o inválido, `404` para recursos inexistentes y `500` para fallos inesperados. Compartimos el esquema de error con `codigo`, `mensaje`, `timestamp` y `ruta`, además de `detalles` cuando corresponde.

## Revisión en Swagger Editor

1. Abrir [Swagger Editor](https://editor.swagger.io/).
2. Cargar el contenido completo de `docs/api/openapi.yaml`.
3. Revisar los cinco endpoints, parámetros, esquemas y respuestas.
4. Corregir los errores y revisar las advertencias antes de guardar la captura de la versión final, con fecha y hora del sistema visibles.

El contrato describe el comportamiento previsto del API. Su validación y los ejemplos documentados no acreditan la ejecución de un servidor.

## Importación en Postman

1. Seleccionar **Import** y cargar `docs/api/SSDC-ms-evaluacion.postman_collection.json` y `docs/api/SSDC-local.postman_environment.json`.
2. Seleccionar el entorno **SSDC local**.
3. Ajustar `baseUrl` a la dirección del entorno, sin barra final. El valor local previsto es `http://localhost:8080`.
4. Introducir un token válido en la variable local `token` cuando se disponga del servicio de autenticación. No publicar tokens reales.
5. Las cinco solicitudes guardadas incluyen 25 ejemplos de respuesta sincronizados con `openapi.yaml`. Los ejemplos de error muestran la solicitud asociada. Para ejecutar las solicitudes se necesita un servidor del API.

## Compilación del documento

Desde la carpeta `docs`, ejecutar:

```powershell
pdflatex -interaction=nonstopmode -halt-on-error diseno-api.tex
pdflatex -interaction=nonstopmode -halt-on-error diseno-api.tex
```

El resultado esperado es `docs/diseno-api.pdf`. Antes de entregar, revisamos su contenido, legibilidad y extensión de 1 a 2 páginas.

## Cierre de la entrega

El documento de diseño incluye el commit individual de cada integrante. Queda pendiente actualizar la captura de Swagger Editor con la versión final del contrato.

En el SGA entregamos únicamente el PDF de una página con los datos del grupo y la URL completa del [repositorio de este taller](https://github.com/Danxxx777/GA-TL-04-FORM-) en una sola línea. El equipo confirmó la autorización del docente para usar este repositorio.

Después de entregar, solicitamos retroalimentación al docente. Respondemos al issue indicando los cambios aplicados antes de implementar el contrato en PE-U2.
