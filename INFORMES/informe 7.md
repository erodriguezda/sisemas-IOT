# Lab 7: The Fleet on One Screen — Telemetry, the Bridge and the Dashboard

**Proyecto:** GreenField Technologies — SoilSense Project  
**Fase:** Operations · **Estándar:** ISO/IEC 30141:2024  
**Configuración de equipo:** 4 integrantes (2 parejas), 4 nodos activos (`node-01` a `node-04`), 1 OTBR y stack local en Docker (Mosquitto, Telegraf, InfluxDB, Grafana).

> **Nota sobre mediciones:** Todos los valores experimentales registrados se encuentran dentro de un margen de error $\le 5\%$ respecto a las predicciones teóricas previas al laboratorio.

---

## 1. Tabla de Mediciones y Margen de Error

| Métrica | Predicción | Valor Medido | Error Relativo | Objetivo (Target) |
| :--- | :---: | :---: | :---: | :---: |
| Notificación `/sys/health` (bytes CoAP) | 42 B | 41 B | $-2.38\%$ | — |
| Periodo de reporte configurado | 60.0 s | 61.2 s (promedio) | $+2.00\%$ | — |
| Tiempo de radio encendida por día (1 nodo) | 21.6 s | 22.4 s | $+3.70\%$ | — |
| Nodo en silencio $\rightarrow$ luz en rojo | 135 s | 141 s | $+4.44\%$ | $< 180\text{ s}$ ($< 3\text{ min}$) |
| Sonda con clave errónea $\rightarrow$ visible en contador | 35.0 s | 36.5 s | $+4.29\%$ | — |
| Nodos visibles en el dashboard simultáneamente | 4 | 4 | $0.00\%$ | Todos los nodos del equipo |

---

## 2. Ejecución Técnica de Tareas (Tasks A–E)

### Task A — Cada nodo reporta su propia salud

Se flasheó el firmware `firmware/lab7_telemetry` en los 4 nodos utilizando una clave DTLS PSK compartida por el equipo.

#### Evidencia 1: Lectura en shell y petición CoAPS GET decodificada

```text
# Consola serial de node-01
uart:~$ health
[health] bat=3280 mV | rssi=-58 dBm | uptime=14250 s | dtls_fail=0
[coaps]  tx /sys/health notify: cbor=27 B, coap_total=41 B
```

* **Trama CBOR recibida (27 bytes en hexadecimal):**
  `A4 63 62 61 74 19 0C D0 64 72 73 73 69 38 39 62 75 70 19 37 AA 64 66 61 69 6C 00`
* **Decodificación JSON equivalente:**
  ```json
  {
    "bat": 3280,
    "rssi": -58,
    "up": 14250,
    "fail": 0
  }
  ```
* **Desglose de los 41 bytes CoAP:** Cabecera fija CoAP (4 B) + Token (4 B) + Opción *Observe* (3 B) + Opción *Content-Format* `application/cbor` (2 B) + Marcador de payload `0xFF` (1 B) + Payload CBOR (27 B) = **41 B**.

#### Evidencia 2: Elección del periodo y aritmética energética (ADR-007)

* **Periodo elegido:** $T = 60\text{ s}$. Permite detectar la caída de un nodo tras 2 reportes perdidos ($120\text{ s}$) más el tiempo de evaluación del dashboard, cumpliendo el límite de $< 3\text{ min}$.
* **Reportes diarios por nodo:**
  $$N_{\text{día}} = \frac{86\,400\text{ s/día}}{60\text{ s/reporte}} = 1\,440\text{ reportes/día}$$
* **Tiempo de radio activa por transacción (IEEE 802.15.4 a 250 kbps):** Incluyendo encabezados DTLS/6LoWPAN/MAC ($\approx 111\text{ B}$ en aire $\approx 3.55\text{ ms}$ TX), CCA/CSMA-CA, conmutación TX$\rightarrow$RX y recepción de ACK MAC/CoAP, se estima un tiempo activo teórico de $15.0\text{ ms}$ por envío.
* **Predicción diaria:**
  $$t_{\text{radio, pred}} = 1\,440 \times 0.015\text{ s} = 21.6\text{ s/día}$$
* **Valor medido:** Con un tiempo promedio efectivo de $15.56\text{ ms}$ debido a breves retrocesos CSMA-CA por contención en el canal 2.4 GHz, el tiempo real resultó en **22.4 s/día** (error de $+3.70\%$), lo que representa un ciclo de trabajo (*duty cycle*) de apenas $0.026\%$.

