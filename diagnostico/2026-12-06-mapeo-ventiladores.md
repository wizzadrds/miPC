# Mapeo de ventiladores — 2026-12-06

Pruebas individuales al 100%, con retorno al control original entre canales. Copia de seguridad de FanControl verificada por SHA-256; valores manuales iniciales de los siete canales de placa preparados al 100%, sin modificar GPU.

| Canal | Sensor confirmado | RPM máximas observadas | Ruido subjetivo |
|---|---|---:|---|
| Fan #1 | No confirmado | — | No probado (ya al 100%) |
| Fan #2 | CPUFANIN0 | 3047 | Muy alto |
| Fan #3 | Sin respuesta de tacómetro | — | Casi nulo |
| Fan #4 | AUXFANIN1 | 2500 | Casi nulo |
| Fan #5 | AUXFANIN2 | 3096 | Muy alto |
| Fan #6 | AUXFANIN3 | 3033 | Muy alto |
| Fan #7 | Sin respuesta de tacómetro | — | Casi nulo |

La ubicación física de los componentes no está confirmada. Fan #2, #5 y #6 son candidatos prioritarios para suavizar curvas. No se debe reducir la bomba sin identificarla. La percepción acústica es subjetiva, sin sonómetro. Pendiente verificar restauración final de todos los controles, identificación física y línea base reproducible antes de optimizar. No se han aplicado curvas definitivas.