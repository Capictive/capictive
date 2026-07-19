# Capictive Lima — plan de ejecución del MVP

Observatorio cívico de Lima para que una persona parta de un problema local, conozca las propuestas municipales relacionadas, evalúe su evidencia y pueda seguir el compromiso luego de la elección. El producto informa y contextualiza; no recomienda por quién votar.

Este README convierte el plan de desarrollo en una guía de trabajo para el repositorio. La prioridad es lanzar un núcleo territorial y trazable antes de sumar IA, visualizaciones complejas o funciones premium.

## Objetivo verificable del MVP

Una persona puede seleccionar un distrito de Lima, elegir un problema local prioritario, ver las candidaturas municipales y comparar hasta tres propuestas con evidencia, contexto municipal y criterios explícitos. Después de la elección, la misma ficha debe permitir seguir el compromiso, presupuesto, ejecución y resultado disponible.

No se publica una propuesta, un resumen ni una conclusión analítica sin revisión humana.

## Principios que no se negocian

- **Neutralidad:** no hay recomendación, ranking político ni predicción electoral.
- **Trazabilidad:** cada dato relevante conserva fuente, URL, fecha de consulta y, cuando aplica, página o minuto exacto.
- **Territorialidad:** el UBIGEO es el filtro inicial y la clave de navegación; no se parte de una lista nacional de personas.
- **Comparabilidad:** todas las candidaturas usan los mismos ejes y criterios visibles.
- **Revisión editorial:** la IA puede sugerir extracción y clasificación, pero nunca publicar.
- **Correcciones públicas:** cada cambio conserva fecha, motivo e historial.
- **Accesibilidad y móvil:** las fichas deben ser rápidas de leer y funcionar bien en conexión móvil.

## Diferencia frente a Voto Informado

Capictive Lima no busca duplicar un catálogo oficial de candidaturas, hojas de vida y planes de gobierno. Usa esas fuentes como evidencia primaria y aporta una capa distinta: **problemas locales → propuestas → capacidad municipal → seguimiento público**.

La pregunta central no es “¿quién postula?”, sino “¿qué propone cada candidatura para este problema de mi distrito, qué tan definido está, qué recursos o competencias requiere y cómo podremos comprobarlo después?”.

Las funciones que crean esa diferencia son:

1. Navegación por problemas locales antes que por persona o partido.
2. Fichas de promesa con acción, plazo, presupuesto, competencia, indicador, dependencias y evidencia exacta.
3. Contexto municipal: brechas, presupuesto, ejecución, obras y servicios relacionados.
4. Comparador por problema, no solo por candidatura.
5. Línea de tiempo de compromiso: campaña, presupuesto, ejecución y resultado.
6. Metodología, etiquetas de evidencia e historial de correcciones visibles.

No se asignan “notas” globales ni se declara una propuesta buena o mala. Cuando falte información, se describe el vacío verificable —por ejemplo, “no especifica presupuesto”— y se enlaza al documento de origen.

## Estado actual del repositorio

La base actual sirve como referencia visual y de producto, pero todavía no contiene el núcleo electoral municipal.

| Área | Estado encontrado | Implicación |
| --- | --- | --- |
| `LandingPage/` | Proyecto Astro 6 mínimo; hoy solo renderiza el título `Capictive`. | Puede evolucionar como landing pública, pero no implementa el portal electoral. |
| `LandingPage/package.json` | Solo incluye Astro; aún no hay Tailwind, mapas, autenticación, API ni pruebas. | No conviene asumir que la arquitectura del plan ya existe. |
| `docs/` | Documentación de Capictive sobre problemas públicos, plan de gobierno y cámara legislativa. | Es una buena referencia de tono y dirección, pero debe adaptarse al caso municipal y a UBIGEO. |
| `docs/markdown/architecture.es.md` y `sources.es.md` | Están vacíos. | Se deben completar con la arquitectura y el inventario de fuentes del nuevo producto. |
| `platform/` y `web/` | Sin implementación funcional. | Son nombres disponibles, no módulos listos para integrar. |
| `information/` | Solo conserva metadatos de un repositorio Git; no hay contenido de producto disponible en esta copia. | No se debe planificar dependencias sobre este directorio hasta recuperar o clonar su contenido. |

