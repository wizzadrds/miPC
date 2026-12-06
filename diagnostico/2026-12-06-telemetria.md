# Fase 0 — Telemetría

HWiNFO64 8.60-6120. Tras reiniciar la aplicación, la apertura de Global\\HWiNFO_SENS_SM2 en modo lectura sigue fallando (objeto no encontrado). Antes del reinicio también falló el nombre local. No se encontraron interfaces WMI LibreHardwareMonitor/OpenHardwareMonitor disponibles. No se ha modificado el registro ni la configuración de refrigeración.

Última lectura GPU disponible: RTX 5060 Ti 31,11 °C, 16% uso; GTX 1660 SUPER 36,10 °C, 97% uso. Ambas reportan 0% ventilador. No es una línea base de reposo validada.

Pendiente: obtener sensores CPU/VRM y RPM mediante interfaz compartida o CSV autorizado. No escribir archivos locales sin autorización. No iniciar XMP ni ajustes de ventilación hasta completar la línea base.
