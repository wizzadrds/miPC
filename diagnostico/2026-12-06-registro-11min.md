# Registro de 11 minutos — 2026-12-06

337 muestras, 18:37:29.618–18:48:41.646. Carga mixta, no reposo validado: CPU uso min/media/max 1,4/19,88/77%; potencia 22,451/48,1/92,484 W.

| Sensor | Min | Media | Max |
|---|---:|---:|---:|
| CPU °C |38,6|53,83|66,8|
| Placa °C |28|28,76|30|
| GPU GTX (identificación probable) °C |28,4|30,4|36,9|
| GPU RTX (identificación probable) °C |30,7|38,03|53,4|
| SSD primer grupo °C |27|27,3|28|
| SSD segundo grupo °C |31|32,04|34|
| Sensor secundario SSD °C |77|77|77|

| Canal | Min RPM | Media RPM | Max RPM | Pearson CPU temperatura |
|---|---:|---:|---:|---:|
| SYSFANIN |2760|2778,76|2795|-0,013|
| CPUFANIN0 |1586|2018,19|2523|0,968|
| AUXFANIN1 |986|1143,6|1560|0,857|
| AUXFANIN2 |1121|1302,92|1804|0,814|
| AUXFANIN3 |1247|1324,7|1776|0,620|

AUXFANIN0/4 y todos los tacómetros GPU a cero. CPUFANIN0 principal sospechoso de oscilación; correlación no demuestra origen acústico ni identidad física. Sensor SSD secundario pendiente de identificar. No se han modificado curvas, BIOS ni voltajes. Próximo paso: reposo controlado y carga reproducible, confirmar cableado y autorizar fase siguiente. CSV bruto no publicado.
