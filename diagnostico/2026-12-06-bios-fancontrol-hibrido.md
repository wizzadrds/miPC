# Perfil híbrido BIOS + FanControl

Configuración manual en MSI Hardware Monitor, verificada mediante fotografías antes del reinicio. Temperaturas fuente CPU en curvas activas.

| Conector | Modo | Curva (°C:%) | Subida/bajada | RPM última foto |
|---|---|---|---|---|
| CPU1 | Auto, Smart | 30:30, 50:30, 60:85, 70:100 | 0.3/0.3 s | 1201 |
| PUMP1 | PWM, Smart desactivado, original | Sin cambios | Original | 2783 |
| SYS1 | Sin cambios, no identificado | Sin cambios | Original | 0 |
| SYS2 | PWM fijo | 100% | No aplica | 2463 |
| SYS3 | PWM Smart | 30:55, 55:55, 65:70, 80:100 | 0.7/1.0 s | 1771 |
| SYS4 | PWM Smart | 30:35, 55:35, 65:60, 75:100 | 0.7/1.0 s | 1277 |

Temperaturas última foto BIOS: CPU 27, sistema 29, MOS 33, chipset 32 °C. SYS2 identidad física pendiente. Curvas BIOS simplificadas, no responden a GPU; FanControl conserva V5 y curvas MAX CPU/GPU. Tras reinicio Windows confirma ambos módulos a 3200 MT/s y tarea de inicio automático FanControl-SilentProfile ejecutándose con proceso FanControl iniciado después del arranque. No se ha releído BIOS remotamente ni comprobado RPM posteriores al reinicio: HWiNFO no está ejecutándose y CSV no actualizado. Validación térmica bajo carga pendiente. No se modificaron ajustes remotamente en esta comprobación.
