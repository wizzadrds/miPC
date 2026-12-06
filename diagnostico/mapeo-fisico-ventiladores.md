# Mapa físico de ventiladores — 2026-12-06

Equipo: MSI B450-A PRO MAX, ARCTIC Liquid Freezer III Pro 360 A-RGB Rev.2 con tres conexiones independientes, Lian Li O11 Vision Compact, dos P12 Pro inferiores y extracción trasera.

| FanControl | Identificador | Cabecera BIOS probable | Tacómetro | Componente | Evidencia |
|---|---|---|---|---|---|
| #1 | /lpc/nct6797d/control/0 | PUMP1 | SYSFANIN | Bomba probable | ~2780 RPM constantes; no reducir sin confirmar |
| #2 | /lpc/nct6797d/control/1 | CPU1 | CPUFANIN0 | Radiador lateral | Usuario confirma aumento acústico al 100%; V3 activa |
| #3 | /lpc/nct6797d/control/2 | SYS1 | Sin cambio identificado | Desconocido | Casi inaudible al 100% |
| #4 | /lpc/nct6797d/control/3 | SYS2 | AUXFANIN1 | Posible VRM | ~1022 a 2500 RPM; usuario apenas aprecia diferencia acústica |
| #5 | /lpc/nct6797d/control/4 | SYS3 | AUXFANIN2 | Extracción trasera junto a conectores de placa base | Confirmación física/acústica del usuario; ~1125 a 3096 RPM |
| #6 | /lpc/nct6797d/control/5 | SYS4 | AUXFANIN3 | Ventilador inferior próximo a extracción trasera | Confirmación del usuario; ~1254 a 3033 RPM. Segundo inferior no confirmado |
| #7 | /lpc/nct6797d/control/6 | Desconocida | Sin cambio identificado | Desconocido | Usuario no pudo identificarlo porque no hace ruido |

Las cabeceras BIOS son hipótesis basadas en fotografía histórica y correlación de RPM, no inspección del cableado. Ausencia de ruido no demuestra ausencia de ventilador. No asumir que ambos inferiores comparten canal. Mantener #1, #3, #4 y #7 sin cambios hasta identificación suficiente. Próximos candidatos #5 y #6, individualmente y con validación térmica. Tras cada prueba manual deshabilitar control experimental y comprobar que #2 conserva V3 automática. Estado actual de toggles tras últimas pruebas pendiente de comprobación remota.

Referencias: [mapeo inicial](2026-12-06-mapeo-ventiladores.md), [BIOS](referencia-bios.md), [curvas radiador](2026-12-06-curvas-radiador.md), [validación V3](2026-12-06-validacion-v3-repeticion.md).