El plan recomienda Next.js, FastAPI, PostgreSQL/PostGIS, almacenamiento de evidencias y workers de procesamiento. Eso es adecuado para la meta, pero crear todo a la vez bloquearía el avance. Primero se debe validar un corte vertical con un distrito piloto de Lima y carga editorial manual.

## Decisiones iniciales

1. **Lima primero.** El producto se limita a Lima Metropolitana. Dentro de Lima, se inicia en uno o pocos distritos priorizados y se amplía solo cuando el flujo editorial demuestre calidad.
2. **Problemas antes que candidatos.** La portada y el comparador comienzan por un problema de distrito; las candidaturas son la respuesta consultable a ese problema.
3. **Alcaldías primero.** Cubrir alcaldías distritales y, cuando corresponda, la municipalidad metropolitana; dejar regidurías, gobernaciones y cobertura nacional para fases posteriores.
4. **Datos oficiales primero.** Una candidatura sin fuente oficial no se publica como completa.
5. **Carga manual antes que automatización.** El primer éxito es registrar una candidatura completa, una propuesta y su evidencia; luego se automatiza lo repetible.
6. **Comunidad con control editorial.** Aportes externos crean borradores, evidencia o alertas; nunca modifican contenido canónico ni publican directamente.
7. **Monorepo cuando exista el primer vertical slice.** La landing actual puede mantenerse aislada mientras se define el contrato de datos. Migrarla o integrarla al monorepo solo después de confirmar la estructura de apps y paquetes.

## Alcance

### Incluido para lanzar

- Selector y páginas por distrito de Lima, respaldados por UBIGEO.
- Problemas locales priorizados, con sus fuentes de contexto.
- Elecciones, cargos y candidaturas por territorio.
- Ficha pública de candidatura: persona, organización, cargo, estado, experiencia declarada y enlaces a fuentes.
- Documentos originales: hoja de vida, plan de gobierno y resoluciones relevantes.
- Propuestas estructuradas con tema, texto, evidencia, competencia municipal, plazo, presupuesto e indicador.
- Comparador de hasta tres candidaturas con los mismos criterios.
- Línea de tiempo de compromisos para preparar el seguimiento posterior a la elección.
- Panel editorial con estados de revisión y registro de correcciones.
- Página pública de metodología y correcciones.
- Portal de aportes de comunidad para fuentes, datos y observaciones, sujeto a revisión.

### Fuera del MVP

- Recomendaciones automáticas, predicciones y rankings.
- Chatbot sin evidencia verificable.
- Comentarios o red social.
- App móvil nativa.
- Análisis profundo de todas las regidurías.
- Transcripción y análisis de entrevistas como requisito de lanzamiento.
- Publicación directa, anónima o automática de contenido aportado por comunidad o agentes externos.

## Flujo de producto y publicación

```text
Ciudadano
  → selecciona distrito de Lima y problema local
  → encuentra propuestas y candidaturas relacionadas
  → lee ficha, contexto y abre evidencia
  → compara hasta tres candidaturas
  → vuelve después para seguir el compromiso

Fuente oficial
  → descarga + URL + fecha + hash
  → extracción / normalización
  → borrador asistido (opcional)
  → revisión editorial
  → publicación o corrección con historial

Comunidad / organización aliada / agente externo autorizado
  → propone una fuente, dato u observación con evidencia
  → pasa por validación y revisión editorial
  → se incorpora como versión publicada o se rechaza con motivo
```

Estados editoriales obligatorios:

`PENDIENTE → EXTRAÍDO → BORRADOR_IA (opcional) → EN_REVISIÓN → APROBADO → PUBLICADO`

Una revisión puede devolver el elemento a `OBSERVADO`; un cambio ya publicado crea `CORREGIDO`. Solo `PUBLICADO` puede llegar al portal ciudadano.

## Modelo de información mínimo

La persona no es la candidatura: una misma persona puede postular a distintos cargos, territorios o elecciones. Esta separación evita duplicados y conserva historial.

```text
Territory (UBIGEO, jerarquía)
Election + Office
Person + PoliticalOrganization
             ↓
         Candidacy
             ↓
 SourceDocument / GovernmentPlan
             ↓
 Proposal + Evidence + EditorialReview + Correction
```

