# User Stories y Backlog de Producto - LTI-JCO

## Contexto del producto

LTI es un ATS orientado a equipos de seleccion tecnica. Su propuesta de valor es reducir el tiempo de contratacion y mejorar la calidad de las decisiones mediante un flujo colaborativo entre RRHH y managers tecnicos, evaluaciones tecnicas integradas, analisis asistido por IA y trazabilidad completa del proceso.

El backlog parte de un PRD basico con estas capacidades clave:

- Gestion de vacantes y procesos de seleccion.
- Captura, normalizacion y seguimiento de candidatos.
- Matching asistido por IA entre candidatos y requisitos de la vacante.
- Evaluaciones tecnicas integradas en el flujo de seleccion.
- Colaboracion entre reclutadores, hiring managers y evaluadores.
- Comunicaciones y notificaciones a candidatos.
- Reporting operativo y analitico del funnel de seleccion.

## Plantilla utilizada para las User Stories

Cada historia sigue la misma estructura:

- **ID**
- **Titulo**
- **Rol**
- **Necesidad**
- **Beneficio**
- **Descripcion**
- **Criterios de aceptacion**
- **Reglas de negocio**
- **Dependencias**
- **Metricas de exito**

## User Stories

### US-01 - Crear y publicar vacantes tecnicas

**Como** reclutador  
**quiero** crear una vacante tecnica con requisitos, seniority, skills y etapas del proceso  
**para** iniciar procesos de seleccion consistentes y comparables.

**Descripcion**  
El sistema debe permitir crear una vacante con informacion estructurada: titulo, descripcion, modalidad, ubicacion, rango salarial opcional, skills obligatorias, skills deseables, seniority, equipo solicitante, hiring manager, etapas del pipeline y criterios de evaluacion.

**Criterios de aceptacion**

- Dado que soy reclutador, cuando creo una vacante con los campos obligatorios, entonces la vacante queda guardada en estado borrador.
- Dado que la vacante esta en borrador, cuando completo requisitos minimos y etapas del pipeline, entonces puedo publicarla.
- Dado que intento publicar una vacante sin skills obligatorias o hiring manager, cuando confirmo la publicacion, entonces el sistema bloquea la accion e informa los campos pendientes.
- Dado que la vacante esta publicada, cuando consulto su detalle, entonces veo requisitos, pipeline, candidatos asociados y estado del proceso.

**Reglas de negocio**

- Toda vacante debe tener al menos un hiring manager.
- Toda vacante debe tener al menos una skill obligatoria.
- Solo usuarios con rol Reclutador o Admin RRHH pueden publicar vacantes.

**Dependencias**  
Modelo de usuarios, roles, equipos y catalogo de skills.

**Metricas de exito**

- Tiempo medio de creacion de vacante inferior a 10 minutos.
- Menos del 5% de vacantes publicadas con datos incompletos detectados posteriormente.

### US-02 - Registrar candidatos y asociarlos a una vacante

**Como** reclutador  
**quiero** registrar candidatos y asociarlos a una o varias vacantes  
**para** gestionar su avance dentro del pipeline de seleccion.

**Descripcion**  
El sistema debe permitir crear candidatos manualmente o importarlos desde un CV. Cada candidato debe poder asociarse a una vacante, mantener su estado dentro del pipeline y conservar un historial de interacciones.

**Criterios de aceptacion**

- Dado que soy reclutador, cuando registro un candidato con nombre, email y CV, entonces queda disponible en la base de candidatos.
- Dado que existe una vacante publicada, cuando asocio un candidato a esa vacante, entonces se crea una candidatura con estado inicial "Nuevo".
- Dado que el candidato ya existe por email, cuando intento registrarlo de nuevo, entonces el sistema evita duplicados y me permite asociarlo a una nueva vacante.
- Dado que consulto una candidatura, cuando reviso su ficha, entonces veo CV, datos de contacto, vacantes asociadas, etapa actual e historial.

**Reglas de negocio**

- El email es el identificador principal para detectar duplicados.
- Un candidato puede estar asociado a varias vacantes.
- Los cambios de etapa deben quedar auditados.

**Dependencias**  
US-01, almacenamiento de documentos y modelo de pipeline.