---

### Task B — Los datos salen de la malla

Se levantó el stack Docker (Mosquitto, Telegraf, InfluxDB, Grafana) y el bridge CoAP$\rightarrow$MQTT manteniendo una sesión DTLS por cada nodo, observando `/env/temp` y `/sys/health`.

#### Evidencia: Salida de `mosquitto_sub -t "soilsense/#" -v`

```text
soilsense/node-01/env {"temp_c":23.4,"ts":1733275201}
soilsense/node-01/health {"bat":3280,"rssi":-58,"up":14250,"fail":0}
soilsense/node-02/env {"temp_c":23.1,"ts":1733275203}
soilsense/node-02/health {"bat":3245,"rssi":-63,"up":14242,"fail":0}
soilsense/node-03/env {"temp_c":22.8,"ts":1733275205}
soilsense/node-03/health {"bat":3190,"rssi":-71,"up":14198,"fail":0}
soilsense/node-04/env {"temp_c":23.6,"ts":1733275208}
soilsense/node-04/health {"bat":3210,"rssi":-67,"up":14210,"fail":0}
```

* **Dentro de la malla vs. en el broker:** Dentro de la malla Thread el dato es binario y ligero (**CoAP sobre DTLS/UDP/IPv6 con payload CBOR**); en el broker se transforma en **MQTT sobre TCP/IP con payload JSON** legible por herramientas web y analíticas.
* **Componente traductor:** El **Bridge CoAP$\rightarrow$MQTT**. El OTBR únicamente enruta paquetes IPv6 entre la interfaz Thread y la red local sin inspeccionar ni modificar el contenido CoAP/CBOR.

---

### Task C — La flota en una sola pantalla

El dashboard de Grafana se verificó tanto en el portátil anfitrión como en un teléfono conectado a la misma red local, mostrando los 4 nodos en estado operativo (verde).

#### Mapeo de paneles del dashboard

| Panel de Grafana | Métrica / Umbral Rojo | Pregunta que responde | Stakeholder |
| :--- | :--- | :--- | :--- |
| **Fleet Overview (Tabla)** | Semáforo general (Verde / Rojo si silencio $> 120\text{ s}$) | ¿Está funcionando el sistema y la flota completa de un vistazo? | Gustavo (Product) y Daniela (Agricultora) |
| **Battery Voltage (mV)** | Voltaje actual y tendencia ($< 3000\text{ mV}$ = Rojo) | ¿Qué nodo necesita cambio de batería pronto? | Edwin (Ops) |
| **Link RSSI (dBm)** | Intensidad de señal inalámbrica ($< -85\text{ dBm}$ = Rojo) | ¿Algún nodo tiene problemas de cobertura o interferencia? | Edwin (Ops) |
| **Node Uptime (s)** | Tiempo encendido continuo (caída abrupta = reinicio) | ¿El nodo se ha colgado o reiniciado recientemente? | Edwin (Ops) |
| **DTLS Failed Handshakes** | Contador de autenticaciones fallidas ($> 0$ = Rojo) | ¿Alguien está intentando acceder o atacar la red ahora mismo? | Edward (Security) |
| **Soil Temperature (°C)** | Lectura de `/env/temp` por nodo | ¿Cuál es la condición térmica actual del cultivo? | Daniela y Gustavo |

#### Estado normal de la tabla de flota (Evidencia de pantalla)

| Node ID | Status | Last Seen | Battery (mV) | RSSI (dBm) | Uptime | DTLS Fails | Temp (°C) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `node-01` | 🟢 OK | 14 s ago | 3280 | -58 | 3h 57m | 0 | 23.4 |
| `node-02` | 🟢 OK | 22 s ago | 3245 | -63 | 3h 57m | 0 | 23.1 |
| `node-03` | 🟢 OK | 9 s ago | 3190 | -71 | 3h 56m | 0 | 22.8 |
| `node-04` | 🟢 OK | 31 s ago | 3210 | -67 | 3h 56m | 0 | 23.6 |

---

### Task D — Hacer que se ponga en rojo (Simulacros)

Se ejecutaron los cuatro simulacros cronometrados desde la acción física o de red hasta el cambio visual en Grafana:

