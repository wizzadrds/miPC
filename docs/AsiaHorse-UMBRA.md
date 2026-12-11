# AsiaHorse UMBRA — mapa de conexiones

Actualizado: 2026-12-11. Controlador ARGB 5 V y PWM de 10 canales. Conexiones confirmadas por el usuario; las restantes están pendientes de confirmar.

| Canal | PWM | ARGB | Ventilador | Estado |
|---|---|---|---|---|
| 1 | PWM1 | ARGB1 | — | Pendiente |
| 2 | PWM2 | ARGB2 | — | Pendiente |
| 3 | PWM3 | ARGB3 | Inferior derecho | Conectado |
| 4 | PWM4 | ARGB4 | Trasero inferior | Conectado |
| 5 | PWM5 | ARGB5 | Trasero superior | Conectado |
| 6 | PWM6 | ARGB6 | — | Pendiente |
| 7 | PWM7 | ARGB7 | — | Pendiente |
| 8 | Libre | ARGB8 | Tres ventiladores laterales del radiador (solo LED) | ARGB conectado |
| 9 | PWM9 | ARGB9 | Inferior izquierdo | Conectado |
| 10 | PWM10 | ARGB10 | Inferior central | Conectado |

Placa MSI B450-A PRO MAX: no conectar ARGB de 5 V a JRGB1 de 12 V. Alimentación SATA desde Corsair CV650 confirmada por el usuario; USB interno pendiente de confirmar con precisión. Funcionamiento todavía no verificado.

Canal 8: solo iluminación del radiador agrupada en ARGB8; PWM8 libre. Cable FAN permanece en CPU_FAN1 y cable PUMP permanece en PUMP_FAN1 de la placa, según el usuario. Confirmar consumo ARGB agregado frente al límite del puerto antes de encender. Control de velocidad del radiador desde placa/refrigeración, no desde UMBRA.

Entrada de sincronización PWM del controlador conectada a SYS_FAN3 de la placa base MSI B450-A PRO MAX, confirmado por el usuario. PWM3 del hub sigue asignado al ventilador inferior derecho. Modo PWM de SYS_FAN3 pendiente de verificar; funcionamiento pendiente de prueba.

Alimentación SATA del controlador conectada, confirmada por el usuario. Pendiente comprobar funcionamiento y límites de consumo antes de puesta en servicio.
