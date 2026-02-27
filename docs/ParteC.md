## C:  Manejo de Fallos y Escalabilidad

### C1: Sistema de Notificaciones y Respuesta a Fallos (Fallo a las 3:00 AM)

#### Estrategia de Reintentos Automáticos

Cuango ocurre un fallo, la idea no es detener absolutamente todo de inmediato, en su lugar:

- **1er intento fallido:** Se reintentar inmediatamente (5 segundos de espera)
- **2do intento fallido:** Se espera 10 segundos y se reintentar
- **3er intento fallido:** Se espera 25 segundos y se reintentar
- **4to intento fallido:** Se espera 50 segundos y se reintentar

El tiempo de espera se duplica cada vez. Esto evita que el sistema esté constantemente fallando por problemas temporales (como un servicio que está recuperándose).

Máximo 4 reintentos. Si sigue fallando después de eso, se lanza una alerta.

---

#### Alertas Escalonadas según Gravedad


No todas las fallas son iguales. Depende de qué falló:

**Falla leve (datos de un cliente fallaron pero otros oksí):**
- Se registra en un log
- Se envía un mensaje en Slack al canal #data-alerts al día siguiente en resumen
- El equipo tiene hasta 24 horas para revisar

**Falla media (la transformación de datos falló pero el reporteviejo sigue funcionando):**
- Mensaje inmediato en Slack, mencionando al equipo
- Email al data engineering lead informando qué falló
- El equipo debe revisar el fallo en máximo 4 horas

**Falla crítica (el pipeline completo se detuvo, los reportes en PROD están vacíos):**
- Alerta inmediata en Slack, email Y PagerDuty
- PagerDuty lo despierta (aunque sea a las 3 AM) con una llamada
- El equipo debe actuar en menos de 30 minutos

---

#### Procedimiento de Continuación desde el Punto de Fallo (Checkpointing)

En lugar de reiniciar todo desde cero (que tomaría horas), usamos checkpointing:

**Cómo funciona:**
- Después de cada paso del pipeline, se guarda un "marcador" diciendo "llegué hasta aquí"
- Si falla en el paso 5 de 10, solo reinicia desde el paso 5, no desde el 1
- Se verifica que los datos de los pasos 1-4 son válidos, luego continúa

---

#### Mecanismo de Rollback

Si después de intentos y alertas nada funciona, hacemos un rollback (volvemos atrás):

- **Opción 1 (rápida):** Usamos la versión anterior del pipeline que estaba funcionando (guardada en Git)
  - Los usuarios ven datos de ayer en lugar de vacío
  - Mejor que nada mientras se arregla

- **Opción 2 (manual):** El on-call engineer puede revertir manualmente a una versión anterior conocida como estable
  - Toma 5-10 minutos
  - Los datos son de hace poco pero correctos

- **Tras rollback:** Se abre un ticket de urgencia para investigar qué salió mal

---

### C2: Estrategia de Escalabilidad (Multiplicar por 100 en 6 meses)

Actualmente procesamos 100K registros. En 6 meses serán 10 millones. Necesitamos un plan.

#### Three Levels de Procesamiento

**NIVEL 1: Local (Pandas en laptop/servidor pequeño)**
- Funciona hasta: **1 millón de registros (~1-2 GB)**
- Herramienta: Pandas, Python scripts
- Costo: Bajo (una máquina para todos)
- Tiempo: Corre en 5-10 minutos
- **Escenario actual:** Estamos aquí

**NIVEL 2: Cloud escalar verticalmente (Máquina más grande en Azure)**
- Funciona hasta: **100 millones de registros (~50-100 GB)**
- Herramienta: Pandas en una máquina VM grande, SQL en una BD escalada
- Costo: Medio (~$500-1000/mes)
- Tiempo: Corre en 30-60 minutos
- **Trigger:** Cuando los datos pasen de 5 millones de registros

**NIVEL 3: Distribuido (Apache Spark)**
- Funciona hasta: **Terabytes de registros**
- Herramienta: Spark en Azure o Databricks, procesa en paralelo en múltiples máquinas
- Costo: Alto (~$2000+/mes) pero muy rápido
- Tiempo: Corre en 5-15 minutos con 10-100 máquinas en paralelo
- **Trigger:** Cuando los datos pasen de 500 millones de registros

---

#### Umbrales de Volumen para Cambiar de Nivel

```
0 - 5M registros     → NIVEL 1 (Pandas local)
5M - 100M registros  → NIVEL 2 (Cloud escalado)
100M+                → NIVEL 3 (Spark distribuido)
```

El sistema monitorea automáticamente cuántos datos hay. Cuando cruzamos el umbral:
- Se notifica al equipo que es hora de cambiar de herramienta
- Los datos se exportan en el nuevo formato
- Se prueba el pipeline con ambas herramientas hasta que todo funcione
- Se cambia el "switch" en producción

---

#### Consideraciones de Costo vs Rendimiento

| Aspecto | NIVEL 1 | NIVEL 2 | NIVEL 3 |
|---------|---------|---------|---------|
| **Costo/mes** | $0-100 | $500-1000 | $2000+ |
| **Tiempo de proceso** | 5-10 min | 30-60 min | 5-15 min |
| **Complejidad** | Baja | Media | Alta |
| **Mejor para** | Desarrollo | Datos medianos | Datos masivos |
| **Mejor relación costo-beneficio** | Para pequeño volumen | Para transición | Cuando volumen es gigante |

**Estrategia de costo:**
- Hoy estamos en NIVEL 1 (casi gratis)
- En 6 meses pasamos a NIVEL 2 (~$750/mes más)
- En 1-2 años tal vez necesitemos NIVEL 3

No saltamos directamente a Spark (muy caro para datos pequeños), escalamos gradualmente.

---

#### Estrategia de Monitoreo de Escalabilidad

**Métricas que vigilamos:**

1. **Volumen de datos:**
   - ¿Cuántos registros llegan por día?
   - ¿En qué fecha cruzaremos 5 millones?

2. **Rendimiento:**
   - ¿Cuánto tarda el pipeline ahora? (baseline)
   - ¿Si se duplican los datos, cuánto tardará? (proyección)
   - Si llega a >90 minutos, es hora de escalar

3. **Recursos de máquina:**
   - CPU: ¿Está al 80%+ durante el proceso?
   - Memoria RAM: ¿Estamos usando >80% de la disponible?
   - Si ambos están altos, es hora de pasar al siguiente nivel

4. **Costo:**
   - Gastos actuales vs. presupuesto
   - ¿Es tiempo de optimizar o escalar?

**Alertas automáticas:**
- "Alerta: Pipeline tardará >90 min en 2 semanas si mantiene crecimiento actual"
- "Alerta: CPU al 85%, considera más máquinas"
- "Recomendación: Escala a NIVEL 2 cuando cruces 5M registros"

El equipo recibe notificaciones proactivas para planificar, no se sorprende en una crisis.



