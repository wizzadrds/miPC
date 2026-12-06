# Optimización experimental del radiador

FanControl V287. Fan #2 corresponde al radiador según prueba acústica del usuario al 100 %. Fan #1 probable bomba, sin modificar. Solo Fan #2 activo.

| CPU °C | V1 % | V2 % | V3 % |
|---|---:|---:|---:|
|30|65|50|40|
|45|65|50|40|
|50|65|55|50|
|55|70|70|70|
|60|85|85|85|
|65–85|100|100|100|

Histéresis descendente 3 °C, ascendente 0 °C, respuesta subida 1 s y bajada 10 s. Mínimos respectivos 65/50/40 %. Copias locales de configuración original, V1 y V2 funcional. La asignación SelectedFanCurve debe ser objeto con Name, no cadena: un primer intento incorrecto produjo error de lectura y se corrigió antes de activar V1. Tras prueba manual del radiador se restauró Enable=true y ManualControl=false al aplicar V3.

## Muestras preliminares
V1: CPU media 45,7 °C, máxima 54,4 °C, radiador 2108 RPM media, carga CPU 5,9 %. V2: 47,5 °C, máxima 55,1 °C, radiador 1876 RPM, carga 8,4 %. V3: ventana de transición 20:02:36–20:04:34, CPU 41,5/48,4/57,6 °C, radiador 1454/1853,5/2459 RPM, probable bomba 2779,5 RPM media, carga CPU 9,6 %, potencia CPU 34,8 W media. No son muestras equivalentes ni validación definitiva.

Percepción del usuario: V1 menos ruido pero molesto; V2 menos ruido, zumbido leve localizado en radiador; V3 zumbido mucho más leve. Pendiente validación de 10 min reposo y 10 min carga moderada comparable, límite CPU 80 °C y reversión si incremento superior a 3 °C en condiciones equivalentes. No se modificaron BIOS, discos fuera de configuración autorizada ni otros controles.