**Metricas de exito**

- Reduccion de duplicados de candidatos por debajo del 2%.
- Tiempo de registro manual inferior a 3 minutos.

### US-03 - Generar ranking de candidatos con IA

**Como** reclutador  
**quiero** obtener un ranking de candidatos segun su ajuste con una vacante  
**para** priorizar revisiones sin perder trazabilidad ni criterio humano.

**Descripcion**  
El sistema debe analizar CV, skills, experiencia, seniority y requisitos de la vacante para proponer un score de ajuste. El ranking debe explicar los motivos del score, diferenciar skills obligatorias y deseables, y permitir que el reclutador ajuste la decision final.

**Criterios de aceptacion**

- Dado que una vacante tiene candidatos asociados, cuando solicito el ranking, entonces el sistema calcula un score de ajuste para cada candidatura.
- Dado que visualizo el ranking, cuando reviso un candidato, entonces veo fortalezas, gaps y evidencias extraidas del CV.
- Dado que el sistema no encuentra evidencia suficiente para una skill obligatoria, cuando genera el resultado, entonces marca el gap como explicito.
- Dado que soy reclutador, cuando cambio manualmente la prioridad de un candidato, entonces el sistema guarda mi decision y el motivo.

**Reglas de negocio**

- El score de IA no debe mover candidatos automaticamente entre etapas.
- La explicacion del ranking debe ser visible para auditar la decision.
- Los datos personales deben tratarse bajo principios de minimizacion y trazabilidad.

**Dependencias**  
US-01, US-02, motor de extraccion de CV y catalogo de skills.

**Metricas de exito**

- Reduccion del tiempo de cribado inicial en al menos 30%.
- Al menos 80% de rankings revisados con explicacion considerada util por el reclutador.

### US-04 - Configurar evaluaciones tecnicas

**Como** hiring manager  
**quiero** configurar una evaluacion tecnica para una vacante  
**para** medir de forma objetiva las competencias clave del candidato.

**Descripcion**  
El sistema debe permitir seleccionar o crear pruebas tecnicas asociadas a una vacante: cuestionarios, ejercicios de codigo, entrevistas tecnicas o pruebas practicas. Cada evaluacion debe incluir criterios de correccion, peso relativo y responsables.

**Criterios de aceptacion**

- Dado que soy hiring manager, cuando configuro una evaluacion, entonces puedo seleccionar tipo, duracion, criterios y evaluadores.
- Dado que una vacante tiene una evaluacion activa, cuando un candidato llega a la etapa tecnica, entonces el sistema propone enviar la evaluacion correspondiente.
- Dado que una evaluacion tiene criterios incompletos, cuando intento activarla, entonces el sistema solicita completar criterios y responsable.
- Dado que finaliza una evaluacion, cuando consulto el resultado, entonces veo puntuacion, comentarios y recomendacion tecnica.

**Reglas de negocio**

- Cada evaluacion debe tener al menos un evaluador responsable.
- Los criterios de evaluacion deben estar definidos antes de enviar la prueba.
- El candidato debe recibir instrucciones claras y fecha limite.

**Dependencias**  
US-01, US-02, servicio de notificaciones y modulo de evaluaciones.

**Metricas de exito**

- 90% de evaluaciones enviadas con criterios completos.
- Reduccion de inconsistencias entre evaluadores en revisiones tecnicas.

### US-05 - Colaborar en la decision de candidatura

**Como** hiring manager  
**quiero** comentar, puntuar y revisar candidatos junto al equipo de seleccion  
**para** tomar decisiones de avance o descarte con informacion compartida.

**Descripcion**  
La ficha de candidatura debe permitir comentarios internos, menciones, valoraciones por etapa, adjuntos relevantes y decision recomendada. El sistema debe mantener historial de decisiones para auditoria.

**Criterios de aceptacion**

- Dado que soy miembro autorizado del proceso, cuando abro una candidatura, entonces puedo ver comentarios internos y evaluaciones.
- Dado que dejo un comentario con una mencion, cuando lo guardo, entonces el usuario mencionado recibe una notificacion.
- Dado que se toma una decision de avance o descarte, cuando se confirma, entonces el sistema registra autor, fecha, etapa y motivo.
- Dado que no participo en la vacante, cuando intento acceder a comentarios internos, entonces el sistema deniega el acceso.