Entidades iniciales y campos mínimos:

| Entidad | Campos esenciales |
| --- | --- |
| `territory` | `id`, `ubigeo`, `name`, `level`, `parent_id`, población opcional. |
| `election` | `id`, nombre, fecha, tipo, estado. |
| `office` | `id`, nombre, nivel, territorio aplicable. |
| `person` | `id`, nombre oficial, datos declarados y referencias de fuente. |
| `political_organization` | `id`, nombre, sigla, estado y fuente. |
| `candidacy` | persona, elección, cargo, territorio, organización, estado de inscripción. |
| `source_document` | tipo, URL origen, archivo, hash, fecha de consulta, página de evidencia y estado de procesamiento. |
| `local_problem` | distrito, tema, descripción, indicadores de contexto, fuente y fecha de actualización. |
| `proposal` | candidatura, tema, problema, texto fiel, acción, competencia, plazo, presupuesto, indicador, dependencias y estado editorial. |
| `commitment_timeline` | propuesta, hito de campaña/presupuesto/ejecución/resultado, fecha, estado, evidencia y observación. |
| `evidence` | documento o entrevista, página/minuto, fragmento, nivel de evidencia y fecha de consulta. |
| `editorial_review` | entidad revisada, revisor, decisión, observación y fecha. |
| `correction` | contenido afectado, motivo, versión anterior, versión nueva y fecha de publicación. |
| `contributor` | persona u organización, tipo, estado de confianza, datos mínimos de contacto y declaración de conflicto de interés. |
| `contribution` | autor, tipo de aporte, entidad o distrito afectado, texto, evidencia, licencia, estado y fecha. |
| `content_revision` | entidad canónica, versión previa/nueva, origen de la modificación y revisor responsable. |
| `moderation_decision` | aporte, decisión, motivo, revisor y fecha. |

No almacenar un resumen o una conclusión sin vincularlo a al menos una evidencia.

## Comunidad y aportes externos

La comunidad debe ampliar la cobertura y detectar cambios locales; no reemplazar la responsabilidad editorial. La arquitectura debe asumir desde el inicio que futuras personas, organizaciones aliadas y agentes externos podrán aportar contenido, pero separar claramente el **aporte** del **dato publicado**.

```text
Aporte externo
  → bandeja de ingreso (no pública)
  → validación de identidad, alcance y evidencia
  → triage editorial
  → revisión / contraste con fuente primaria
  → aceptación o rechazo motivado
  → nueva versión del contenido publicado + historial
```

Reglas operativas:

- Un aporte nunca edita directamente `proposal`, `evidence`, `local_problem` ni otra entidad canónica.
- Todo aporte declara autor, organización si aplica, distrito, tipo de afirmación, fuentes, fecha y posibles conflictos de interés.
- Las evidencias deben ser URLs, documentos u observaciones verificables; una opinión sin fuente puede convertirse en una alerta, no en un hecho publicado.
- Las acusaciones, datos personales sensibles y afirmaciones de alto riesgo requieren fuentes de mayor nivel y revisión reforzada antes de cualquier publicación.
- El rechazo conserva un motivo interno; la aceptación crea una versión trazable y atribuye el origen cuando sea apropiado.
- El lanzamiento debe ser por invitación a colaboradores verificados. Un formulario público de sugerencias puede abrirse después, sin capacidad de publicación.
- Un agente automatizado externo se trata como un colaborador con identidad técnica, permisos acotados, límite de tasa, registro completo de entradas y prohibición de publicar.

Roles mínimos:

| Rol | Puede hacer | No puede hacer |
| --- | --- | --- |
| Visitante | Consultar contenido, fuentes y correcciones. | Editar o publicar. |
| Colaborador | Enviar evidencia, alertas o borradores. | Alterar contenido canónico o autoaprobarse. |
| Colaborador verificado | Aportar en distritos/temas autorizados. | Publicar sin revisión independiente. |
| Editor | Normalizar, contrastar y preparar versiones. | Aprobar su propio aporte sensible. |
| Revisor/publicador | Aprobar, rechazar y publicar según metodología. | Omitir evidencia o historial. |
| Administrador | Gestionar permisos, seguridad y auditoría. | Modificar contenido editorial sin dejar rastro. |

## Arquitectura objetivo, por etapas

La estructura final puede seguir este monorepo, pero los directorios se crean cuando su responsable y primer caso de uso estén definidos:

```text
apps/
  web/                 portal ciudadano
  admin/               revisión editorial
  contribute/          bandeja de aportes externos (invitación primero)
  api/                 API del dominio electoral
workers/
  ingestion/           descargas y adaptadores de fuentes
  documents/           PDF, OCR y normalización
  interviews/          posterior al MVP
  ai-analysis/         asistencia, nunca publicación directa
packages/
  database/            esquema y migraciones
  schemas/             contratos compartidos
  ui/                  componentes reutilizables
  methodology/         criterios públicos y reglas editoriales
  governance/          permisos, moderación y contratos de contribución
infrastructure/        despliegue, secretos, monitoreo y backups
```

Stack recomendado para el primer vertical slice:

| Capa | Decisión | Motivo |
| --- | --- | --- |
| Portal y panel | Next.js + TypeScript + Tailwind | Rutas públicas y privadas, componentes compartidos y renderizado rápido. |
| API | FastAPI | Dominio claro, importadores y procesamiento en Python. |
| Datos | PostgreSQL + PostGIS | Relaciones electorales, auditoría y consultas por territorio. |
| Archivos | S3 o Cloudflare R2 | Conservar originales y evidencias descargables. |
| Procesos diferidos | Worker/cola (Redis cuando sea necesario) | Separar ingesta y extracción de la experiencia pública. |
| Observabilidad | Logs estructurados, Sentry y métricas | Detectar caídas, cambios de fuentes y fallos de importación. |

La landing existente no necesita ser reescrita hoy. Puede servir como entrada temporal; cuando el portal esté listo, debe apuntar al selector de distrito y problema local, y compartir únicamente la identidad visual que ya existe en `LandingPage/STYLEDESIGN.MD`.

## Plan de trabajo accionable

### Esta semana: Sprint 0 — definición y primer dato real

- [ ] Elegir uno o pocos distritos piloto de Lima, los cargos cubiertos y la fecha objetivo.
- [ ] Seleccionar tres problemas locales prioritarios y las fuentes de contexto para cada uno.
- [ ] Crear una matriz de fuentes: institución, URL, tipo de dato, periodicidad, responsable y licencia/condiciones de uso.
- [ ] Validar manualmente UBIGEO, candidaturas, hojas de vida, planes y propuestas de 3 candidaturas del piloto.
- [ ] Definir la metodología pública: temas, criterios de concreción, competencia municipal, plazo, presupuesto, indicador y lenguaje de observaciones.
- [ ] Diseñar el formulario editorial de una propuesta, la ficha de problema y los permisos de revisor/publicador.
- [ ] Definir el contrato de contribución: quién puede aportar, qué evidencia se exige, conflictos de interés, estados, plazos y causas de rechazo.
- [ ] Prototipar en baja fidelidad cinco pantallas: selector, problema local, propuestas, comparador y aporte de evidencia.
- [ ] Escribir los contratos JSON y el esquema inicial antes de elegir un ORM o construir pantallas.

**Criterio de salida:** se puede registrar manualmente una candidatura completa con territorio, problema local, documentos, propuestas y evidencias de página.

### Siguiente incremento: núcleo territorial y editorial

- [ ] Crear migraciones para `territory`, `election`, `office`, `person`, `political_organization`, `candidacy`, `source_document`, `local_problem`, `proposal`, `commitment_timeline`, `evidence`, `editorial_review`, `correction`, `contributor`, `contribution`, `content_revision` y `moderation_decision`.
- [ ] Importar el catálogo UBIGEO y habilitar solamente Lima y sus distritos en la primera experiencia.
- [ ] Implementar una API de lectura por territorio y una API autenticada de edición/revisión.
- [ ] Crear un panel mínimo para cargar fuentes, asociarlas a una candidatura y aprobar publicación.
- [ ] Crear una bandeja interna de aportes; el primer formulario debe producir borradores, no contenido público.
- [ ] Añadir auditoría: quién hizo el cambio, cuándo y contra qué fuente.
- [ ] Preparar datos semilla del piloto y pruebas de integridad de las relaciones.

