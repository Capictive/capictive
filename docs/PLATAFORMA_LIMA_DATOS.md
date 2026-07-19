# Capictive Lima: contexto distrital, presupuesto y obras

## Propósito

Definir cómo la plataforma transforma información pública en contexto útil para comparar propuestas municipales en Lima. Este documento cubre tres capas: problemas distritales, presupuesto municipal y obras/inversiones públicas.

No es un sistema de recomendación de voto ni un ranking de distritos o candidaturas. Su función es mostrar evidencia verificable para que una persona pueda entender:

1. Qué brecha o problema está documentado en su distrito.
2. Qué recursos y acciones públicas ya existen o están planificados.
3. Qué añade, modifica o deja sin explicar cada propuesta electoral.

## Principio de producto

La navegación comienza por el problema del distrito, no por el candidato.

```text
Distrito de Lima
  → problema local documentado
  → contexto: indicadores, presupuesto y obras
  → propuestas de las candidaturas
  → evidencia y seguimiento posterior
```

La plataforma no declara que un problema sea “el más importante” por una sola cifra o comentario. Cada problema visible debe tener evidencia suficiente, fecha de consulta y limitaciones explícitas.

## Estructura de una card de problema

Cada card representa un problema con evidencia, no una opinión. La información se compone desde entidades versionadas; no se escribe como texto fijo.

```text
[Problema: agua y saneamiento]

Señal principal
  X % de viviendas sin acceso a red pública.
  Fuente: INEI · Año: XXXX

Qué significa en el distrito
  Afecta aproximadamente X hogares.
  El documento de planificación local vigente reconoce esta brecha.

Capacidad y respuesta pública
  PIM relacionado: S/ X
  Devengado al DD/MM/AAAA: S/ Y (Z %)
  Obras/proyectos relacionados: N

Qué proponen las candidaturas
  Comparar propuestas sobre este problema.

Límites del dato
  El indicador es censal/administrativo y no mide [límite concreto].
```

### Campos obligatorios

| Bloque | Campos mínimos |
| --- | --- |
| Identidad | distrito, UBIGEO, tema, título y descripción breve. |
| Señal | indicador principal, valor, unidad, periodo, fuente y fecha de consulta. |
| Contexto | población/hogares afectados cuando pueda calcularse, documento local y vigencia. |
| Recursos | PIA/PIM, devengado, fecha de corte, clasificación presupuestal y entidad responsable. |
| Obras | cantidad, estado, monto, entidad, ubicación, última actualización y enlace de evidencia. |
| Propuestas | propuestas relacionadas, criterios de comparación y evidencia de cada una. |
| Transparencia | metodología, limitaciones, historial de cambios y correcciones. |

### Selección de problemas para el MVP

Un problema puede publicarse en el piloto si cumple al menos:

- una señal estadística o administrativa con fuente, territorio y periodo;
- un documento de planificación, presupuesto u obra que lo relacione con el distrito;
- una explicación editorial de qué mide y qué no mide la evidencia;
- una clasificación temática común para todas las candidaturas del distrito.

Empezar con tres problemas por distrito. No añadir un problema solo porque sea popular en redes sociales o porque una candidatura lo mencione.

## Uso de INEI

El Sistema de Información Distrital para la Gestión Pública del INEI es la fuente base para describir características demográficas, sociales, económicas, municipales, ambientales y vitales de cada distrito. Algunos indicadores son estructurales o censales, por lo que su año debe mostrarse siempre.