**Reglas de negocio**

- Los candidatos no pueden ver comentarios internos.
- Toda decision de descarte debe incluir motivo.
- La trazabilidad de cambios no puede editarse manualmente.

**Dependencias**  
US-01, US-02, modelo de permisos y notificaciones.

**Metricas de exito**

- Reduccion del tiempo de decision entre etapas en 20%.
- 100% de descartes con motivo registrado.

### US-06 - Comunicar cambios de estado al candidato

**Como** reclutador  
**quiero** enviar comunicaciones al candidato desde el ATS  
**para** mantenerlo informado y mejorar su experiencia durante el proceso.

**Descripcion**  
El sistema debe permitir enviar emails basados en plantillas para invitaciones, cambios de etapa, solicitud de informacion, envio de evaluaciones y descartes. Debe guardar copia de cada comunicacion en el historial.

**Criterios de aceptacion**

- Dado que una candidatura cambia de etapa, cuando selecciono una plantilla, entonces el sistema prepara un mensaje con datos del candidato y vacante.
- Dado que reviso el mensaje, cuando lo envio, entonces queda registrado en el historial de la candidatura.
- Dado que falta un dato requerido por la plantilla, cuando intento enviar, entonces el sistema informa el campo pendiente.
- Dado que el candidato responde, cuando el email se sincroniza, entonces la respuesta queda asociada a la candidatura.

**Reglas de negocio**

- El envio final requiere confirmacion del reclutador.
- Toda comunicacion debe quedar historificada.
- Las plantillas deben poder personalizarse por empresa.

**Dependencias**  
US-02, integracion email y plantillas.

**Metricas de exito**

- Tiempo medio de respuesta al candidato inferior a 48 horas.
- Mejora de satisfaccion del candidato medida por encuesta post-proceso.

### US-07 - Visualizar analitica del funnel de seleccion

**Como** responsable de RRHH  
**quiero** consultar metricas del funnel de seleccion  
**para** detectar cuellos de botella y mejorar la eficiencia del proceso.

**Descripcion**  
El sistema debe ofrecer dashboards con metricas por vacante, equipo, etapa, fuente de candidatos y periodo: tiempo medio por etapa, tasa de conversion, candidatos activos, descartes por motivo y efectividad de fuentes.

**Criterios de aceptacion**

- Dado que soy responsable de RRHH, cuando accedo al dashboard, entonces veo metricas agregadas del funnel.
- Dado que aplico filtros por vacante, equipo o fecha, cuando actualizo la vista, entonces las metricas se recalculan.
- Dado que detecto una etapa con tiempo superior al objetivo, cuando reviso el detalle, entonces veo candidaturas bloqueadas y responsables.
- Dado que exporto un reporte, cuando selecciono formato CSV, entonces recibo los datos filtrados.

**Reglas de negocio**

- Las metricas deben respetar permisos por equipo y rol.
- Los datos agregados no deben exponer informacion innecesaria de candidatos.
- La exportacion debe registrar usuario, fecha y filtros.

**Dependencias**  
US-01, US-02, US-05 y modelo de eventos del pipeline.

**Metricas de exito**

- Visibilidad del 100% de vacantes activas en el dashboard.
- Reduccion de etapas bloqueadas tras dos ciclos de uso.

## Metodologia de priorizacion

Se utiliza **RICE** porque permite combinar impacto de negocio y esfuerzo de forma simple:

- **Reach**: numero relativo de usuarios/procesos afectados.
- **Impact**: impacto esperado en el objetivo del producto.
- **Confidence**: confianza en la estimacion.
- **Effort**: esfuerzo relativo en story points.

Formula: `(Reach x Impact x Confidence) / Effort`.

Escalas:

- Reach: 1 bajo, 2 medio, 3 alto.
- Impact: 1 bajo, 2 medio, 3 alto.
- Confidence: 0.5 baja, 0.8 media, 1 alta.
- Effort: Fibonacci 2, 3, 5, 8, 13.

## Product Backlog priorizado