**Criterio de salida:** los distritos piloto pueden cargarse de forma repetible, con errores, duplicados y aportes externos visibles para el editor.

### Portal ciudadano y comparador

- [ ] Crear portada con selector de distrito y problema local, y una URL estable por territorio y tema.
- [ ] Mostrar problemas, candidaturas y propuestas con datos provenientes de la API, no de contenido estático.
- [ ] Diseñar ficha de candidatura con etiquetas claras: dato oficial, declaración, análisis editorial o pendiente de verificación.
- [ ] Mostrar cada propuesta con documento, página, fecha de consulta y criterio aplicado.
- [ ] Permitir comparar hasta tres candidaturas por ejes homogéneos, sin puntaje ganador.
- [ ] Mostrar el estado de seguimiento de los compromisos cuando existan nuevos datos públicos.
- [ ] Medir tiempo de carga móvil y accesibilidad del recorrido principal.

**Criterio de salida:** una persona encuentra su distrito en tres pasos o menos y compara tres candidaturas con evidencia navegable.

### Después de validar el núcleo

- [ ] Automatizar descarga e ingesta mediante adaptadores por fuente.
- [ ] Profundizar el contexto municipal: presupuesto, ejecución, obras e indicadores históricos.
- [ ] Abrir aportes por invitación a organizaciones y colaboradores verificados, con métricas de calidad y revisión independiente.
- [ ] Añadir entrevistas solo con validación de identidad, canal, fecha, minuto de evidencia y aprobación editorial.
- [ ] Usar IA exclusivamente para producir borradores revisables y registrar la evidencia que sustentó cada sugerencia.
- [ ] Añadir visualizaciones, exportación y distribución en redes después de asegurar cobertura y trazabilidad.

### Escalamiento dentro de Lima

1. **Distrito piloto:** tres problemas locales, todas las candidaturas del alcance definido y el flujo editorial completo.
2. **Grupo de distritos:** repetir el modelo con colaboradores verificados y una matriz común de temas, criterios y fuentes.
3. **Lima Metropolitana:** extender la cobertura distrito a distrito, publicando el nivel de cobertura y la última fecha de revisión de cada uno.
4. **Fuera de Lima:** solo reutilizar el modelo cuando existan responsables editoriales, fuentes y condiciones de calidad equivalentes; no expandir solo por volumen de aportes.

## Backlog priorizado

| Prioridad | Trabajo | Condición de aceptación |
| --- | --- | --- |
| P0 | UBIGEO y navegación territorial | El usuario llega a su distrito en máximo tres pasos. |
| P0 | Problemas locales y contexto base | Cada problema muestra fuentes, fecha y datos locales mínimos para comprenderlo. |
| P0 | Candidaturas y fuentes | Cada candidatura relaciona persona, cargo, elección, territorio, organización y fuente. |
| P0 | Documentos originales | Hoja de vida y plan de gobierno están disponibles con fecha de consulta. |
| P0 | Propuestas estructuradas | Cada propuesta conserva tema, texto y página/minuto de evidencia. |
| P0 | Flujo editorial | No existe publicación sin aprobación humana y queda auditoría. |
| P0 | Comparador | Hasta tres candidaturas bajo los mismos criterios; no hay ranking. |
| P0 | Aportes externos controlados | Todo aporte conserva autor, evidencia, conflicto de interés, decisión y revisión independiente. |
| P1 | Contexto municipal profundo | Presupuesto, ejecución, obras e indicadores históricos se vinculan al territorio. |
| P1 | Importadores robustos | Reintentos, detección de cambios, duplicados y alertas operativas. |
| P1 | Entrevistas | Transcripción y afirmaciones respaldadas por video y minuto exacto. |
| P1 | Seguimiento de gestión | Promesas, cumplimiento, obras, contrataciones e indicadores posteriores a la elección. |
| P2 | Extensión fuera de Lima, API pública y móvil nativo | Solo después de validar calidad, seguridad, uso y capacidad editorial. |

## Criterio de terminado para contenido electoral

Un dato o propuesta está listo para publicarse solamente si:

