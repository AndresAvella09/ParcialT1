## A: Análisis y Diseño

### A1:
- Shadow IT: Improvisación al momento de solucionar problemas, sin ninguna organización o proceso organizado.
- Falta de apoyo organizacional: Falta de comunicación entre las distintas áreas de la empresa.
- Procesos obsoletos: No hay automatización en los procesos de ingesta, transformación, análisis y despliegue de datos (Ciclo de vida de los datos manual)
- Riesgo de tener un DataSwamp: El manejo de datos sin centralizar o en un único repositorio (Data Lake local), da la posibilidad que al aumentar el volumen de datos, se haga muy dificil los procesos de consulta y obtención de datos del servidor que maneja los datos.

### A2: Data Pipeline Propuesto

#### Descripción General del Pipeline

Se propone un flujo de datos centralizado y automatizado que organiza la información desde múltiples fuentes, la procesa siguiendo reglas claras, realiza validaciones en cada paso, y la entrega en formatos útiles para los usuarios finales.

#### Componentes del Pipeline:

##### Fuentes de Datos (Ingesta):
- Base de datos transaccional de ventas (ERP actual)
- Archivos CSV de datos históricos y reportes manuales (Shadow IT)

##### Etapas de Procesamiento (con validaciones integradas):
1. Extracción y Limpieza: Se reciben los datos de las fuentes, se revisa que estén completos y sin errores obvios (datos vacíos, formatos incorrectos). Se detienen los datos problemáticos para revisar.
2. Transformación y Estandarización: Se unifican los datos de diferentes orígenes a un formato común. Se verifican que los valores tengan sentido (por ejemplo, que las fechas sean válidas y los montos sean positivos).
3. Enriquecimiento: Se combinan datos de diferentes fuentes para crear información más completa. Se valida que las combinaciones sean correctas y coherentes.
4. Agregación y Análisis: Se calculan resúmenes, totales y métricas útiles. Se verifica que los cálculos sean correctos y que los resultados sean realistas.

##### Destinos (Salida):
- Almacén de datos centralizado (Data Warehouse) para reportes y análisis gerencial
- Base de datos operativa optimizada para aplicaciones y consultas rápidas del dia a dia

##### Orquestación y Monitoreo:
- Un coordinador automático que ejecuta el pipeline en horarios predefinidos o ante cambios en los datos
- Panel de control que notifica si hay errores, retrasos o problemas en cualquier etapa
- Registros detallados de qué pasó en cada paso para poder investigar problemas

#### Ventajas de esta propuesta (Centrado en los problemas identificados):
- Elimina la improvisación (Shadow IT) con procesos consistentes
- Centraliza los datos en un lugar único y bien organizado
- Automatiza todo el proceso, reduciendo errores manuales
- Incluye controles de calidad en cada etapa para evitar problemas
- Permite monitoreo continuo para reaccionar rápido ante problemas

### A3 Pruebas de calidad de datos.


#### Primera Prueba

Control de tipos de datos correctos, fechas, montos, divisas y detección de datos faltantes

- Condición que verifica:
    - Calidad de los datos.
- Capa en la que se ejecuta
    - Se ejecuta en la primera capa, durante la ingesta para comprobar que los datos que resivimos están completos con la información mímina necesaria.
- Herramienta
    - Great Expectations: Valida automáticamente que los datos cumplan con reglas predefinidas (tipos de datos, rangos, valores permitidos, ausencia de nulos críticos)
    - Scripts de validación en Python con Pandas: Verifica que cada columna tenga el tipo correcto, que las fechas sean válidas, que los montos sean números positivos, etc.
- Acción automática en caso de fallo
    - Registrar los registros problemáticos en una tabla de "cuarentena" para revisión manual
    - Enviar alerta por correo al equipo de datos indicando cuántos registros fallaron y por qué
    - Detener el pipeline y no pasar datos inválidos a las siguientes etapas
    - Generar reporte diario con estadísticas de errores encontrados

#### Segunda Prueba

Coherencia y unicidad de los datos, información coherente con las necesidades planteadas y normas de negocio.

- Condición que verifica
    - Datos con sentido para su implmentación en el negocio.
- Capa en la que se ejecuta
    - Se ejcuta en la segunda capa, durante la transformación y estandarización, para comprobar que no haya problemas de fechas imposibles, duraciones de créditos negativas o discrepancias en la entrada de montos (Como utilizar puntos y comas indistintos para milésimas y desimáles)
- Herramienta
    - SQL con constraints de negocio: Verifica que fechas de fin sean posteriores a fechas de inicio, que montos cumplan ciertas reglas (por ejemplo, créditos no pueden ser negativos)
    - Pandas DataFrames con reglas de validación: Comprueba lógica empresarial como "si es tipo cliente VIP, el monto mínimo debe ser X" o "duraciones de crédito deben estar entre 6 y 60 meses"
    - Detección de duplicados: Identifica registros repetidos o IDs duplicados que no deberían existir
- Acción automática en caso de fallo
    - Marcar registros problemáticos para revisión y separar en tabla de excepciones
    - Enviar notificación al equipo de negocio señalando qué reglas fallaron
    - Pausar la transformación de esos datos específicos hasta que se valide manualmente
    - Crear un registro de auditoría con el ID del registro, el error detectado y la regla que incumplió

#### Tercera Prueba

Comprobación del Feature Engineering diseñado e implementado, para que los datos creados, sean de utilidad y den no solo, capacidad de predicción, sino también que den valor al negocio (Análisis previo).

- Condición que verifica
    - Coherencia tanto de los datos extraidos y procesados, como del análisis hecho durante la ingeniería de características para el enriquecimiento de la información de acceso.
- Capa en la que se ejecuta
    - Se ejecuta en la tercera capa, y verifica correlaciones entre las nuevas variables, comportamiento dentro del proceso de datos y dimensiones de análisis nuevas para su análisis (Posibles componentes principales nuevos dentro de un clústering)
- Herramienta
    - Python con librerías estadísticas (SciPy, Scikit-learn): Calcula correlaciones entre variables nuevas y existentes para detectar multicolinealidad o relaciones inesperadas
    - Pandas Profiling: Genera perfiles automáticos de los datos enriquecidos mostrando distribuciones, valores faltantes, correlaciones y anomalías
    - Análisis de varianza: Verifica que las nuevas características contribuyan significativamente a explicar la variabilidad en los datos
- Acción automática en caso de fallo
    - Enviar alerta si una variable nueva tiene correlación sospechosa (muy alta o cero) con otras variables
    - Guardar un reporte de características que no aportan valor para revisión y posible eliminación
    - Detener la salida de ciertos campos enriquecidos si no pasan la prueba de calidad estadística
    - Crear un log comparativo antes/después del enriquecimiento para que el equipo de análisis revise si la transformación fue útil