| Prioridad | ID | Historia | Reach | Impact | Confidence | Effort | RICE | Release |
|---:|---|---|---:|---:|---:|---:|---:|---|
| 1 | US-01 | Crear y publicar vacantes tecnicas | 3 | 3 | 1.0 | 5 | 1.80 | MVP |
| 2 | US-02 | Registrar candidatos y asociarlos a una vacante | 3 | 3 | 1.0 | 5 | 1.80 | MVP |
| 3 | US-05 | Colaborar en la decision de candidatura | 3 | 2 | 0.8 | 5 | 0.96 | MVP |
| 4 | US-03 | Generar ranking de candidatos con IA | 3 | 3 | 0.8 | 8 | 0.90 | MVP+ |
| 5 | US-04 | Configurar evaluaciones tecnicas | 2 | 3 | 0.8 | 8 | 0.60 | MVP+ |
| 6 | US-06 | Comunicar cambios de estado al candidato | 2 | 2 | 0.8 | 5 | 0.64 | Release 2 |
| 7 | US-07 | Visualizar analitica del funnel de seleccion | 2 | 3 | 0.7 | 8 | 0.53 | Release 2 |

## Roadmap propuesto

### MVP - Operacion basica del ATS

Objetivo: permitir que RRHH cree vacantes, registre candidatos y colabore con managers en decisiones basicas.

- US-01 Crear y publicar vacantes tecnicas.
- US-02 Registrar candidatos y asociarlos a una vacante.
- US-05 Colaborar en la decision de candidatura.

### MVP+ - Diferenciacion tecnica

Objetivo: incorporar capacidades diferenciales para procesos tecnicos.

- US-03 Generar ranking de candidatos con IA.
- US-04 Configurar evaluaciones tecnicas.

### Release 2 - Experiencia y gestion

Objetivo: mejorar experiencia del candidato y visibilidad de gestion.

- US-06 Comunicar cambios de estado al candidato.
- US-07 Visualizar analitica del funnel de seleccion.

## User Story seleccionada para tickets de trabajo

Se selecciona **US-03 - Generar ranking de candidatos con IA**, porque aporta diferenciacion clara frente a un ATS tradicional y conecta varias piezas del PRD: vacantes, candidatos, skills, CV y decision humana auditada.

## Tickets de trabajo para US-03

### TCK-01 - Definir contrato de datos para el ranking

**Tipo**: Backend / Analisis tecnico  
**Descripcion**: Definir el modelo de entrada y salida del ranking de candidatos.

**Alcance**

- Crear estructura `RankingRequest` con `jobId`, lista de `candidateApplicationIds` y configuracion opcional.
- Crear estructura `RankingResult` con `candidateApplicationId`, `score`, `strengths`, `gaps`, `evidence`, `modelVersion` y `generatedAt`.
- Definir errores esperados: vacante inexistente, candidatura inexistente, permisos insuficientes, CV no procesado.

**Criterios de aceptacion**

- El contrato queda documentado en OpenAPI.
- La salida permite explicar el score sin exponer razonamiento interno del modelo.
- Los campos obligatorios y opcionales estan definidos.

**Estimacion**: 3 story points.

### TCK-02 - Implementar endpoint de generacion de ranking

**Tipo**: Backend  
**Descripcion**: Crear endpoint para solicitar el ranking de candidatos de una vacante.

**Alcance**

- Crear `POST /jobs/{jobId}/candidate-ranking`.
- Validar permisos de reclutador o hiring manager asociado.
- Recuperar requisitos de la vacante y datos normalizados de candidatos.
- Persistir resultado del ranking para auditoria y consulta posterior.

**Criterios de aceptacion**

- El endpoint devuelve ranking ordenado por score descendente.
- Si una candidatura no tiene CV procesado, se devuelve advertencia controlada.
- El resultado queda persistido con version del motor utilizado.
- Hay tests unitarios para validaciones principales.

**Estimacion**: 5 story points.

### TCK-03 - Integrar servicio de analisis IA

**Tipo**: Backend / Integracion IA  
**Descripcion**: Encapsular la llamada al proveedor de IA para evaluar ajuste entre vacante y candidato.

**Alcance**

- Crear interfaz `CandidateFitAnalyzer`.
- Implementar adaptador inicial para proveedor LLM.
- Normalizar prompt de sistema y prompt de usuario.
- Forzar salida JSON validable.
- Incluir control de errores y timeouts.

