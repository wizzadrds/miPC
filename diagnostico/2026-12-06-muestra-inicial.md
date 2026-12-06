# Primera muestra HWiNFO — 2026-12-06

CSV local autorizado, lectura remota correcta. 19 muestras, 18:37:29–18:38:05, intervalo aproximado 2 s. No es línea base de 10 minutos. CPU uso medio 7,8%, potencia 32,5 W. CPU Tctl/Tdie min/media/max 43,8/46,4/49,5 °C. Placa 29 °C. Auxiliar 33–34 °C, AUXTIN2 32 °C, identidad VRM no confirmada.

| Canal | Min RPM | Media RPM | Max RPM |
|---|---:|---:|---:|
| SYSFANIN |2760|2778,9|2795|
| CPUFANIN0 |1700|1787,7|1885|
| AUXFANIN0 |0|0|0|
| AUXFANIN1 |986|1007,7|1025|
| AUXFANIN2 |1121|1134,1|1151|
| AUXFANIN3 |1253|1265,8|1277|
| AUXFANIN4 |0|0|0|

GPU primer grupo (probable GTX): 30,8/32,5/35,3 °C, hotspot máximo 47,3 °C, uso medio 40%, máximo 100%. Segundo grupo (probable RTX): 30,8/30,9/31 °C, hotspot máximo 35 °C, uso medio 7,6%. Todos los tacómetros GPU a cero. Discos: sensores principales 27 y 32 °C, sensor secundario del segundo grupo 77 °C constante; confirmar identidad y significado antes de concluir. CPUFANIN0 presenta mayor amplitud de variación; hipótesis acústica no confirmada. No se ha cambiado ninguna curva ni configuración. Pendiente completar reposo controlado y carga equivalente. No publicar CSV bruto ni rutas privadas.
