# miPC — Silencio y temperaturas

Objetivo: minimizar ruido sin aumentar temperaturas; discos solo lectura. Cambios reversibles, aprobación por fase, aviso previo a reinicios. No desactivar protecciones ni bajar bomba del 60%.

## Inventario declarado
Ryzen 7 5800X3D; MSI B450-A PRO MAX (pendiente de corroborar); ARCTIC Liquid Freezer III Pro 360 A-RGB Rev.2; 2x8 GB Kingston KHX3200C16D4/8GX; RTX 5060 Ti 16 GB y GTX 1660 SUPER 6 GB; O11 Vision Compact, dos P12 inferiores y un extractor trasero; Corsair CV650; A400 SATA y KC3000 NVMe.

## 2026-12-06 — Fase 0
Acceso remoto operativo. HWiNFO64 y FanControl ejecutándose. CPU y RAM confirmadas por CIM: ambos módulos a 2400 MT/s. Plan AMD Ryzen Balanced activo. Identificación de placa por CIM no concluyente.

| Parámetro | Lectura instantánea | Objetivo | Resultado final |
|---|---|---|---|
| RTX 5060 Ti | 31,19 °C / 0% fan / 14,69 W / 21% uso | ≤75 °C carga | Pendiente |
| GTX 1660 SUPER | 39,50 °C / 0% fan / 36,61 W / 100% uso | ≤75 °C carga | Pendiente |
| RAM | 2400 MT/s | 3200 CL16 estable | Pendiente |
| CPU, VRM, SSD y RPM | Sin lectura | CPU ≤80 °C carga; resto sin empeorar | Pendiente |

Segunda lectura GPU secundaria: 40 °C, 99% uso, 35 W. Procesos gráficos presentes, atribución de carga pendiente. No constituye reposo controlado.

FanControl v287 según JSON guardado: siete canales NCT6797D detectados, tres controles GPU; todos deshabilitados, sin curvas ni emparejamiento de tacómetros. No implica siete ventiladores físicos. Sensores de almacenamiento deshabilitados en FanControl. Cableado ARCTIC y curvas firmware pendientes. Usuario refiere oscilaciones acústicas; origen no confirmado.

## Plan
- [ ] Fase 0: 10 min reposo y 10 min carga reproducible; registrar temperatura ambiente, temperaturas, RPM y ruido. Identificar canales sin calibración automática.
- [ ] Fase 1: A-XMP 3200 CL16, validar TM5 o MemTest86; autorización y aviso antes de reiniciar.
- [ ] Fase 2: curvas suaves, histéresis; bomba 60–65% inicial si control independiente, subir si necesario. Radiador CPU, suelo GPU, trasero caja/VRM. Mantener respuesta de emergencia térmica.
- [ ] Fase 3: comprobar flujo y temperaturas; comparar reposo con reposo y carga con carga; revisar/revertir incrementos superiores a 3–4 °C.
- [ ] Fase 4: energía y perfil silencioso GTX con protección térmica.
- [ ] Validación final y reversión documentada.

Sin cambios de configuración realizados. Sin reinicios. Repositorio público: no incluir rutas personales, identificadores de dispositivo ni registros brutos con datos privados.