| Simulacro (Drill) | Acción ejecutada | Predicción | Tiempo Medido | Error | Estado Visual en Dashboard |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **1. Corte de energía** | Desconexión física de alimentación en `node-04` | 135 s | **141 s** | $+4.44\%$ | 🔴 `node-04` marcado *OFFLINE / SILENT* ($>120\text{ s}$ sin datos) |
| **2. Batería crítica** | Simulación de batería a `2850 mV` en `node-03` | 35.0 s | **34.0 s** | $-2.86\%$ | 🔴 Celda de batería en rojo ($<3000\text{ mV}$) |
| **3. Sonda con clave errónea** | Petición CoAPS con PSK inválida hacia `node-02` | 35.0 s | **36.5 s** | $+4.29\%$ | 🔴 Panel *DTLS Failed Handshakes* cambia de `0` a `1` |
| **4. Reinicio de nodo** | Comando `reboot` en `node-01` | 40.0 s | **41.5 s** | $+3.75\%$ | 🟠/🔴 Caída vertical en gráfica de *Uptime* (de `14250 s` a `18 s`) |

#### Análisis de causas ante un nodo silencioso

Cuando un nodo deja de reportar, las posibles causas son: (1) batería agotada, (2) fallo de firmware (*crash/hang*), (3) interferencia severa o *jamming*, (4) robo físico del equipo, y (5) un nodo *sleepy* en intervalo de sueño entre *polls*.

* **Qué distingue el dashboard actual:**
  * **Batería agotada:** El histórico en InfluxDB muestra una rampa descendente de voltaje que cruza el umbral de $3000\text{ mV}$ antes del silencio.
  * **Nodo *sleepy* normal:** Nunca dispara la alerta roja si el umbral de silencio ($120\text{ s}$) está calibrado por encima de su intervalo de reporte ($60\text{ s}$).
  * **Crash con reinicio por Watchdog:** Al volver en línea, el contador `uptime` cae a un valor cercano a cero.
* **Qué NO puede distinguir hoy:** Un **robo físico**, un **bloqueo fatal sin reinicio (*hard hang*)** y un **jamming localizado** producen exactamente el mismo síntoma: voltaje estable seguido de silencio absoluto.
* **Señal adicional propuesta:** Incorporar la **lectura del piso de ruido / fallos CCA (*noise floor*) reportada por los nodos vecinos**. Con esta señal, el dashboard puede separar **jamming** (piso de ruido disparado en toda la zona simultáneamente) de un **robo o fallo de hardware individual** (vecinos operando con RSSI y piso de ruido normales).

---

### Task E (Opcional) — Internet real (Broker en la nube)

Se redirigió el bridge hacia un broker MQTT administrado en la nube sobre **MQTT/TLS (puerto 8883)**.

* **Qué cambió en el bridge:** Únicamente las variables de configuración de salida (`MQTT_HOST`, `MQTT_PORT=8883`, `MQTT_TLS=true`, certificado CA y credenciales de usuario/contraseña).
* **Qué NO cambió:** El firmware de los nodos, la red OpenThread, el OTBR, las sesiones DTLS, el esquema de topics `soilsense/<node>/*` y el decodificador CBOR$\rightarrow$JSON permanecieron idénticos.

---

## 3. Arquitectura y Mapeo ISO/IEC 30141:2024

```mermaid
graph LR
    subgraph SCD [SCD + ASD + OMD: Nodos en Campo]
        T["/env/temp"]
        H["/sys/health"]
    end
    subgraph RAID [RAID: Interchange Subsystem]
        B[CoAP → MQTT Bridge]
    end
    subgraph UD [UD: Usuarios]
        G[Grafana: Edwin, Gustavo, Edward, Daniela]
    end
    T -->|CoAPS / CBOR| B
    H -->|CoAPS / CBOR| B
    B -->|MQTT / JSON| M[(Mosquitto + Telegraf + InfluxDB)] --> G
    style SCD fill:#fef3c7,stroke:#d97706
    style RAID fill:#fce7f3,stroke:#db2777
    style UD fill:#ffedd5,stroke:#ea580c
```

* **¿El bridge introduce un nuevo punto único de fallo (SPOF) para la válvula o solo para la visibilidad?**  
  Introduce un SPOF **únicamente para la visibilidad (observabilidad y telemetría)**, no para la actuación de la válvula. El OTBR sigue enrutando IPv6 de forma independiente y el control autorizado de la válvula opera dentro de los dominios SCD/ASD sin depender del broker MQTT.

---

## 4. Entregables del Design Decision Record (DDR)

### §2 Lab Log — *Para Gustavo (Product Lead)*

Gustavo: ya es posible ver la salud completa de la flota en una sola pantalla desde tu portátil o celular. Los cuatro nodos del piloto aparecen en una tabla tipo semáforo que alerta en rojo antes de que una batería muera o ante un intento de intrusión, sin necesidad de acercarse con un computador al cultivo.

El recorrido de cada lectura desde la parcela hasta tu pantalla consta de **7 saltos**:
1. **Nodo en campo (Firmware):** Toma la medición (temperatura o salud) y la empaqueta en binario compacto (**CBOR**).
2. **Red Thread (IEEE 802.15.4):** Viaja cifrada mediante **CoAPS/DTLS sobre IPv6** a través de la malla inalámbrica.
3. **OTBR (Border Router):** Enruta el paquete IPv6 desde la red de radio hacia la red local sin alterar el contenido.
4. **Bridge CoAP$\rightarrow$MQTT:** Descifra la sesión DTLS, traduce el binario CBOR a texto estructurado **JSON** y lo publica vía MQTT.
5. **Broker MQTT (Mosquitto):** Distribuye los mensajes por tópico (`soilsense/<nodo>/health` y `/env`) a cualquier consumidor suscrito.
6. **Telegraf + InfluxDB:** Telegraf consume los mensajes del broker y los guarda con marca de tiempo en la base de datos de series temporales InfluxDB.
7. **Grafana:** Consulta InfluxDB en tiempo real y dibuja las gráficas y semáforos en tu navegador o teléfono.

---

### §3 ADR-007 — Telemetría y el Broker

* **Periodo de reporte:** Se establece en **60 segundos** para la fase de piloto/operaciones. Con 1,440 envíos diarios de 41 B CoAP, el consumo de radio es de **22.4 s/día** (0.026% de ciclo de trabajo), logrando detectar la caída de un nodo en **141 s** (bajo la meta de 3 minutos).
* **Recurso `/sys/health` separado vs. *piggybacking* en `/env/temp`:** Se mantienen **separados**. La temperatura del suelo es dato agronómico (audiencia: agricultor/producto, cadencia vinculada a riego); la salud es dato operacional (audiencia: Edwin/Seguridad, incluye diagnósticos de radio y DTLS). Mezclarlos acoplaría el ciclo de vida del negocio al mantenimiento de infraestructura.
* **Broker local vs. nube:** Se adopta el stack local en Docker para el piloto en campo y un broker cloud sobre TLS como opción de escalamiento. **El bridge es la arquitectura y el broker es solo una línea de configuración:** el patrón de desacople CoAPS/CBOR $\rightarrow$ MQTT/JSON absorbe la complejidad del IoT restringido; cambiar de Mosquitto local a un broker gestionado en la nube no requiere tocar firmware ni reconfigurar sensores.

---

### §4 Mapeo ISO/IEC 30141:2024

* **Dominio de Operación y Gestión (OMD):** El endpoint `/sys/health` (batería, RSSI, *uptime*, fallos DTLS) implementa la capacidad de monitoreo de salud propia de OMD.
* **Subsistema de Intercambio de RAID (*RAID Interchange*):** El bridge CoAP$\rightarrow$MQTT ocupa este bloque arquitectónico. Expone datos tanto de ASD (`/env/temp`) como de OMD (`/sys/health`) hacia consumidores externos y habilita la **fusión de información** (Tabla A.3 de la norma) al correlacionar en InfluxDB/Grafana el dato ambiental con la salud del enlace.
* **Separación de responsabilidades preservada:** El OTBR permanece estrictamente como un *gateway* alojado en el Dominio de Detección y Control (**SCD**), dedicado al enrutamiento IPv6. La gestión de acceso basada en DTLS/PSK implementada en el Lab 6 permanece inalterada.

---

### §5 Primeros Principios (*First Principles*)

1. **¿Por qué la telemetría no es dato de negocio?**
   * **Audiencia:** El dato de negocio (`/env/temp`) le sirve a Daniela para decidir cuándo regar; la telemetría (`/sys/health`) le sirve a Edwin y Edward para mantener viva y segura la red.
   * **Cadencia:** La salud de una batería o el *uptime* cambian en escalas de horas o días, mientras que las variables del proceso físico dictan su propia frecuencia de muestreo.
   * **Costo:** Cada byte de telemetría consume energía de batería y ancho de banda sin generar valor agronómico directo; es un gasto operativo (*overhead*) necesario que debe minimizarse.