- [ ] Tiene una candidatura y territorio correctos.
- [ ] Tiene fuente oficial o una fuente claramente etiquetada como declaración/análisis.
- [ ] Conserva URL, fecha de consulta y archivo original cuando existe.
- [ ] La evidencia apunta a página, sección o minuto específico.
- [ ] Usa los criterios metodológicos publicados y aplicados de forma equivalente.
- [ ] Fue revisado y aprobado por una persona autorizada.
- [ ] Si provino de un aporte externo, conserva su autor, evidencia, conflicto de interés y revisión independiente.
- [ ] El historial permite corregirlo sin borrar la versión previa.
- [ ] Se visualiza correctamente en móvil y no induce una recomendación de voto.

## Riesgos que deben atenderse desde el diseño

| Riesgo | Acción preventiva |
| --- | --- |
| Datos oficiales incompletos o cambiantes | Guardar original, URL, hash y fecha; crear adaptadores por fuente y permitir carga manual. |
| Error de atribución | No procesar entrevistas ni documentos sin validación de persona, cargo y fecha. |
| Sesgo o error de IA | Mantener `BORRADOR_IA`, exigir evidencia y bloquear publicación automática. |
| Percepción de parcialidad | Publicar metodología, aplicar criterios iguales, habilitar correcciones y conservar historial. |
| Escala nacional prematura | Cobertura por niveles y un piloto completo antes de ampliar territorios. |
| Aporte comunitario erróneo o malicioso | Ingreso como borrador, evidencia obligatoria, moderación, límites de permisos y revisión independiente. |
| Captura o conflicto de interés de un colaborador | Declaración de intereses, trazabilidad de autoría y prohibición de autoaprobar aportes. |
| Picos de tráfico | Rendimiento móvil, CDN/caché, monitoreo y pruebas de carga antes del lanzamiento. |
| Datos personales | Minimización, propósito explícito, controles de acceso y revisión legal aplicable. |

## Métricas de lanzamiento

- 100 % de candidaturas de los distritos piloto con al menos una fuente oficial vinculada.
- 100 % de propuestas publicadas con documento y página/minuto de evidencia.
- 0 publicaciones automáticas de análisis o contenido asistido por IA.
- 100 % de aportes externos aceptados o rechazados con decisión trazable.
- Página de distrito/problema inicial en menos de 3 segundos en red móvil promedio.
- Correcciones críticas atendidas en menos de 24 horas durante la campaña.

## Fuentes de datos para el contexto de Lima

No existe una fuente única que diga cuáles son “los mayores problemas” de cada distrito. La plataforma debe construir ese contexto a partir de indicadores, obras, presupuesto y documentos de planificación, mostrando siempre la fuente, periodo, cobertura y limitación.