Fuente: [INEI — Sistema de Información Distrital para la Gestión Pública](https://estadist.inei.gob.pe/dashboard/demografico).

### Regla de presentación

No usar un dato de INEI como una conclusión automática. Usar este formato:

> “Según [fuente], en [periodo], [indicador] fue [valor]. Este indicador muestra [definición]; no mide [limitación].”

Ejemplos de señales por tema:

| Tema | Señales posibles | Advertencia |
| --- | --- | --- |
| Agua y saneamiento | acceso a red pública, tipo de abastecimiento, viviendas afectadas. | Un dato censal describe una base histórica; no confirma interrupciones actuales del servicio. |
| Vivienda y vulnerabilidad | hacinamiento, material de vivienda, acceso a servicios. | No atribuir causalidad a la municipalidad sin evidencia adicional. |
| Espacio público y ambiente | indicadores ambientales, áreas, servicios y documentos municipales disponibles. | La cobertura puede variar entre distritos; mostrar la ausencia de datos. |
| Seguridad | indicadores oficiales disponibles y prioridad documentada en el distrito. | No usar denuncias aisladas, percepciones sin fuente ni contenido de redes como hechos. |
| Movilidad | infraestructura, población, viajes y documentos de planificación disponibles. | Distinguir competencia distrital, metropolitana y nacional. |

## Presupuesto municipal

### Valores que se muestran

| Valor | Uso en la plataforma | Regla editorial |
| --- | --- | --- |
| PIA | Explica el presupuesto inicial aprobado para el año. | Mostrarlo como referencia histórica/inicial. |
| PIM | Muestra el presupuesto vigente luego de modificaciones. | Es el valor principal para hablar del presupuesto actual. |
| Devengado | Mide el gasto reconocido a una fecha. | Calcular `devengado / PIM` y etiquetar la fecha de corte. |
| Girado | Muestra pagos realizados. | Es complementario; no reemplaza la ejecución por devengado. |
| Inversión/proyectos | Ubica recursos asociados a inversiones específicas. | Separar inversión de gasto corriente y describir el filtro aplicado. |

Fuente: [MEF — Consulta Amigable](https://www.mef.gob.pe/index.php/es/?Itemid=102369&id=7605&lang=es&option=com_content&view=article).

### Card de capacidad presupuestal

```text
Capacidad presupuestal relacionada

PIM relacionado: S/ X
Devengado al DD/MM/AAAA: S/ Y (Z %)
Inversión/proyectos relacionados: S/ N
Tendencia: comparación de los últimos tres años, cuando exista

Método: filtros presupuestales y entidad usados para el cálculo.
Límite: el presupuesto relacionado no equivale a fondos libres disponibles.
```

### Reglas que evitan interpretaciones erróneas

- No presentar `PIM - devengado` como “dinero disponible”: puede estar comprometido, tener destino legal o no ser utilizable para una propuesta nueva.
- No mezclar presupuesto de la Municipalidad Metropolitana de Lima con el de una municipalidad distrital sin identificar la entidad responsable y su competencia.
- El presupuesto del siguiente año solo se publica cuando el PIA correspondiente esté aprobado y disponible; antes es una proyección, no un hecho.
- La relación entre un problema y una partida presupuestal se explica con el filtro, programa, función o proyecto usado. No se etiqueta como relación cierta si solo es una aproximación temática.

### Cómo evaluar el costo de una propuesta

Una propuesta tiene costo verificable únicamente si existe al menos una de estas evidencias:

- monto y fuente de financiamiento declarados en el plan;
- ficha de inversión, expediente técnico o proyecto asociado;
- presupuesto participativo, PIM o documento oficial que cubra explícitamente la intervención;
- obra comparable, usada solo como referencia y con sus diferencias declaradas.

Si no existe evidencia suficiente, la salida pública es:

> “Costo no especificado; no es posible validar su financiamiento con la información disponible.”

Nunca estimar el costo de una promesa a partir del presupuesto total de la municipalidad.

## Obras e inversiones

Las obras muestran la respuesta pública existente. Son contexto para la propuesta, no una prueba automática de que la brecha está resuelta.

Fuentes: [Contraloría — INFOBRAS](https://apps.contraloria.gob.pe/ciudadano/wfm_obras_mostrar_1.aspx?ID=Weifi) y módulos de proyectos de [MEF — Consulta Amigable](https://www.mef.gob.pe/index.php/es/?Itemid=102369&id=7605&lang=es&option=com_content&view=article).

### Card de obras relacionadas

```text
Obras y proyectos relacionados

3 proyectos registrados
1 en ejecución · 1 culminado · 1 paralizado

Proyecto destacado
  Nombre: [nombre oficial]
  Entidad responsable: [entidad]
  Monto: S/ X
  Estado: [estado reportado]
  Última actualización: DD/MM/AAAA
  Fuente: INFOBRAS / MEF
```

La card pública muestra un resumen y un máximo de tres obras destacadas. El detalle completo queda disponible en una lista con filtros.

### Relación entre obra y problema

Una obra puede tener relación con más de un problema. Esta relación debe revisarse editorialmente y usar una de estas etiquetas:

- `atiende directamente`;
- `complementa`;
- `relación parcial`;
- `sin relación demostrable`.

La comparación con una propuesta debe ser explícita y prudente. Por ejemplo:

> “Existe un proyecto de videovigilancia en ejecución. La propuesta plantea cámaras adicionales, pero no precisa si amplía, duplica o mantiene la inversión actual.”

## Modelo de datos propuesto

```text
Territory
  ├─ LocalProblem
  │    ├─ IndicatorObservation
  │    ├─ BudgetSnapshot
  │    ├─ PublicWork
  │    └─ ProblemEvidence
  └─ Candidacy
       └─ Proposal
            └─ ProposalProblemRelation
```

| Entidad | Finalidad |
| --- | --- |
| `local_problem` | Problema editorialmente definido para un distrito y tema. |
| `indicator_observation` | Valor de un indicador con unidad, periodo, fuente, método y fecha de consulta. |
| `budget_snapshot` | Foto presupuestal por entidad, periodo, filtro, PIA/PIM/compromiso/devengado/girado y fuente. |
| `public_work` | Obra o proyecto con identificador de origen, entidad, monto, estado, ubicación y fecha. |
| `problem_work_relation` | Vincula una obra a un problema con etiqueta y justificación editorial. |
| `problem_evidence` | Documento, fragmento y vigencia que sustenta la existencia o prioridad de un problema. |
| `proposal_problem_relation` | Relación entre propuesta electoral y problema, con evidencia y tipo de contribución. |

## Captura y actualización

```text
Registro de fuente
  → descarga/API/exportación oficial
  → archivo original inmutable + hash + fecha de consulta
  → adaptador por fuente
  → validación de columnas, montos, periodo y UBIGEO
  → observación normalizada y versionada
  → revisión editorial
  → card pública con evidencia y limitaciones
```

Reglas de implementación:

1. Priorizar API o descarga oficial en CSV/XLSX/JSON; extraer páginas o PDF solo cuando no exista una alternativa estructurada.
2. Guardar URL, archivo original, hash, fecha/hora de consulta, condiciones de uso y versión del importador.
3. Normalizar territorio por UBIGEO y entidad ejecutora por identificador propio; no relacionar solo por nombres libres.
4. Modelar una observación como `indicador + territorio + periodo + valor + unidad + fuente + método + fecha de consulta`.
5. Un valor nuevo crea una nueva observación. No se sobrescriben valores anteriores ni se elimina la evidencia previa.
6. Cada adaptador tiene pruebas. Si cambia una columna o una regla de la fuente, la carga falla y se envía a revisión.
7. Actualizar mensualmente presupuesto y obras al inicio; actualizar documentos de planificación cuando se publique una nueva versión.

## Corte vertical del MVP

El primer entregable no es la cobertura de toda Lima. Debe ser un distrito piloto con:

- tres problemas documentados;
- 10 a 20 indicadores/observaciones trazables;
- presupuesto y proyectos relacionados, con fecha de corte;
- hasta tres obras destacadas por problema;
- propuestas de las candidaturas enlazadas a cada problema;
- una ficha pública que muestre fuentes, limitaciones e historial.

Solo después de pasar revisión editorial y de datos, el mismo modelo se replica en otros distritos.