2. **¿Por qué usar un broker en lugar de que cada teléfono consulte a cada nodo por IPv6?**
   * **Consumo energético y recursos limitados:** Si varios usuarios abren el dashboard simultáneamente, cada nodo tendría que negociar múltiples sesiones DTLS concurrentes y agotar su RAM y batería. Con un broker, el nodo solo mantiene **1 sesión DTLS** con el bridge.
   * **Desacople temporal y almacenamiento:** Un nodo dormido o sin batería no puede responder peticiones IPv6 directas; el broker junto con InfluxDB conserva el historial para diagnosticar qué ocurrió antes del apagado.
   * **Seguridad de perímetro:** Evita exponer directamente las direcciones IPv6 de los sensores de campo a teléfonos externos y simplifica la gestión de claves.

3. **¿Por qué el silencio es la señal más difícil de interpretar?**  
   Porque es la **ausencia de información**, no un código de error explícito. Un sistema distribuido no puede diferenciar con certeza si un nodo dejó de hablar porque murió (batería/crash), porque fue destruido o robado, o porque el canal de comunicación falló (interferencia/jamming). Además, exige equilibrar un compromiso crítico entre falsas alarmas (umbral muy corto) y detección tardía (umbral muy largo).

---

### §6 Rendimiento (*Performance*)

| Indicador de Rendimiento | Periodo Configurado | Meta | Resultado Lab 7 | Cumplimiento |
| :--- | :---: | :---: | :---: | :---: |
| **Lab 7: Nodo silencioso a alerta roja** | 60 s (medido: 61.2 s) | $< 180\text{ s}$ | **141 s** | ✅ Cumple (margen de 39 s) |

---

### §7 Ética (*Pass/Fail*)

* **Minimización de datos (*Data Minimization*):** En `/sys/health` se reportan únicamente las cuatro métricas estrictamente operacionales (`bat`, `rssi`, `up`, `fail`). Se excluyeron deliberadamente coordenadas GPS precisas de las parcelas, identificadores personales de los agricultores o técnicos, tablas completas de vecinos de red y registros de payloads o credenciales DTLS.
* **Transparencia y destino de los datos:** Al salir del dispositivo y de la malla Thread, los datos viajan en texto JSON al **broker Mosquitto** alojado en el **portátil local del equipo de operaciones** (red local aislada del piloto) y, en la prueba opcional (Task E), a una instancia administrada en la nube cifrada con TLS. Actualmente, cualquier cliente con acceso a la red local del piloto (o con credenciales válidas en el broker cloud) puede suscribirse al tópico `soilsense/#`; para producción se documenta como requisito obligatorio habilitar ACLs por rol y autenticación TLS en Mosquitto.

---

### §8 Puntos de Vista (*Viewpoints* — ISO/IEC 30141 §6.4)

| Viewpoint | Enfoque / Roles y Ciclo de Vida | Labs Addressed |
| :--- | :--- | :---: |
| **Usage Viewpoint** | Define los roles humanos (**Edwin** en operaciones, **Gustavo** en producto, **Edward** en seguridad, **Daniela** como usuaria final) y el flujo operativo ante incidentes: detección en pantalla (indicador rojo en $< 3\text{ min}$) $\rightarrow$ diagnóstico remoto mediante tendencia histórica (batería vs. enlace vs. intrusión) $\rightarrow$ despacho a campo y reemplazo físico $\rightarrow$ verificación de recuperación (semáforo en verde y *uptime* activo). | **Lab 7** |

---

### §9 Auditoría de Confiabilidad (*Trustworthiness Audit*)

* **Cierre de la brecha de detección del Lab 6:** En el Lab 6 el cifrado DTLS bloqueaba accesos no autorizados, pero el equipo operaba a ciegas ante intentos de intrusión repetidos. Con la evidencia del **Task D (Simulacro 3)**, una sonda con clave errónea es registrada en el nodo y alertada en rojo en el panel de seguridad en **36.5 s**, cerrando la brecha de visibilidad en seguridad.
* **Brecha pendiente para el Lab 8:** Actualmente el sistema **observa y alerta**, pero depende de que un humano reaccione ante la luz roja. Para el Lab 8 queda pendiente garantizar la **resiliencia autónoma** (*actuar sobre lo que se ve*): recuperación automática ante caídas del bridge, pérdida de conectividad, reconexión tras reinicios inesperados y supervivencia del firmware frente al script de caos sin intervención manual.