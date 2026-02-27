## D:  Metodologías Ágiles Aplicadas

### D1: Roles Scrum para el Equipo

#### Product Owner
**Quién:** Gerente de Datos o Director de Analítica

**Por qué:** Es quien entiende qué espera el negocio del pipeline. Necesita estar en contacto constante con usuarios finales (los que usan los reportes).

**Responsabilidades:**
- Define qué historias de usuario entran al backlog (basado en lo que pide el negocio)
- Prioriza qué se hace primero (una cosa urgente vs otra que puede esperar)
- Acepta o rechaza lo que el equipo desarrollo
- Comunica cambios de prioridad cuando el negocio cambia de plan

---

#### Scrum Master
**Quién:** Data Engineer sénior o Tech Lead del equipo

**Por qué:** Necesita conocer Scrum Y entender flujos de datos para facilitar el trabajo del equipo sin ser un obstáculo.

**Responsabilidades:**
- Facilita las reuniones diarias (standup) para que el equipo se sincronice
- Identifica si algo está bloqueado (ej: "estoy esperando acceso a la BD") y lo resuelve
- Protege al equipo de cambios imprevistos durante un Sprint
- Documenta lecciones aprendidas (qué salió bien, qué mal en cada Sprint)

---

#### Equipo de Desarrollo
**Perfiles que incluye:**
- **1-2 Data Engineers:** Construyen el pipeline, configuran herramientas, automatización
- **1-2 Data Scientists:** Diseñan validaciones, feature engineering, análisis
- **1 QA/Tester de Datos:** Prueba la calidad, da feedback de bugs
- **Total recomendado:** 4-5 personas

**Cómo trabajan:**
- Cada uno sabe un poco de todo
- Trabajan en Sprints de 2 semanas
- Estiman cuánto pueden hacer en esas 2 semanas
- Se comprometen a lograr lo estimado

---

### D2: Product Backlog Inicial (8 Historias Priorizadas)

#### Historia 1 - ALTA PRIORIDAD
**Titulo:** Implementar pipeline automático de ingesta de datos

*Como* Data Engineer, *quiero* automatizar la extracción de datos del ERP cada día a las 6 AM *para* que los datos estén frescos sin intervención manual.

**Criterios de aceptación:**
- Pipeline se ejecuta diariamente a las 6 AM sin intervención manual
- Si falla, se genera alerta en Slack en 5 minutos
- Se registra si 100% de registros fue ingestado o hubo pérdida

---

#### Historia 2 - ALTA PRIORIDAD
**Titulo:** Configurar validación de calidad de datos con Great Expectations

*Como* Product Owner, *quiero* que cada dato que ingrese sea validado *para* evitar que datos "sucios" rompan reportes.

**Criterios de aceptación:**
- Se validan tipos de datos (fechas, números, texto)
- Se rechazan registros con valores faltantes críticos
- Se genera reporte diario de cuántos registros pasaron/fallaron validación

---

#### Historia 3 - ALTA PRIORIDAD
**Titulo:** Crear dashboard de monitoreo en tiempo real

*Como* Gerente, *quiero* ver en un dashboard si el pipeline funcionó hoy, cuántos datos ingresaron, y si hay problemas *para* tomar decisiones rápido.

**Criterios de aceptación:**
- Dashboard muestra estado actual del pipeline
- Contador de registros ingestados hoy vs. ayer
- Última hora de ejecución exitosa
- Dashboard se actualiza cada 5 minutos automáticamente

---

#### Historia 4 - ALTA PRIORIDAD
**Titulo:** Anonimizar datos sensibles antes de procesar

*Como* Data Privacy Officer, *quiero* que nombres, cédulas y datos personales sean anonimizados al ingesta *para* cumplir normativas de protección de datos.

**Criterios de aceptación:**
- Nombres se reemplazan por IDs (ej: "Juan" ~ "CLIENTE_001")
- Cédulas se hashean (irreversibles)
- Mapeo PII se guarda encriptado en BD separada
- Se audita quién accede al mapeo PII

---

#### Historia 5 - MEDIA PRIORIDAD
**Titulo:** Generar reportes automáticos y enviarlos por correo

*Como* Usuario final, *quiero* recibir un email cada mañana con un resumen de ventas del día anterior *para* no tener que abrir el portal.

**Criterios de aceptación:**
- Email se envía a las 8 AM con resumen de 24 horas
- Incluye gráficos de ventas por categoría
- Si no hay datos (pipeline falló), se notifica en el email
- Usuario puede desuscribirse del email

---

#### Historia 6 - MEDIA PRIORIDAD
**Titulo:** Sistema de alertas para fallos del pipeline

*Como* On-call Engineer, *quiero* recibir alertas en PagerDuty si el pipeline falla a las 3 AM *para* poder reaccionar rápido.

**Criterios de aceptación:**
- Fallo crítico dispara alerta en Slack + PagerDuty
- Alerta incluye qué paso falló y por qué
- Sistema intenta reintentar automáticamente
- Si reintento falla, se escala a manager en 30 minutos


---

#### Historia 7 - MEDIA PRIORIDAD
**Titulo:** Implementar versionamiento de datos con DVC

*Como* Data Scientist, *quiero* poder recuperar datos de hace 3 meses *para* reproducir un modelo que entrenamos antes.

**Criterios de aceptación:**
- DVC está configurado y sincronizado con GitHub
- Se puede hacer `dvc checkout v1.0` para datos de hace 3 meses
- Existe un registro (log) de cuándo cambió cada versión de datos


---

#### Historia 8 - BAJA PRIORIDAD
**Titulo:** Documentar procedimientos operacionales

*Como* Nuevo miembro del equipo, *quiero* tener un manual de cómo funciona todo *para* no tener que preguntar cada vez que algo falla.

**Criterios de aceptación:**
- Existe documento "Cómo responder si el pipeline falla"
- Existe documento "Cómo agregar una nueva fuente de datos"
- Existe documento "Qué significa cada alerta"
- Documentos están actualizados (máximo 1 mes de antigüedad)


---

### Resumen del Backlog

| # | Historia | Prioridad |
|---|----------|-----------|
| 1 | Ingesta automática | ALTA |
| 2 | Validación de calidad | ALTA |
| 3 | Dashboard monitoreo | ALTA |
| 4 | Anonimización PII | ALTA |
| 5 | Reportes automáticos | MEDIA |
| 6 | Alertas de fallos | MEDIA |
| 7 | Versionamiento DVC | MEDIA |
| 8 | Documentación | BAJA |


**Planificación de Sprints:**
- Sprint 1 (2 semanas): Historias 1, 2, 3 - Requisitos básicos
- Sprint 2 (2 semanas): Historia 4, 5, 6 - Seguridad y observabilidad
- Sprint 3 (2 semanas): Historias 7, 8 - Mantenibilidad + buffer



### D3: