## B:  Implementación Conceptual de CI/CD

### B1: Pipeline CI (GitHub Actions)
[Completado en el archivo yamlParcial.yaml]

### B2: Estrategia de Versionamiento de Datos

#### ¿Qué tooling usaría y por qué?

**Tooling principal: DVC (Data Version Control)**

Usaríamos DVC combinado con Git porque:
- DVC permite versionar archivos grandes de datos (cosa que Git no hace bien, se pone lento)
- Funciona como Git pero para datos: se pueden hacer "commits" de datos y volver a versiones anteriores
- Se integra naturalmente con GitHub y el pipeline CI/CD ya existente
- Es gratis y fácil de usar sin necesidad de infraestructura complicada
- Permite rastrear exactamente qué datos se usaron para entrenar cada modelo

#### ¿Cómo manejaría datos sensibles (PII)?

**Estrategia de Anonimización:**

1. **En la fuente:** Cuando llegan los datos de ventas/clientes, aplicamos un proceso automático que:
   - Reemplaza nombres reales por IDs anonimizados (ej: "Juan Pérez" ~ "CLIENTE_00145")
   - Reemplaza números de identificación por hashes seguros (ej: cedula "1234567890" ~ "hash_a3f2b1c9")
   - Mantiene un mapeo seguro en un archivo separado, encriptado y con acceso restringido (solo para auditoría)

2. **Datos que se versionan en DVC:** Solo la versión anonimizada
   - Los desarrolladores y el pipeline ven "CLIENTE_00145" no nombres reales
   - No hay riesgo de filtración accidental en GitHub o logs
   - El modelo se entrena con datos seguros

3. **Mapeo de anonimización:**
   - Se almacena en una base de datos separada, encriptada, con acceso restringido
   - Se auditan todos los accesos (quién consultó qué, cuándo)
   - Código y datos nunca viajan juntos


#### ¿Cómo garantizaría reproducibilidad de un modelo entrenado hace 3 meses?

**Sistema de reproducibilidad completo:**

1. **Versionamiento de datos:** Con DVC sabes exactamente qué versión de datos se usó
   ```
   data/v1.0.csv → hash: abc123def456
   data/v1.1.csv → hash: xyz789uvw012
   ```

2. **Versionamiento del código:** Con Git se sabe exactamente qué código se ejecutó
   ```
   Commit: a1b2c3d4 (3 meses atrás)
   - src/model_training.py
   - src/feature_engineering.py
   ```

3. **Registro de hiperparámetros:** Guardamos un archivo de configuración con cada entrenamiento
   ```json
   {
     "date": "2025-11-27",
     "python_version": "3.8",
     "data_version": "v1.0",
     "data_hash": "abc123def456",
     "code_commit": "a1b2c3d4",
     "hyperparameters": {
       "learning_rate": 0.001,
       "batch_size": 32,
       "epochs": 100
     },
     "dependencies": {
       "scikit-learn": "0.24.2",
       "pandas": "1.2.4"
     }
   }
   ```

4. **Reconstruir el modelo de hace 3 meses sería así:**
   ```bash
   # 1. Recuperar código de hace 3 meses
   git checkout a1b2c3d4
   
   # 2. Recuperar datos de hace 3 meses
   dvc checkout v1.0
   
   # 3. Instalar las mismas dependencias de hace 3 meses
   pip install scikit-learn==0.24.2 pandas==1.2.4
   
   # 4. Entrenar con los mismos hiperparámetros
   python src/model_training.py --config configs/training_2025-11-27.json
   
   # Resultado: modelo idéntico al de hace 3 meses
   ```

5. **Experimentación auditada:** Cada persona que entrena un modelo genera un registro:
   - Quién entrenó
   - Cuándo
   - Con qué datos/código
   - Qué resultados consiguió
   
   Esto documenta toda la línea de investigación y permite explicar por qué el modelo de ahora es diferente.


### B3: Entornos (DEV, STAGING, PROD)

#### Development
**Tipo y volumen de datos:**
- Datos de prueba sintetizados (datos ficticios que simulan el comportamiento real)
- Volumen pequeño: 10,000 registros aproximadamente
- Son datos "limpios" para facilitar la búsqueda de bugs sin ruido

**Quién tiene acceso:**
- Desarrolladores del equipo de datos
- Lead técnico
- Máximo 5-10 personas en paralelo sin restricciones

**Cómo se despliega el código:**
- Cada vez que un desarrollador hace un "push" a una rama nueva, el pipeline CI se ejecuta automáticamente
- Si pasan todas las pruebas, el código se despliega automáticamente en DEV
- Si hay errores, se notifica al desarrollador en la PR para que arregle antes de fusionar

**Qué pruebas antes de promover a STAGING:**
- Code linting (flake8, pylint)
- Unit tests (pytest)
- Great Expectations (calidad de datos)
- Esquema de datos válido
- Validación manual: el desarrollador revisa que el modelo haga lo que se espera

---

#### Staging
**Tipo y volumen de datos:**
- Datos anonimizados del mes anterior (reales pero desensibilizados)
- Volumen medio: 100,000 registros aproximadamente
- Mantiene la distribución y patrones reales para pruebas más confiables

**Quién tiene acceso:**
- Equipo de datos completo (data scientists, data engineers)
- Product managers
- QA testers
- Máximo 15-20 personas

**Cómo se despliega el código:**
- Solo se despliega cuando hay un "merge" a la rama main (después de revisión de código)
- El despliegue es manual pero validado automáticamente
- Si todo pasó en DEV, se promociona con confianza pero con proceso de aprobación

**Qué pruebas antes de promover a PROD:**
- Todas las del DEV
- Pruebas de carga (¿el modelo responde rápido con más datos?)
- Pruebas de integración (¿funciona bien con otros sistemas?)
- Validación de negocio: product managers revisan que los resultados tengan sentido
- Reporte de comparación: comparar si los resultados de STAGING son mejores que la versión actual en PROD

---

#### Production
**Tipo y volumen de datos:**
- Datos reales anonimizados, todo el historial disponible
- Volumen alto: millones de registros
- Es lo que los usuarios ven

**Quién tiene acceso:**
- Equipo de operaciones/devops (despliegue)
- Data engineers (mantenimiento)
- Gerencia (acceso de solo lectura para dashboards)
- No pueden acceder directamente los desarrolladores si algo falla

**Cómo se despliega el código:**
- Despliegue completamente manual y controlado
- Solo puede hacer despliegue la persona designada (tech lead o devops)
- Se hace en horarios con menor uso del sistema (madrugada)
- Se mantiene versión anterior "lista para revertir" en caso de problema

**Qué pruebas antes de promover a PROD:**
- TODAS las del STAGING  
- Validación de rendimiento en datos masivos (¿aguanta con millones de registros?)  
- Monitoreo de health check: verificar que los dashboards y reportes funcionen  
- Validación post-despliegue: comparar resultados de PROD con versión anterior durante 24 horas  
- Si hay anomalías, se revierte automáticamente
- Sign-off de gerencia o responsable de negocios (solo para cambios grandes)
