# Validación de tres monitores — 2026-12-09

Auditoría sin cambios de configuración. Tres pantallas 1920x1080 activas en escritorio extendido; RTX 5060 Ti con salida activa, GTX 1660 SUPER sin salida activa. Modelos detectados MSI G2422, Optix G241VC y G241VC. Frecuencias individuales no verificadas.

Cuatro muestras de reposo: RTX media 14,845 W, ~32,5 °C; GTX media 5,92 W, ~27,6 °C; ambas P8, memoria 405 MHz y ventiladores 0%. Total ~20,77 W. Se observaron picos P0 transitorios de causa no determinada. FanControl y MSI Afterburner activos; curva efectiva de undervolt no verificada.

LatencyMon 7.40, captura del usuario, 5:02, resultado favorable. Interrupción a proceso máxima 371,20 µs; ISR 24,960 µs HDAudBus.sys; DPC máximo 541,140 µs ndis.sys; NVIDIA 391,640 µs; dxgkrnl 194,780 µs; hard page faults 5562. Referencia anterior dos pantallas: 526,90 µs interrupción, 475,62 µs DPC NVIDIA/global, 8880 faults, consumo combinado 24,92 W. Diferencias descriptivas, cargas no controladas; no demuestran causalidad ni latencia de entrada en juegos. Persiste discrepancia de frecuencia CPU WMI/registro en LatencyMon. No se recomienda desactivar ahorro energético. Mantener configuración; pendiente verificar Hz individuales y estabilidad bajo carga normal.