**Criterios de aceptacion**

- La integracion puede sustituirse por otro proveedor sin cambiar el endpoint.
- La respuesta se valida antes de persistir.
- Si falla el proveedor, el sistema devuelve error controlado y no guarda resultados parciales corruptos.
- Los logs no incluyen datos sensibles completos del CV.

**Estimacion**: 8 story points.

### TCK-04 - Construir explicacion del score

**Tipo**: Backend / Producto  
**Descripcion**: Transformar el resultado tecnico del analisis en una explicacion comprensible para reclutadores.

**Alcance**

- Separar fortalezas, gaps y evidencias.
- Distinguir skills obligatorias y deseables.
- Incluir nivel de confianza por candidato.
- Limitar longitud de explicaciones para interfaz.

**Criterios de aceptacion**

- Cada candidato tiene al menos una fortaleza o un gap cuando hay datos suficientes.
- Los gaps de skills obligatorias se resaltan explicitamente.
- La explicacion no inventa informacion ausente en el CV.

**Estimacion**: 5 story points.

### TCK-05 - Crear vista de ranking en la ficha de vacante

**Tipo**: Frontend  
**Descripcion**: Mostrar ranking de candidatos en la vacante con score, explicacion y acciones.

**Alcance**

- Tabla ordenada por score.
- Filtros por etapa, score minimo y gaps criticos.
- Panel lateral con evidencias del candidato.
- Accion para marcar revision humana y modificar prioridad.

**Criterios de aceptacion**

- El usuario puede lanzar ranking desde la vacante.
- El ranking muestra score, fortalezas, gaps y fecha de generacion.
- El usuario puede registrar una decision manual con motivo.
- La vista contempla estados loading, error y sin resultados.

**Estimacion**: 8 story points.

### TCK-06 - Auditar cambios manuales de prioridad

**Tipo**: Backend / Seguridad  
**Descripcion**: Registrar cambios humanos sobre la prioridad sugerida por IA.

**Alcance**

- Crear evento `CandidateRankingOverridden`.
- Guardar usuario, fecha, prioridad anterior, prioridad nueva y motivo.
- Exponer historial en endpoint de candidatura.

**Criterios de aceptacion**

- No se permite modificar prioridad sin motivo.
- Cada cambio queda asociado al usuario autenticado.
- El historial se puede consultar desde la candidatura.

**Estimacion**: 3 story points.

## Estimacion global de US-03

Metodologia: Planning Poker con serie Fibonacci en story points.

| Ticket | Estimacion |
|---|---:|
| TCK-01 | 3 |
| TCK-02 | 5 |
| TCK-03 | 8 |
| TCK-04 | 5 |
| TCK-05 | 8 |
| TCK-06 | 3 |
| **Total** | **32** |

Con una velocidad orientativa de 20-24 puntos por sprint, US-03 deberia dividirse en dos sprints:

- **Sprint A**: TCK-01, TCK-02, TCK-03.
- **Sprint B**: TCK-04, TCK-05, TCK-06.

## Riesgos y mitigaciones

- **Riesgo: sesgos o explicaciones poco fiables de IA.** Mitigacion: score no vinculante, decision humana obligatoria, evidencias visibles y auditoria.
- **Riesgo: exposicion de datos personales en logs o prompts.** Mitigacion: minimizacion de datos, logs anonimizados y control de acceso.
- **Riesgo: resultados inconsistentes entre ejecuciones.** Mitigacion: versionado del motor, persistencia de resultados y parametros de generacion controlados.
- **Riesgo: dependencia fuerte de un proveedor IA.** Mitigacion: interfaz `CandidateFitAnalyzer` y adaptadores intercambiables.

## Conclusiones

El backlog prioriza primero las capacidades fundacionales del ATS: vacantes, candidatos y colaboracion. Despues incorpora la diferenciacion del producto mediante IA y evaluaciones tecnicas. La historia US-03 se descompone en tickets porque concentra incertidumbre tecnica, riesgos de privacidad y experiencia de usuario; dividirla permite entregar valor de forma incremental sin automatizar decisiones sensibles.
