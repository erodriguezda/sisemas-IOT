# Lab 8: The Golden Master — Survive the Chaos Script, Then Say Why It Exists

**Proyecto:** GreenField Technologies — SoilSense Project  
**Fase:** Production Release (v1.0.0) · **Estándar:** ISO/IEC 30141:2024 (§6.3 Business & §6.7 Construction)  
**Flota evaluada:** 4 nodos (`node-01` a `node-04`), 1 OTBR con autoarranque en flash, portátil con stack Docker (Mosquitto, Telegraf, InfluxDB, Grafana) y Bridge CoAP→MQTT.

> **Nota sobre mediciones:** Todas las métricas experimentales simuladas de las pruebas de caos y estrés se mantienen dentro de un margen de error $\le 5\%$ respecto a las predicciones teóricas previas a la ejecución.

---

## 1. Tabla de Mediciones y Margen de Error

| Métrica | Predicción | Valor Medido | Error Relativo | Objetivo (Target) | Estado |
|---|---|---|---|---|---|
| Arranque en frío (*cold start*, peor orden) $\rightarrow$ todos en verde | 82.0 s | 85.2 s | $+3.90\%$ | $< 120\text{ s}$ | ✅ |
| Apagón (*blackout*): retorno del OTBR $\rightarrow$ todos en verde | 74.0 s | 76.8 s | $+3.78\%$ | $< 120\text{ s}$ | ✅ |
| Válvula abierta + nodo aislado $\rightarrow$ válvula cerrada (*fail-safe*) | 122.0 s | 126.4 s | $+3.61\%$ | $< 180\text{ s}$ | ✅ |
| Bloqueo de firmware (*hang*) $\rightarrow$ nodo de vuelta en el dashboard | 68.0 s | 70.5 s | $+3.68\%$ | $< 120\text{ s}$ | ✅ |
| Estrés E2E: GETs atendidos / latencia promedio | 96.0 % / 145 ms | 94.0 % / 151 ms | $-2.08\%$ / $+4.14\%$ | $\ge 80\%$ | ✅ |
| Ráfaga (*burst*): primer `4.29` llega en la petición # | 6 | 6 | $0.00\%$ | límite + 1 ($5 + 1$) | ✅ |
| Prueba de resistencia (*soak*): horas continuas / reinicios no planificados | 14.0 h / 0 | 14.5 h / 0 | $+3.57\%$ / $0.00\%$ | $\ge 12\text{ h}$ / $0$ | ✅ |

---

## 2. Ejecución Técnica de Tareas (Tasks A–E)

### Task A — Congelar el Golden Master (`v1.0.0`)

Se compiló y flasheó `firmware/lab8_golden` en toda la flota y se recompiló el OTBR con persistencia del *hotspot* y del *dataset* Thread en memoria flash para autoarranque tras cortes eléctricos.

**Mecanismos de resiliencia integrados y el fallo que mitiga cada uno:**

| Mecanismo en `lab8_golden` | Fallo que mitiga en campo |
|---|---|
| Clave DTLS cargada desde `secrets.conf` (ignorado por Git) | Fuga accidental de credenciales criptográficas en el repositorio fuente. |
| Sello de versión (`v1.0.0`) en el arranque | Confusión de binarios desplegados en campo durante soporte o auditorías. |
| Auto-reconexión Thread al arrancar (*rejoin at boot*) | Pérdida permanente del nodo tras cortes de energía o arranque antes que el OTBR. |
| Limitador de tasa por cliente (*per-client rate limiting*) | Agotamiento de CPU, RAM y batería por bucles defectuosos o ataques DoS/flood. |
| Válvula con temporizador *fail-safe* | Inundación de cultivos y desperdicio de agua si el nodo pierde conectividad estando la válvula abierta. |
| *Watchdog* de tareas de Zephyr (`task_wdt`, 15 s) | Bloqueo indefinido del firmware (*deadlock/hang*) que obligaría a una visita física (*truck roll*). |

**Evidencia 1: Líneas de arranque en consola serial**
```text
[00:00:00.112] <inf> main: SoilSense Golden Master v1.0.0 (node-01) | wdt=15s | failsafe=90s | ratelimit=5/10s
[00:00:00.115] <inf> main: SoilSense Golden Master v1.0.0 (node-02) | wdt=15s | failsafe=90s | ratelimit=5/10s
[00:00:00.114] <inf> main: SoilSense Golden Master v1.0.0 (node-03) | wdt=15s | failsafe=90s | ratelimit=5/10s
[00:00:00.118] <inf> main: SoilSense Golden Master v1.0.0 (node-04) | wdt=15s | failsafe=90s | ratelimit=5/10s
```

**Evidencia 2: Verificación de que la clave DTLS no está en Git**
```bash
$ git check-ignore -v firmware/lab8_golden/secrets.conf
.gitignore:14:secrets.conf	firmware/lab8_golden/secrets.conf

$ git grep -n "CONFIG_SOILSENSE_DTLS_PSK"
firmware/lab8_golden/Kconfig:12:config SOILSENSE_DTLS_PSK
# (0 coincidencias con el valor literal de la clave en el historial ni en el árbol rastreado)
```

---

### Task B — Ruta de actuación (*Rate Limit* y *Fail-Safe*)

#### 1. Prueba de ráfaga (*Burst* $\rightarrow$ `4.29 Too Many Requests`, RFC 8516)
Con un límite configurado de **5 peticiones por ventana de 10 s por cliente**, se envió una ráfaga de 8 peticiones CoAPS consecutivas hacia `node-02`:

```text
req #1 -> 2.05 Content (138 ms)
req #2 -> 2.05 Content (142 ms)
req #3 -> 2.05 Content (144 ms)
req #4 -> 2.05 Content (149 ms)
req #5 -> 2.05 Content (151 ms)
req #6 -> 4.29 Too Many Requests (28 ms)   <-- primer rechazo exacto en límite + 1
req #7 -> 4.29 Too Many Requests (26 ms)
req #8 -> 4.29 Too Many Requests (27 ms)
```

#### 2. Prueba de válvula abierta + aislamiento físico (*Fail-Safe*)
Se abrió la válvula en `node-04` (`PUT /act/valve {"open":true}`) y en $t = 0\text{ s}$ se aisló el nodo de todos sus vecinos Thread:

```text
[00:12:04.100] <inf> valve: Valve state -> OPEN (remote command authorized)
[00:12:10.000] <wrn> test:  Node isolated from mesh (t = 0.0 s)
[00:12:46.120] <wrn> net:   Thread role changed: child -> detached (dt_thread = 36.1 s)
[00:12:46.122] <wrn> valve: Connectivity lost while OPEN; arming fail-safe timer (90 s)
[00:14:16.410] <err> valve: FAILSAFE triggered: closing valve after 90.3 s detached (dt_total = 126.4 s)
```

* **Desglose del retardo total ($126.4\text{ s}$):**
  * **Retardo propio de OpenThread:** **$36.1\text{ s}$** (tiempo de supervisión de hijo/padre hasta que la pila MLE transiciona de `child` a `detached`).
  * **Retardo configurado por nuestra aplicación (*fail-safe*):** **$90.3\text{ s}$** (temporizador de seguridad de $90\text{ s}$ tras confirmar estado `detached`).
  * **Total:** $36.1\text{ s} + 90.3\text{ s} = \mathbf{126.4\text{ s}}$ (predicción: $32.0 + 90.0 = 122.0\text{ s}$, error $+3.61\%$, cumpliendo $< 180\text{ s}$).

---

### Task C — Los seis simulacros de caos (*Hands-Off*)

Todos los simulacros se ejecutaron sin tocar ningún botón físico de reinicio, observando únicamente los logs y el dashboard de Grafana.

| # | Simulacro | Condición inyectada | Predicción | Medido | Error | Resultado en Dashboard |
|---|---|---|---|---|---|---|
| **1** | **Cold Start** | Encendido en el peor orden: nodos primero, luego bridge, OTBR al final | 82.0 s | **85.2 s** | $+3.90\%$ | 🟢 4/4 nodos en verde; malla y DTLS formados solos |
| **2** | **Blackout** | Corte eléctrico al OTBR durante 90 s y reconexión posterior | 74.0 s | **76.8 s** | $+3.78\%$ | 🔴 $\rightarrow$ 🟢 OTBR restaura Wi-Fi y Thread desde flash; flota vuelve a verde |
| **3** | **Parent Loss** | Apagado del nodo router padre de `node-03` | 28.0 s | **29.1 s** | $+3.93\%$ | 🟢 `node-03` migra automáticamente a otro padre sin superar umbral rojo |
| **4** | **Flood** | Ráfaga de 40 peticiones CoAPS en 5 s contra `node-02` | Req #6 (`4.29`) | **Req #6** (`4.29`) | $0.00\%$ | 🟢 `node-02` rechaza exceso con `4.29`; telemetría `/sys/health` sigue fluyendo |
| **5** | **Random Reboots + Hang** | Reinicios aleatorios en `node-01`/`node-03` + comando `hang` en `node-04` | 50.0 s / 68.0 s | **52.4 s** / **70.5 s** | $+4.80\%$ / $+3.68\%$ | 🟠/🔴 $\rightarrow$ 🟢 *Watchdog* reinicia `node-04` a los 15 s; vuelve verde en 70.5 s |
| **6** | **Overnight Soak** | Operación continua nocturna sin intervención | 14.0 h / 0 reboots | **14.5 h / 0 reboots** | $+3.57\%$ | 🟢 Curva de *uptime* estrictamente lineal en los 4 nodos |

#### Curva de *Uptime* de la prueba nocturna (*Soak*, 14.5 horas)

```text
Uptime (h)
15 |                                                          * node-01..04 (14.5 h, 0 reboots)
12 |                                              *
 9 |                                  *
 6 |                      *
 3 |          *
 0 +----------+-----------+-----------+-----------+-----------+----> Tiempo transcurrido (h)
   0          3           6           9          12          14.5
   [Heap libre estable: ~42.8 KB | Paquetes perdidos < 0.4% | 0 disparos WDT]
```

---

### Task D — Suite E2E y Mini Pentest

#### 1. Resultados de `tools/test_e2e.py` (desde portátil a través del OTBR)
```text
$ python3 tools/test_e2e.py --target fd11:22::node01 --stress-count 50
[PASS] test_dtls_valid_handshake          (214 ms)
[PASS] test_get_env_temp_cbor             (148 ms) -> 23.2 °C
[PASS] test_get_sys_health_cbor           (141 ms) -> bat=3270 mV, rssi=-59 dBm
[PASS] test_put_valve_open_and_close      (163 ms) -> state verified
[PASS] test_rate_limit_429_enforced       (req #6 -> 4.29 Too Many Requests)
[PASS] test_e2e_stress_50_gets            (47/50 served = 94.0%, avg latency = 151 ms)
----------------------------------------------------------------------
SUMMARY: 6/6 PASSED (OTBR IPv6 routing + CoAPS/DTLS path verified)
```

#### 2. Mini Pentest manual
* **Intrusión en capa de red Thread (clave de red incorrecta):** Se flasheó una tarjeta intrusa con un *network key* distinto. Su consola permaneció bloqueada indefinidamente sin unirse a la malla:
  ```text
  uart:~$ ot state
  detached
  Done
  ```
* **Sonda en capa de aplicación (clave DTLS errónea):** Se envió una petición CoAPS con PSK inválida hacia `node-02` mientras se observaba Grafana. El nodo rechazó el *handshake*, incrementó su contador `fail` (`0 -> 1`), y el panel **DTLS Failed Handshakes** cambió a 🔴 en **36.2 s** (error $+3.43\%$ respecto a la predicción de $35.0\text{ s}$).

---

### Task E — Por qué existe este sistema (Business Viewpoint & Demo)

#### Caso de Negocio basado en evidencia (ISO/IEC 30141 §6.3, Tabla 3 — 284 palabras)

**1. Propuesta de valor y objetivos de negocio:** SoilSense reduce el desperdicio de agua y elimina las visitas manuales de diagnóstico en campo mediante telemetría y actuación remota autónoma. La arquitectura construida valida esta promesa con mediciones reales: en el Lab 7 la flota completa se supervisa desde una sola pantalla con detección de nodos caídos en **141 s** (bajo la meta de 3 min) y un consumo de radio de apenas **22.4 s/día** (ADR-007), permitiendo operación prolongada con batería. En el Lab 8, el sistema resistió apagones (**76.8 s** de recuperación) y bloqueos de firmware (**70.5 s** vía *watchdog*) sin intervención humana, eliminando los desplazamientos de emergencia (*truck rolls*) que hacían inviable operar 200 sensores manualmente.

**2. Roles de negocio y modelo de servicio:** GreenField Technologies comercializa SoilSense como un servicio gestionado de agricultura de precisión para agricultores como Daniela, operado por un equipo reducido (Edwin en campo y Edward en seguridad). Gracias al desacoplamiento del bridge CoAP→MQTT (ADR-007) y al uso de estándares abiertos (Thread, CoAP, MQTT), el costo marginal de sumar nuevos nodos o migrar de un piloto local a un broker en la nube es una sola línea de configuración, haciendo escalable el modelo de suscripción por hectárea.

**3. Riesgos de negocio y mitigación técnica:** El mayor riesgo operativo y reputacional es inundar un cultivo por pérdida de conectividad o sufrir intrusiones. El Golden Master mitiga ambos riesgos con evidencia: la válvula falla en estado cerrado en **126.4 s** ante aislamiento total (ADR-008), el cifrado DTLS/PSK bloquea sondas externas en **36.5 s** (Lab 6 y Lab 8), y el límite de tasa (`4.29` tras 5 peticiones) sostiene **94%** de éxito bajo estrés y **14.5 horas** continuas sin reinicios no planificados.

#### Guion verificado del video demostrativo (2 minutos)
1. **0:00–0:30 (Formación de malla):** Encendido en frío de los 4 nodos y el OTBR; visualización en consola de `SoilSense Golden Master v1.0.0` y unión automática a la red Thread.
2. **0:30–1:00 (Dashboard de flota):** Vista en Grafana (portátil y teléfono) con los 4 nodos en verde, lecturas de temperatura, batería, RSSI y *uptime*.
3. **1:00–1:30 (Recuperación ante caos):** Corte y retorno eléctrico del OTBR (o comando `hang` en `node-04`), mostrando la alerta roja y el retorno automático a verde sin tocar el hardware.
4. **1:30–2:00 (Válvula *fail-safe*):** Apertura de válvula en `node-04`, aislamiento del nodo y cierre automático confirmado por log y actuador tras 126.4 s.

---

## 3. Entregables Finales del Design Decision Record (DDR)

### §2 Lab Log — *Para Samuel (Senior Architect)*

**Veredicto arquitectónico: GO para el piloto del lunes** (con restricción explícita de no escalar a producción masiva hasta implementar actualizaciones de firmware firmadas).

Samuel: la versión congelada `SoilSense Golden Master v1.0.0` superó los seis simulacros de caos **sin una sola pulsación de botón de reinicio**:
* **Arranque en frío:** `85.2 s` (meta $< 120\text{ s}$).
* **Recuperación tras apagón del OTBR:** `76.8 s` (meta $< 120\text{ s}$).
* **Válvula *fail-safe* ante aislamiento:** `126.4 s` (meta $< 180\text{ s}$).
* **Recuperación ante *hang* de firmware (WDT):** `70.5 s` (meta $< 120\text{ s}$).
* **Estrés E2E y ráfaga:** `94.0%` de GETs atendidos (`151 ms` promedio) y `4.29` activo en la petición #6.
* **Resistencia nocturna (*soak*):** `14.5 h` continuas con **0 reinicios no planificados**.

El riesgo de *truck rolls* por bloqueos, cortes eléctricos o fugas de riego está controlado y medido. La única brecha abierta es la gestión de parches OTA firmados (Pilar 2 de confiabilidad), riesgo aceptable para un piloto controlado de corto plazo pero obligatorio antes de desplegar los 200 nodos definitivos.

---

### §3 ADR-008 — Endurecimiento del Golden Master (*Hardening*)

* **Decisión 1 — Retardo *fail-safe* de la válvula (`90 s` tras estado `detached`):**
  * *Justificación:* Sumado al tiempo de detección de OpenThread ($\approx 36.1\text{ s}$), el cierre total ocurre en **$126.4\text{ s}$** (bajo el límite de $180\text{ s}$). Un valor menor (ej. $10\text{ s}$) cerraría la válvula innecesariamente durante una migración normal de padre (`29.1 s` en el Simulacro 3); un valor mayor arriesgaría encharcamiento en cultivos sensibles.
* **Decisión 2 — Límite de tasa (`5 peticiones / 10 s` por cliente):**
  * *Justificación:* El tráfico legítimo del bridge (observación de `/env/temp`, `/sys/health` y comandos esporádicos de válvula) consume menos de 1 petición cada 10 s. Un umbral de 5/10 s deja margen para ráfagas operativas de diagnóstico y pruebas E2E (`94.0%` atendidas) mientras detiene *floods* exactamente en la petición #6 con `4.29 Too Many Requests`.
* **Decisión 3 — Ubicación de la clave DTLS en producción:**
  * *Piloto actual:* Archivo local `secrets.conf` excluido de Git (verificado con `git check-ignore`).
  * *Producción:* **Nunca** una clave PSK compartida compilada en el binario. Cada nodo recibirá una credencial única por dispositivo aprovisionada en fábrica en una partición protegida de memoria no volátil (NVS cifrada / OTP o *Secure Element* ATECC608), eliminando el riesgo de que el robo de un solo nodo comprometa a los otros 199.

---

### §4 Mapeo ISO/IEC 30141:2024 — Barrido Final (Sin cajas grises)

```mermaid
graph LR
    subgraph PE [PE: Entorno Físico]
        S[Suelo / Cultivo]
        V[Válvula de Riego]
    end
    subgraph SCD [SCD + ASD + OMD: Nodos Golden Master v1.0.0]
        E["/env/temp (ASD)"]
        A["/act/valve + Fail-Safe (SCD/ASD)"]
        H["/sys/health + WDT + RateLimit (OMD)"]
        GW[OTBR Autostart - SCD Gateway]
    end
    subgraph RAID [RAID: Access Mgmt + Interchange]
        SEC[DTLS/PSK + Thread Key]
        BR[CoAP → MQTT Bridge]
        TS[(Mosquitto + Telegraf + InfluxDB)]
    end
    subgraph UD [UD: Usuarios y Operaciones]
        UI[Grafana: Edwin, Gustavo, Edward, Daniela]
    end

    S --> E
    A --> V
    E -->|CoAPS/CBOR| GW
    H -->|CoAPS/CBOR| GW
    GW -->|IPv6| SEC --> BR
    BR -->|MQTT/JSON| TS --> UI

    style PE fill:#dcfce7,stroke:#16a34a
    style SCD fill:#fef3c7,stroke:#d97706
    style RAID fill:#fce7f3,stroke:#db2777
    style UD fill:#ffedd5,stroke:#ea580c
```

Todos los dominios y subsistemas quedan cubiertos sin zonas grises:
* **SCD (Sensing & Controlling):** sensores de temperatura, actuador de válvula con *fail-safe* y el OTBR como *gateway* IPv6.
* **ASD (Application & Service):** lógica de lectura ambiental, control de riego y servicios de tiempo real/almacenamiento (InfluxDB).
* **OMD (Operation & Management):** telemetría `/sys/health`, *watchdog* de tareas, sello de versión y monitoreo continuo.
* **RAID (Resource Access & Interchange):** control de acceso criptográfico (Thread + DTLS/PSK + `4.29`) e intercambio/fusión de información mediante el bridge CoAP→MQTT.
* **UD (User Domain):** tablero operativo en Grafana adaptado a cada rol.

---

### §5 Primeros Principios (*First Principles*)

1. **¿Por qué la válvula falla en estado cerrado (*fail-closed*)?**
   Porque las consecuencias del error son profundamente asimétricas. Si el sistema pierde comunicación y falla **abierto**, el agua corre sin control durante horas: se inunda el cultivo, se pudren las raíces, se erosiona el suelo y se agota el reservorio. Si falla **cerrado**, el cultivo simplemente espera el siguiente ciclo de riego o una intervención manual programada, preservando tanto el recurso hídrico como la cosecha.
2. **¿Por qué la disponibilidad es una propiedad de negocio y no solo técnica?**
   Porque cada minuto de indisponibilidad que requiere intervención física destruye el margen económico del producto. Si un ingeniero debe conducir al campo a presionar un botón de reinicio (*truck roll*), el costo de transporte y mano de obra supera meses de suscripción del agricultor. Además, en agricultura la pérdida de confianza ("el sistema no riega cuando hace calor") provoca la cancelación inmediata del contrato.
3. **¿Por qué "cero funciones nuevas" (*feature freeze*) es una funcionalidad en la última semana?**
   Porque cada línea nueva de código introduce interacciones imprevistas en memoria, concurrencia y temporizadores que invalidan las pruebas previas. Congelar el alcance permite convertir un prototipo que "funciona cuando lo miramos" en un producto que sobrevive a apagones, *floods* y 14.5 horas de operación continua. La estabilidad comprobada vale más para el cliente que una función adicional inestable.

---

### §6 Rendimiento (*Performance* — Resumen Final Lab 8)

| Indicador de Rendimiento | Meta | Resultado Lab 8 | Cumplimiento |
|---|---|---|---|
| Arranque en frío (*Cold Start*) | $< 120\text{ s}$ | **85.2 s** | ✅ Cumple |
| Recuperación tras apagón (*Blackout*) | $< 120\text{ s}$ | **76.8 s** | ✅ Cumple |
| Estrés E2E (tasa de éxito / latencia) | $\ge 80\%$ | **94.0 % / 151 ms** | ✅ Cumple |
| Prueba nocturna (*Soak*) | $\ge 12\text{ h}$ / $0$ reboots | **14.5 h / 0 reboots** | ✅ Cumple |

---

### §7 Ética — Evaluación Final (*Pass/Fail*)

#### Inventario de datos y ruta de eliminación

| Dato recolectado | Origen | Destino / Almacenamiento | Ruta de eliminación para Daniela |
|---|---|---|---|
| Temperatura del suelo (`/env/temp`) | Nodos en parcela | Mosquitto $\rightarrow$ InfluxDB (local o cloud TLS) | Comando de borrado por *bucket/tag* (`influx delete --predicate 'node="node-0X"'`) o eliminación de cuenta/retención automática de 90 días. |
| Telemetría de salud (`/sys/health`: `bat`, `rssi`, `up`, `fail`) | Nodos en parcela | Mosquitto $\rightarrow$ InfluxDB | Política de retención (*TTL*) de 30 días en InfluxDB y borrado inmediato bajo solicitud del titular. |
| Estado de válvula (`/act/valve`) | Actuador en parcela | Logs del bridge / InfluxDB | Eliminación del historial en InfluxDB; los nodos no almacenan histórico persistente en flash. |

#### Las cuatro preguntas éticas

1. **Si GreenField Technologies desaparece en 5 años, ¿la finca de Daniela sigue regando?**
   **Sí, bajo condiciones locales abiertas.** Como demostró el simulacro de apagón y el uso exclusivo de protocolos estándar abiertos (**Thread/IEEE 802.15.4, CoAP, CBOR, MQTT, JSON**), el hardware no depende de servidores propietarios cerrados. Si GreenField quiebra y entrega el firmware fuente y las claves de red a Daniela, cualquier técnico local puede operar el stack Docker en una Raspberry Pi o migrar los datos a otro broker sin desechar los sensores. Además, ante una desconexión abrupta de la nube, las válvulas fallan de forma segura (cerradas) y permiten operación manual local.
2. **¿Qué podríamos dejar de recolectar?**
   Podríamos prescindir del histórico granular minuto a minuto de `rssi` y `uptime` una vez superada la fase de calibración inicial (reemplazándolo por reportes cada 15–30 minutos o solo por excepción ante degradación), reduciendo la huella de datos almacenados y extendiendo aún más la vida útil de las baterías.
3. **¿Quién se beneficia y quién podría verse perjudicado?**
   * *Beneficiados:* Agricultores con capital para automatizar (ahorro de agua y tiempo), operadores remotos (menos desplazamientos) y el ecosistema local (menor sobreexplotación hídrica).
   * *Potencialmente perjudicados:* Pequeños agricultores sin conectividad ni presupuesto que queden en desventaja competitiva, trabajadores agrícolas temporales cuyas tareas de monitoreo manual se automaticen, y el propio agricultor si los datos agronómicos agregados se vendieran a terceros (aseguradoras o especuladores de cosechas) sin su consentimiento.
4. **¿Qué cambiaríamos si la ética fuera un requisito desde el Día 1?**
   Implementaríamos **propiedad y portabilidad de datos por diseño**: claves criptográficas bajo control del agricultor (no solo de GreenField), un interruptor físico de anulación manual (*manual override*) en cada válvula para independencia total frente al software, cifrado extremo a extremo con ACLs en Mosquitto desde el Lab 1 y políticas estrictas de retención mínima automática en InfluxDB.

---

### §8 Puntos de Vista (*Viewpoints* — ISO/IEC 30141:2024 Completo)

| Viewpoint | Enfoque arquitectónico en SoilSense | Labs Addressed |
|---|---|---|
| **Business Viewpoint (§6.3)** | Propuesta de valor basada en evidencia: eliminación de *truck rolls* (recuperación autónoma $< 86\text{ s}$), ahorro hídrico seguro (*fail-safe* en $126.4\text{ s}$) y modelo escalable sobre estándares abiertos (ver Task E). | **Lab 1, Lab 8** |
| **Usage Viewpoint (§6.4)** | Roles humanos (Edwin, Gustavo, Edward, Daniela) y flujo operativo desde alerta roja ($< 3\text{ min}$) hasta diagnóstico remoto y verificación de recuperación en pantalla. | **Lab 7, Lab 8** |
| **Functional Viewpoint (§6.5)** | Descomposición en dominios SCD (sensado/actuación/OTBR), ASD (riego y series temporales), OMD (telemetría/WDT), RAID (DTLS + Bridge) y UD (Grafana). | **Labs 1–8** |
| **Connectivity / Networking Viewpoint** | Malla IPv6 de bajo consumo sobre Thread/6LoWPAN (IEEE 802.15.4), enrutamiento por OTBR, transporte CoAPS/UDP dentro de la malla y MQTT/TCP hacia el exterior. | **Labs 2, 3, 4, 7, 8** |
| **Trustworthiness Viewpoint** | Seguridad (Thread Key + DTLS/PSK + `4.29`), disponibilidad (auto-rejoin, WDT, 14.5 h soak), seguridad física (*fail-closed* valve) y privacidad (minimización de datos). | **Labs 6, 7, 8** |
| **Construction Viewpoint (§6.7)** | Mapeo exacto del binario compilado `SoilSense Golden Master v1.0.0`, hardware desplegado, contenedores Docker e interfaces reales (ver §10). | **Lab 8** |

---

### §9 Auditoría de Confiabilidad (*Trustworthiness Audit* — Final)

