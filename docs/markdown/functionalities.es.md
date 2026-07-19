Revisar versión en ingles [aquí](functionalities.md).

# Funcionalidades

Este documento describe las funcionalidades accesibles para los usuarios en las distintas secciones del sistema (Captictive Page y Captictive Server), así como las páginas y módulos disponibles dentro de cada una.

![Imagen 1](/diagrams/functionalities.png)

## Captictive Page

### Cámara Legislativa (Página Completa)

**Descripción general**  
Página que muestra información estructurada sobre el poder legislativo
y los proyectos de ley en curso.

**Subsecciones**

- **Diputados (Información)**
  - Ficha de cada diputado (datos básicos, distrito, partido, etc.).
  - Relación con proyectos de ley en los que participa.

- **Senadores (Información)**
  - Información de senadores, similar al módulo de diputados.
  - Visualización de participación en proyectos de ley.

- **Ministros (Información)**
  - Información de ministros y su relación con ministerios
    y proyectos de ley.

- **Proyectos de Ley**
  - Listado de proyectos de ley.
  - Enlaces a la información de los actores involucrados
    (diputados, senadores, ministros).

### Plan de Gobierno (Análisis y Acciones)

**Descripción general**  
Módulo que permite navegar el plan de gobierno, sus acciones y
la relación con problemas identificados.

**Subsecciones**

- **Conexión con Ministerios**
  - Mapea acciones del plan de gobierno a ministerios responsables.

- **Obras Propuestas**
  - Listado de obras/proyectos concretos derivados del plan de gobierno.

- **Conexión Problemas – Plan de Gobierno**
  - Visualización de cómo cada problema identificado se enlaza
    con acciones específicas del plan.

### Problemas (Grafo de Problemas)

**Descripción general**  
Sección que muestra un grafo de problemas públicos, categorizados por región
y tipo, con capacidad de filtrado básico.

**Subsecciones**

- **Información de los Problemas (por Región)**
  - Listado y detalle de problemas por región.
  - Metadatos relevantes (categoría, impacto, estado).

- **Filtrado Básico**
  - Filtros por región, categoría, severidad, etc.
  - Opcionalmente, integración con el grafo para resaltar nodos.

---

## Captivative Server (Usuarios Premium)

### Boletines de Información (Diarios / Mensuales)

**Descripción general**  
Módulo para gestionar boletines de información que se envían a usuarios
premium con frecuencia diaria o mensual.

**Capacidades**

- Configurar periodicidad (diaria/mensual).
- Definir contenido basado en datos de Cámara Legislativa,
  Plan de Gobierno y Problemas.
- Gestionar público objetivo del boletín.

### Panel de Administración de Información

**Descripción general**  
Interfaz interna para administrar la información mostrada en
las distintas páginas del sistema.

**Capacidades**

- Alta / edición / baja de entidades (diputados, senadores, ministros,
  problemas, obras, etc.).
- Control de calidad y consistencia de los datos enviados a Captictive Page.
- Integración directa con la base de datos (Captictive DB).

### Chatbot Personalizado (vía Telegram)

**Descripción general**  
Chatbot para usuarios premium que expone las capacidades del sistema
a través de una conversación en Telegram.

**Capacidades**

- Consulta de información legislativa.
- Preguntas sobre el plan de gobierno y obras propuestas.
- Consulta de problemas por región y categoría.
- Configuración básica por usuario (preferencias de notificación, región, etc.).

---

## Captictive DB (Capa de datos)

**Descripción general**  
Base de datos central que alimenta todas las páginas y módulos anteriores.

**Responsabilidades**

- Almacenamiento de entidades legislativas (diputados, senadores, ministros).
- Almacenamiento de proyectos de ley, problemas, planes de gobierno
  y obras propuestas.
- Disponibilizar datos tanto para Captictive Page como para Captaptive Server.
