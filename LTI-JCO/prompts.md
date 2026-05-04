# Prompts Iniciales - LTI Backlog de Producto

## Contexto General

Este ejercicio parte del diseño inicial de LTI, un ATS (Applicant Tracking System) para procesos de seleccion tecnica. El objetivo es pasar de un PRD basico a documentacion lista para empezar implementacion: User Stories, Backlog de Producto priorizado y tickets de trabajo.

El producto debe permitir gestionar vacantes tecnicas, candidatos, pipelines de seleccion, evaluaciones tecnicas, colaboracion entre reclutadores y hiring managers, ranking asistido por IA y analitica del funnel.

---

## Prompt 1 - Ticket: Generacion de User Stories

```
Eres un Product Manager y Business Analyst senior. Quiero que me ayudes a crear la documentacion necesaria para empezar a implementar LTI, un ATS para seleccion tecnica.

Contexto:
- LTI permite gestionar vacantes tecnicas, candidatos, pipelines de seleccion, evaluaciones tecnicas, colaboracion entre reclutadores y hiring managers, ranking asistido por IA y analitica del funnel.
- El objetivo del MVP es reducir el tiempo de cribado, mejorar la colaboracion y mantener trazabilidad de decisiones.

Genera User Stories usando una plantilla comun. Para cada historia incluye:
- ID
- Titulo
- Como / quiero / para
- Descripcion
- Criterios de aceptacion en formato Dado / Cuando / Entonces
- Reglas de negocio
- Dependencias
- Metricas de exito

Genera entre 6 y 8 historias. Evita duplicados y manten el foco en una primera version realista del producto.
```

---

## Prompt 2 - Ticket: Backlog priorizado

```
Con las User Stories anteriores, arma el Backlog de Producto de LTI.

Usa la metodologia RICE para priorizar:
- Reach de 1 a 3
- Impact de 1 a 3
- Confidence 0.5, 0.8 o 1
- Effort en Fibonacci: 2, 3, 5, 8, 13

Devuelve una tabla con:
- Prioridad
- ID
- Historia
- Reach
- Impact
- Confidence
- Effort
- Score RICE
- Release sugerida

Despues organiza el roadmap en MVP, MVP+ y Release 2. Justifica brevemente por que se prioriza de esa forma, teniendo en cuenta dependencias y valor de negocio.
```

---

## Prompt 3 - Ticket: Tickets tecnicos para una User Story

```
Ahora actua como Tech Lead en una reunion de planificacion.

Elige la User Story "Generar ranking de candidatos con IA" y aterrizala en tickets tecnicos implementables.

Para cada ticket incluye:
- ID
- Tipo
- Descripcion
- Alcance
- Criterios de aceptacion
- Estimacion en story points Fibonacci

Ten en cuenta:
- Backend Node/Express con OpenAPI
- Frontend React
- Persistencia del resultado para auditoria
- Privacidad de datos personales
- Integracion desacoplada con proveedor de IA
- Decision humana obligatoria, sin mover candidatos automaticamente

El ranking de IA debe ayudar a priorizar revision, pero no debe tomar decisiones automaticas sobre candidatos.
```

---

## Prompt 4 - Ticket: Revision y ajuste del entregable

```
Revisa el backlog y los tickets como si fueras Product Manager senior y Tech Lead.

Busca:
- Historias demasiado grandes o duplicadas
- Criterios de aceptacion ambiguos
- Dependencias que falten
- Riesgos de privacidad
- Automatizaciones sensibles
- Tickets que no sean implementables
- Estimaciones poco realistas

Devuelve recomendaciones concretas y una version corregida de los puntos que deban cambiar.
```

---

## Orden de Ejecucion Recomendado

1. Primero ejecutar el Prompt 1 para obtener una base de User Stories.
2. Segundo ejecutar el Prompt 2 para ordenar el Product Backlog y definir releases.
3. Tercero ejecutar el Prompt 3 para bajar una historia a tickets tecnicos.
4. Finalmente ejecutar el Prompt 4 para revisar y ajustar el resultado.

## Notas

- El prompt que mejor resultado dio fue el Prompt 3, porque no solo pedia tickets de trabajo, sino que daba contexto tecnico y restricciones importantes.
- RICE fue util para justificar la priorizacion sin quedarse solo en intuicion.
- Despues de revisar las respuestas, ajuste manualmente dependencias, releases y criterios para que el resultado quedara mas realista.