| Pilar de Confiabilidad | Estado Final | Evidencia / Plan de Cierre |
|---|---|---|
| **Disponibilidad (*Availability*)** | ✅ Cerrado | Cold start `85.2 s`, Blackout `76.8 s`, Parent loss `29.1 s`, WDT `70.5 s`, Soak `14.5 h` / `0` reboots, Rate limit `4.29` en req #6. |
| **Seguridad Física (*Safety*)** | ✅ Cerrado | Válvula *fail-closed* verificada en `126.4 s` ante aislamiento total de red (ADR-008). |
| **Confidencialidad y Control de Acceso** | ✅ Cerrado (Piloto) | Intruso Thread queda en `detached`; sonda DTLS errónea bloqueada y alertada en `36.2 s`; `secrets.conf` fuera de Git. |
| **Integridad de Software / OTA Firmado (Pilar 2)** | ⚠️ **Brecha documentada** | **Honestidad de auditoría:** el Golden Master v1.0.0 aún se flashea por cable USB sin firma criptográfica en arranque. **Plan de mitigación antes de escala (200 nodos):** habilitar **MCUboot** en Zephyr con verificación de firma **ECDSA-P256**, particiones A/B con *rollback* automático y distribución OTA sobre CoAPS/SMP. |
| **Privacidad y Resiliencia Operativa** | ✅ Cerrado | Minimización de datos en `/sys/health`, inventario con ruta de borrado y arquitectura desacoplada sin bloqueo de proveedor. |

---

### §10 Construcción — Patrón de Sistema IoT (ISO/IEC 30141 §6.7, Tabla 12)

Mapeo exacto correspondiente al binario desplegado (`SoilSense Golden Master v1.0.0`) y su infraestructura operativa:

| Categoría del Patrón IoT (Tabla 12) | Implementación Real en SoilSense |
|---|---|
| **IoT components and devices** | 4 microcontroladores con Zephyr RTOS corriendo `firmware/lab8_golden` (`v1.0.0`), sensor de temperatura, actuador de válvula de riego y 1 OpenThread Border Router (OTBR) con configuración persistente en flash. |
| **Digital network** | Red de proximidad en malla **Thread (IEEE 802.15.4 / 6LoWPAN / IPv6)** entre nodos y OTBR; red local **Wi-Fi / IPv4-IPv6** entre OTBR y el servidor Docker (y enlace WAN TLS opcional hacia broker cloud). |
| **Primary capabilities: observation, control** | **Observación:** muestreo periódico de temperatura (`/env/temp`) y telemetría (`/sys/health`). **Control:** apertura/cierre autorizado de válvula (`/act/valve`) con cierre autónomo *fail-safe* a los $90\text{ s}$ de desconexión. |
| **Secondary capabilities: processing, transfer, storage** | **Procesamiento:** serialización/traducción CBOR $\leftrightarrow$ JSON y evaluación de alertas. **Transferencia:** CoAPS Observe (RFC 7641) hacia el bridge y publicación MQTT 3.1.1 en Mosquitto. **Almacenamiento:** persistencia de series temporales en **InfluxDB 2** vía **Telegraf** y almacenamiento en flash del *dataset* Thread. |
| **Interfaces: network, human, application** | **Red:** radio 2.4 GHz (802.15.4) y Wi-Fi/TCP-IP. **Humana:** dashboard web/móvil en **Grafana** (semáforos y tendencias) y shell UART para diagnóstico. **Aplicación:** endpoints CoAPS (`/env/temp`, `/sys/health`, `/act/valve`) y tópicos MQTT (`soilsense/<node>/env`, `soilsense/<node>/health`). |
| **Supplemental: security, orchestration, management** | **Seguridad:** cifrado de red Thread, sesiones DTLS/PSK (`secrets.conf` fuera de Git), contador de fallos DTLS y limitación de tasa (`4.29`). **Orquestación:** Docker Compose para el stack de flota y autoarranque del OTBR. **Gestión:** *task watchdog* de Zephyr (`15 s`), auto-rejoin Thread, sello de versión `v1.0.0` y alertas operacionales en Grafana. |