| Necesidad | Fuente prioritaria | Qué usar | Precaución |
| --- | --- | --- | --- |
| Línea base distrital | [INEI — Sistema de Información Distrital](https://estadist.inei.gob.pe/dashboard/demografico) | Indicadores demográficos, sociales, económicos, municipales, ambientales y vitales; UBIGEO. | Muchos indicadores son estructurales o censales: mostrar año y no presentarlos como dato del mes. |
| Presupuesto y ejecución | [MEF — Consulta Amigable](https://www.mef.gob.pe/index.php/es/?Itemid=102369&id=7605&lang=es&option=com_content&view=article) | PIA, PIM, compromiso, devengado, girado, ingresos y proyectos de los gobiernos locales. | Asociar cada fila a la municipalidad/entidad correcta; “ejecución” no prueba por sí sola impacto o calidad. |
| Inversiones y obras | [MEF — seguimiento de proyectos](https://www.mef.gob.pe/index.php/es/?Itemid=102369&id=7605&lang=es&option=com_content&view=article) y [Contraloría — INFOBRAS](https://apps.contraloria.gob.pe/ciudadano/wfm_obras_mostrar_1.aspx?ID=Weifi) | Proyectos de inversión, obras, ubicación, estado, costo y entidad responsable disponibles. | Contrastar el estado de una obra con fecha de consulta; no inferir que una obra resuelve un problema sin evidencia. |
| Prioridades y diagnóstico local | PDLC, POI, presupuesto participativo, rendiciones de cuentas y portales de transparencia de cada municipalidad | Problemas priorizados, objetivos, proyectos y metas declaradas por el distrito. | Verificar vigencia: varios planes pueden estar en formulación, vencidos o usar metodologías distintas. |
| Datos propios de Lima Metropolitana | [Plataforma Nacional de Datos Abiertos — MML](https://www.datosabiertos.gob.pe/group/municipalidad-metropolitana-de-lima) | Conjuntos descargables de transporte, gestión, actividades y otros temas publicados por la MML. | La cobertura es temática y no sustituye los datos de cada municipalidad distrital. |

Para el primer piloto, escoger solo **tres problemas** cuyos indicadores existan con trazabilidad suficiente. Por ejemplo, no publicar “inseguridad es el principal problema” solo por comentarios de vecinos; publicar qué indicador o documento lo sustenta, su periodo y qué no mide.

## Cómo capturar los datos sin perder trazabilidad

La captura debe ser un pipeline de evidencia, no una importación que sobrescribe valores:

```text
Registro de fuente
  → descarga/API/exportación oficial
  → archivo original inmutable + hash + fecha de consulta
  → adaptación por fuente
  → validación de columnas, montos, periodo y UBIGEO
  → observación normalizada y versionada
  → revisión editorial
  → ficha pública con fuente y limitaciones
```

Reglas técnicas iniciales:

1. Priorizar APIs y archivos CSV/XLSX/JSON oficiales; usar extracción de páginas o PDF solo cuando no exista una descarga estructurada.
2. Guardar siempre el archivo original, URL, fecha/hora de consulta, hash, licencia o condición de uso y versión del importador.
3. Normalizar el territorio por UBIGEO y la entidad ejecutora por un identificador propio; no intentar relacionar distritos por nombre libre.
4. Modelar una observación como `indicador + territorio + periodo + valor + unidad + fuente + método + fecha de consulta`; los valores nuevos crean una nueva observación, no reemplazan la anterior.
5. Separar `dato observado` de `interpretación editorial`. El primero puede actualizarse automáticamente; la segunda requiere revisión.
6. Crear un adaptador por fuente con pruebas y alertas: si cambia una columna, el importador debe fallar y enviar a revisión, nunca cargar datos silenciosamente.
7. Empezar con una actualización mensual para presupuesto y obras, y con actualización manual/versionada para documentos de planificación; ajustar la frecuencia tras validar la disponibilidad real de cada fuente.

El primer entregable de datos no debería ser una base nacional: debe ser una tabla de 10 a 20 indicadores y proyectos para un distrito piloto, cada fila con evidencia reproducible. Después se reutiliza el mismo adaptador para los demás distritos de Lima.

## Cómo empezar hoy con lo que ya existe

La única aplicación ejecutable hoy es la landing Astro. Para levantarla localmente:

```powershell
cd LandingPage
pnpm install
pnpm dev
```

No uses esa landing como sustituto de la API ni del sistema editorial. El primer trabajo de implementación recomendado es crear el contrato de datos y una carga manual de tres candidaturas, tres problemas locales y sus evidencias en un distrito piloto de Lima; con eso se puede construir una pantalla real y validar la arquitectura antes de abrir frentes de mapas, IA o automatización.

## Pendientes de decisión del equipo

Antes de crear infraestructura o automatizaciones, definir y documentar:

1. Distrito(s) piloto de Lima, problemas priorizados y alcance exacto de cargos.
2. Fuente oficial primaria para cada tipo de información y reglas de actualización.
3. Responsable editorial, rol de aprobación y protocolo de correcciones.
4. Criterios públicos para clasificar competencia, concreción, plazo, presupuesto e indicador.
5. Requisitos legales de tratamiento de datos, derecho de rectificación y conservación documental.
6. Hospedaje, presupuesto operativo y responsables de guardias durante campaña.
7. Política de contribución: admisión, verificación, conflictos de interés, moderación, sanciones y atribución.

## Fuentes a validar durante el Sprint 0

- Plataforma Electoral e INFOgob del JNE: candidaturas, hojas de vida, planes y estados.
- INEI: códigos y directorios territoriales (UBIGEO).
- MEF — Consulta Amigable: presupuesto y ejecución.
- INFOBRAS: obras y proyectos de inversión.

La disponibilidad, estructura y términos de uso de estas fuentes se deben verificar antes de automatizar integraciones. Toda consulta debe guardar su fecha, porque candidaturas, estados de inscripción y servicios pueden cambiar durante el proceso electoral.
