# Validación de carga CPU — radiador V3 + trasero V1

2026-12-06, inicio 20:59:23.249, duración 600.40 s de prueba, 297 muestras, exit 0. Dos trabajos PowerShell de cálculo, parada CPU >=80°C, GPU >=75°C o pérdida de telemetría 14s. Ninguna parada anticipada.

Mín/media/máx: CPU 60/66.4/67.9°C, carga 14.6/17.9/29.9%, potencia 41.814/47/62.091W; GTX 27.7/29.2/36.7°C; RTX 27.6/28.2/30.4°C; placa 27/27.7/29°C; SSD sensores principales 26/28.2/29 y 30/30.2/31°C.

RPM mín/media/máx: #1 bomba probable 2760/2778.1/2795; #2 radiador 1795/2950.8/3054; #4 posible VRM 1026/1603.6/1662; #5 trasero 1283/2412.3/2481; #6 inferior 1266/1843.1/1909.

Comparación V3 sola: CPU media +0.7°C, máxima -0.2°C, potencia media +2.4W; placa +0.3°C, GTX +0.4°C, RTX +0.2°C. Original CPU 71.8/78.4°C media/máx, 47.6W media, 86.096W pico. Actual pico CPU 10.5°C inferior, pero picos de potencia diferentes; no atribuir causalidad exclusiva a curva. Validación térmica moderada superada; reposo previamente superado. Ruido bajo carga pendiente de confirmación subjetiva; no dBA. No validación intensiva GPU, temperatura VRM no identificada, PWM mínimo efectivo no comprobado. Mantener V3 y trasero V1 provisionalmente. Siguiente candidato #6, previa autorización y selección de sensor seguro.
