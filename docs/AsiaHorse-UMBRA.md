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

## Puesta en servicio por software (2026-12-11)
Windows detecta USB VID_1A86/PID_FE04, descripción ARGB2, estado OK. UMBRA 3.8.1 instalado desde el centro oficial https://asiahorse.store/pages/software-download-center; firma Authenticode válida Robobloq Co., Ltd.; SHA256 del instalador B5F3D1D2CD7B5413CE0F181A2D869B15AB8E5A21D79CFC4F4BA260FF049CA968. Instalación exit 0. Aplicación reconoce UMBRA-V2, firmware 1.2.1, estado Estable. Sin actualización de firmware. Ajustes comprobados mediante interfaz: inicio automático y minimizar al inicio activados; control automático por CPU activado, sincronización PWM placa desactivada, brillo de efecto sincronizado 40% (velocidad efecto 60%). No se cambia CPU_FAN/PUMP_FAN ni GPU. GTX 29,3 °C y RTX 32,01 °C al terminar, sin prueba de carga. Falta confirmar visualmente giro de todos los ventiladores, iluminación, consumo nominal ARGB por canal y curva bajo carga. No se realizó reinicio ni detección automática de LEDs.

## Revisión FanControl (2026-12-11)
Usuario confirma giro de los ocho ventiladores. Se conserva el perfil existente V288: CPU Radiador V5; Trasero - Equilibrado (55–100 %); Inferior - Equilibrado (35–100 %). Copia de seguridad local del JSON verificada mediante SHA256 idéntico. UMBRA-V2: automático CPU activo, GPU desactivado, sincronización PWM de placa desactivada. No se modifican curvas, bomba ni iluminación Disco. Pendiente identificar con prueba física la salida FanControl correspondiente a SYS_FAN3 antes de activar sincronización; el hub agrupa los cinco ventiladores y no permite inferir cinco canales independientes en FanControl. No se reinicia ni se interrumpe el juego.

## Integración PWM y perfil silencioso (2026-12-11)
BIOS SYS_FAN3 confirmado en PWM, Smart Fan activo, respaldo 55% a 30/55°C, 70% a 65°C, 100% a 80°C. Prueba Fan #5 (control/4) ~75% a 55% con sincronización UMBRA activa: usuario confirmó respuesta audible. Se mantiene la sincronización y se asigna a Fan #5 la curva existente Inferior - Equilibrado (máximo CPU y ambas GPU), mínimo 40%, subida 8%/s, bajada 3%/s, histéresis 45 s/5°C para descenso. Puntos efectivos: 40% hasta 55°C, 45% a 60°C, 60% a 65°C, 80% a 70°C, 100% desde 75°C. Guardado verificado en JSON; respaldo idéntico previo. Observado 40% y CPU 44,1°C, RTX 32°C, GTX 28°C; pendiente verificar giro individual y carga real. Radiador, bomba, GPU y ARGB no modificados.

## Ajuste acústico radiador/UMBRA (2026-12-11)
Usuario confirma menor ruido del hub a 40% frente a 35% (posible resonancia). Fan #2 CPU Radiador V5: 30/30,50/30,55/45,60/45,65/45,70/45,85/100 (protección térmica por encima de 70°C). Fan #5 asignado a Trasero - Equilibrado, ahora 30/40,55/45,60/60,65/70,70/85,75/100, sensor MAX CPU y ambas GPU. Mínimo 40%, máximo 100%. Fan #6 y su curva previa intactos. Configuración guardada y puntos comprobados en JSON; copia previa local. No se cambian bomba, otros canales ni iluminación. Pendiente validar carga y ruido.
