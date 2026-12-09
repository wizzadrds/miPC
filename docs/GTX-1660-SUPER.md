# GTX 1660 SUPER — expediente técnico y posibilidades de mejora

**Fecha:** 2026-12-09 · Investigación y diagnóstico de solo lectura. Ningún ajuste aplicado.  
**Objetivo:** aprovechar esta GPU secundaria junto a la RTX 5060 Ti sin sacrificar silencio, estabilidad ni seguridad eléctrica. Distinguir especificaciones verificadas, mediciones de esta unidad, hipótesis y experimentos pendientes.

## 1. Identificación de la unidad instalada

Lectura remota directa de NVIDIA SMI en Windows, 9 de diciembre de 2026. Se omiten identificadores personales, UUID y registros privados.

| Campo | Resultado |
|---|---|
| GPU | NVIDIA GeForce GTX 1660 SUPER |
| PCI ID | 10DE:21C4 |
| Subsystem | 1458:4013 (Gigabyte) |
| VBIOS | 90.16.4D.00.73 |
| Memoria dedicada | 6144 MiB |
| CUDA compute capability | 7.5 (sm_75) |
| Controlador común a ambas GPU | 621.40 |
| CUDA UMD indicada por controlador | 13.5; no demuestra que esté instalado el toolkit |
| Índice SMI en este arranque | 0 (puede cambiar; identificar por nombre/ID/bus) |
| Pantalla activa | No |
| Enlace actual | PCIe 2.0 x1; ancho máximo reconocido x16, generación máxima negociable reportada Gen2 |
| Límite de potencia actual y de fábrica | 125 W |
| Límite mínimo / máximo reportados | 70 W / 150 W |
| Frecuencias máximas informadas (no garantizadas sostenidas) | gráfica/SM 2145 MHz; memoria 7001 MHz; vídeo 1950 MHz |
| Temperatura objetivo del firmware | 83 °C |
| Máxima operativa / ralentización / apagado informados | 91 / 93 / 96 °C; protecciones, no objetivos de uso |
| Sensor de temperatura de VRAM | No disponible en esta consulta |

El identificador de subsistema confirma Gigabyte. La variante comercial **probable** es GTX 1660 SUPER OC 6G (GV-N166SOC-6GD), cuya ficha indica 1830 MHz de boost, dos ventiladores de 90 mm y dimensiones 225,65 × 122,02 × 40,5 mm. Una publicación comunitaria con exactamente los mismos ID y VBIOS indica también 1830 MHz, pero no es prueba de revisión física ni autenticidad del firmware. No confundir con Gaming OC 6G de tres ventiladores (1860 MHz). Confirmar el SKU/revisión de la pegatina, GPU-Z (subvendor, memory type y proveedor de GDDR6) y las versiones de BIOS oficiales antes de cualquier intervención de firmware. El fabricante de memoria (Samsung, Micron, SK hynix u otro) no se ha determinado. No se ha desmontado la tarjeta ni leído/escrito su ROM binaria.

## 2. Estado real: una GTX muy fría y eficiente en reposo

| Lectura | GTX | RTX 5060 Ti |
|---|---:|---:|
| Temperatura inicial | 27,40 °C | 34,51 °C |
| Potencia instantánea | 5,99 W | 15,75 W |
| Ventiladores reportados | 0% | 0% |
| GPU utilizada | 0% | 2% |
| Estado | P8 | P8 |
| VRAM utilizada | 0 MiB | 1420 MiB |
| Frecuencia gráfica | 300 MHz | 465 MHz |
| Memoria | 405 MHz | 405 MHz |
| Pantalla activa | No | Sí |

La consulta posterior dio 27,60 °C y 6,20 W; historial interno de 119 muestras durante 111,36 s: mínimo 5,43 W, máximo 6,34 W, promedio 5,84 W. Las razones de limitación indicaban Idle activo, sin ralentización térmica ni freno de potencia de hardware activos. Los contadores son acumulados, no un ensayo. No se registró temperatura ambiente ni ruido en dBA. Estas lecturas no acreditan estabilidad a plena carga, ni significan que el consumo total en enchufe sea el de las GPU. Si estos 5,84 W fueran constantes durante todo un año 24/7 equivaldrían a unos 51,2 kWh **de GPU**, no a una medición anual del PC. Reducir el límite máximo no asegura bajar más el consumo en P8.

## 3. Arquitectura y capacidades

La familia SUPER salió en octubre de 2019. GPU TU116 (Turing, 12 nm TSMC, 284 mm², ~6,6 mil millones de transistores), 22 SM, 1408 CUDA cores, 88 unidades de textura, 48 ROP, 1,5 MiB de L2. Frecuencia de referencia base 1530 MHz, boost 1785 MHz; el boost real varía con voltaje, carga, temperatura y potencia. Rendimiento FP32 teórico a boost de referencia: 1408 × 2 × 1,785 GHz ≈ 5,03 TFLOPS; no equivale a FPS. 6 GB GDDR6, seis canales de 32 bits, bus total 192 bits, 14 Gb/s por pin y 336 GB/s (14 × 192 / 8). PCI Express 3.0 x16 nativo. Potencia de referencia 125 W. En la variante OC citada, alimentación 1×8 pines y salidas DP/HDMI; verificar la variante física.

| Modelo | CUDA cores | Memoria | Ancho de banda | Potencia ref. |
|---|---:|---|---:|---:|
| GTX 1660 | 1408 | 6 GB GDDR5 | 192 GB/s | 120 W |
| GTX 1660 SUPER | 1408 | 6 GB GDDR6 | 336 GB/s | 125 W |
| GTX 1660 Ti | 1536 | 6 GB GDDR6 | 288 GB/s | 120 W |

La SUPER aumenta un 75% el ancho de banda frente a la 1660 y un 16,7% respecto de la Ti, aunque la Ti tiene más unidades de cálculo. No significa +75% de FPS. Características: DirectX 12 (nivel 12_1), OpenGL 4.6, Vulkan (NVIDIA lista soporte 1.4 con controladores compatibles), CUDA 7.5, NVENC de séptima generación y NVDEC. Carece de RT y Tensor cores; no tiene DLSS nativo ni generación de cuadros DLSS, ni SLI/NVLink. El trazado por shaders si un programa lo admite es mucho menos eficiente que con RT dedicados. NIS y FSR compatibles con GTX en títulos/versiones que lo permitan; no confundir con FSR que exija hardware más reciente. Reflex es específico del juego/controlador. No se convierte en RTX mediante drivers o firmware. Los 16 GB de la RTX y los 6 GB GTX no son una bolsa única de 22 GB de VRAM.

## 4. Cuello de botella PCIe específico de miPC

MSI B450-A PRO MAX: PCI_E1 Gen3 x16 físico; PCI_E4 Gen2 x16 físico pero máximo eléctrico x4. MSI especifica que ocupar PCI_E2, PCI_E3 o PCI_E5 reduce PCI_E4 a x1. Revisar la ubicación real de tarjeta Wi-Fi u otras tarjetas y el manual antes de tocar nada. No se ha comprobado qué dispositivo concreto ocupa qué ranura en esta investigación. Si una tarjeta auxiliar puede ubicarse en una ranura que no comparte esas líneas (validar PCI_E6 en manual y espacio físico), podría recuperarse x4. No desactivar Wi-Fi, cambiar ranuras ni BIOS sin autorización; apagar por completo y desconectar corriente antes de manipular componentes.

| Enlace | Ancho teórico por dirección (antes de overhead de paquetes) |
|---|---:|
| PCIe 2.0 x1 | 0,50 GB/s |
| PCIe 2.0 x4 | 2,00 GB/s |
| PCIe 3.0 x8 (RTX bajo carga en mediciones anteriores) | 7,88 GB/s |
| PCIe 3.0 x16 (GTX en plataforma adecuada) | 15,75 GB/s |

El x4 cuadruplicaría el techo del enlace x1, no los FPS. VRAM interna 336 GB/s no es PCIe; la diferencia importa cuando se transfieren texturas, grandes conjuntos de datos, cuadros entre tarjetas o memoria desbordada. Una tarea CUDA residente puede verse menos afectada. Tres pantallas atendidas por la RTX según configuración previa; GTX sin pantalla activa confirmado hoy. Mantener esta distribución si resulta mejor en pruebas A/B de consumo total, latencia y fluidez. Configuración de gráficos por aplicación de Windows permite indicar GPU; verificar en Administrador de tareas el motor realmente utilizado, pues cada aplicación puede ignorar la sugerencia. No asumir que otra GPU siempre ahorra energía. No mover la RTX a la ranura inferior para enriquecer la GTX.

## 5. Restricción eléctrica prioritaria

Fuente Corsair CV650 no modular; según usuario, actualmente ambas GPU comparten los dos cabezales de un único cable PCIe 6+2. La ficha de la variante CV650 CP-9020236 identifica un solo ramal PCIe de dos cabezales y no la clasifica como preparada para multi-GPU. La revisión exacta de etiqueta de fuente debe confirmarse; no interpretar 650 W de potencia global como capacidad de un solo ramal. La GTX declara 125 W, la RTX 180 W: 305 W de límites de placa combinados; **no equivale a 305 W por el cable**, ya que las ranuras también suministran parte y la distribución/picos son desconocidos. Subir GTX a 150 W elevaría ese total a 330 W. No se ha medido corriente por conector ni margen transitorio. Prioridad: no aumentar límite de potencia, no subir voltaje, no hacer pruebas pesadas simultáneas ni render multi-GPU, ni usar adaptadores SATA/Molex a PCIe. Para cargas simultáneas sostenidas, primero validar una solución de alimentación apta y ramales independientes según fabricante. No abrir la fuente ni intercambiar cables modulares. Un límite reportado por VBIOS es capacidad configurable, no una recomendación eléctrica.

## 6. Catálogo de mejoras por software (reversibles)

| Intervención | Qué modifica / utilidad | Riesgo / decisión |
|---|---|---|
| Perfil de GPU por aplicación | Asignar Discord, navegación y apps ligeras cuando convenga; RTX para juego/diseño | Bajo; confirmar motor y consumo combinado, no forzar globalmente |
| Power limit negativo | Reduce techo de potencia en carga; intervalo de 70–125 W dentro de lo observado | Bajo comparativo; probar solo cargas ligeras GTX, no cambiar RTX; puede bajar rendimiento |
| Undervolt V/F | Reduce voltaje necesario para una frecuencia estable; puede mejorar eficiencia, temperatura o RPM | Inestabilidad si se baja demasiado; ajustar gradual a partir de curva real, no copiar valores de otras tarjetas |
| Underclock de núcleo | Reduce frecuencia máxima, útil en perfil silencioso de trabajo secundario | Baja rendimiento GPU, a veces consumo |
| Underclock de memoria | Puede reducir consumo bajo ciertas cargas; no suele mejorar P8 ya bajo | Puede empeorar ancho de banda; no fijar frecuencia de reposo ni desactivar estados |
| Curva ventiladores | Histéresis y respuesta térmica; utilizar controlador único, mantener fan-stop si funciona | Evitar competir Afterburner/FanControl, oscilaciones y ventilador parado bajo carga |
| Overclock de núcleo | Incrementa frecuencia de shaders y rendimiento si hay margen | No recomendado con cable actual; congelaciones/TDR y calor |
| Overclock de GDDR6 | Aumenta ancho de banda; la memoria puede producir errores o empeorar resultados antes de colgarse | No recomendado en la configuración actual; comprobar errores y rendimiento si cambian condiciones |
| Overvolting / power limit positivo | Mayor techo de voltaje/potencia, posible boost adicional | No permitido en este plan por cableado y objetivo de vida útil |
| Modo energía NVIDIA | Normal/adaptativo y perfiles puntuales, mantener P8 cuando no hay trabajo | No dejar rendimiento máximo global, que puede impedir reposo |
| Drivers | Paquete NVIDIA que admita ambas GPU; Studio vs Game Ready según necesidades | Mantener versión estable; no actualizar por impulso, guardar versión y recuperación |
| Limitar FPS / escalado | Reduce trabajo cuando sobra; FSR/NIS según compatibilidad | Aplicación por juego, no cambios globales ni nuevos perfiles ahora |
| Monitoreo | HWiNFO, NVIDIA SMI, GPU-Z, Afterburner/RTSS, OCCT, 3DMark | Lecturas no equivalen a precisión de instrumentación; no iniciar estrés sin revisar alimentación |

El mínimo de firmware 70 W equivale a 56% del límite nominal de 125 W (44% menos de techo), no a 44% menos de consumo real ni a idéntico rendimiento. No afirmar que el controlador WDDM permite modificarlo por SMI: el rango es informativo, se comprobaría la disponibilidad de slider de Afterburner en una fase autorizada. Un perfil de 100 W (80%) sería un candidato conservador inicial, 85–90 W y 70 W candidatos únicamente si las pruebas demuestran utilidad y no afectan al trabajo. No se establecen mV/MHz finales sin curva real. En una revisión externa de Gigabyte Gaming OC, un OC produjo mejoras del orden de 6–7% en su conjunto de pruebas; es otro modelo y entorno, no una expectativa garantizada ni una receta para esta unidad. El objetivo prioritario es eficiencia, no récords.

## 7. VBIOS, PCB y modificaciones avanzadas

| Posibilidad | Realidad técnica | Clasificación |
|---|---|---|
| Guardar copia de ROM original con GPU-Z si lo permite | Útil para identificación y recuperación, comprobar hash SHA-256 local | Solo lectura, pendiente; no publicar binario |
| Actualización oficial VBIOS | Solo si resuelve un problema y coincide exactamente SKU, revisión, proveedor de memoria, versión y guía oficial | Alto riesgo relativo; no hay necesidad demostrada |
| Cross-flash de otra GTX SUPER | Puede cambiar tabla de potencia, ventiladores, voltajes o timings; PCB y memoria pueden diferir | No recomendado; bloqueo, puertos sin señal, VRM/ventiladores mal configurados |
| Timings/straps de GDDR6 | Ajustes de latencia dependen de chips y firmware; existen experimentos comunitarios/minería | No hay garantía de ganancia gráfica; no usar ROM de minería ni herramientas que evadan validaciones |
| Mod de 6 a 12 GB | Conceptualmente seis chips de 16 Gb podrían sumar 12 GB si el controlador, PCB, direccionamiento y firmware admiten esa densidad; requiere BGA, straps/configuración, entrenamiento y pruebas de memoria | Experimental, sin evidencia fiable para esta revisión concreta; no ofrecer como método confirmado |
| Desbloquear CUDA cores / convertir a 1660 Ti | Mismo linaje de silicio no equivale a unidades accesibles; fusibles/configuración de fabricación y validación | No existe método seguro demostrado para esta unidad |
| Añadir Tensor/RT cores o AV1 | Son bloques físicos ausentes en TU116 | Imposible mediante flash o software |
| Shunt mod / manipulación de corriente | Engaña medición de potencia; puede impedir que protecciones limiten consumo real | Descartado: riesgo eléctrico, especialmente con ramal compartido |
| Mod de voltaje físico, bypass de protecciones, firmware sin firma | Aumenta riesgo de sobrecorriente/sobretemperatura/bloqueo | Descartado |
| Sustituir GPU por otro chip BGA | PCB, alimentación, firmware y encapsulado deben coincidir: no equivale a actualización de CPU | No práctico, no se recomienda |
| Reballing/reflow | Técnica de reparación profesional ante fallo diagnosticado; no mejora rendimiento sano | No abrir ni calentar una tarjeta que funciona |

Los flasheos Turing no se deben tratar como editar un archivo de texto: firmware firmado, compatibilidad del dispositivo y tablas de control son críticos. La variante y revisión no están confirmadas, por lo que ningún ROM alternativo se considera compatible. No se descargó, ejecutó ni flasheó ningún archivo de firmware. Una segunda GPU puede ayudar a recuperar vídeo en un fallo, pero no garantiza recuperación de la GTX; podría requerir programador SPI y reparación profesional.

## 8. Refrigeración, mantenimiento y prolongación de vida

- Estado actual 27–28 °C en reposo y 0% fan: no hay motivo térmico para abrirla ahora. Evaluar temperatura bajo carga controlada y ruido comparables antes de intervenir.
- Limpieza externa con equipo apagado y desconectado; sujetar aspas al soplar, evitar electricidad estática. Comprobar polvo, obstrucción de toma de aire inferior, conectores, tornillos y soporte anti-flexión.
- Pasta térmica: cambiar solo si la diferencia respecto a un baseline equivalente, ruido o hotspot lo justifican. Usar material no conductor apropiado, patrón y presión uniformes. Evitar metal líquido sobre materiales incompatibles o componentes expuestos.
- Thermal pads: no hay espesor confirmado. Medir/referenciar exactamente la variante y compresibilidad; un pad demasiado grueso puede levantar el disipador del núcleo. No asumir que la temperatura VRAM es baja por la lectura del núcleo.
- Ventiladores: reemplazo por piezas compatibles si aparecen holgura, ruido o fallo. Un deshroud con ventiladores PWM de caja, disipador aftermarket o bloque de agua exige compatibilidad física y refrigeración de VRM/VRAM; coste y riesgo no justificables hoy. No desactivar curva de emergencia.
- No modificar voltaje de raíles ni conectores para ganar potencia. Revisar ventilación de la caja y montaje antes de comprar componentes.

## 9. Usos interesantes como GPU secundaria

1. **Vídeo/transcodificación:** NVENC Turing 7.ª generación, un motor; codifica H.264 y HEVC (incluye HEVC 10-bit y B-frames), no AV1. NVDEC descarga decodificación de formatos compatibles; comprobar perfil/códec y resolución en matriz. FFmpeg, HandBrake, OBS (si la ruta de captura lo permite) pueden seleccionar dispositivos; usar RTX para AV1. Transcodificación de un archivo independiente es un candidato más razonable que transferir cada fotograma desde RTX. No iniciar codificación simultánea pesada con juego.
2. **CUDA y aprendizaje:** 6 GB para pequeños kernels, pruebas, inferencia de modelos pequeños cuantizados si el framework conserva sm_75, y cálculo por lotes. FP16/otras operaciones no equivalen a Tensor cores. Elegir dispositivo explícitamente, comprobar soporte de rueda/binario y VRAM, no mezclar modelos grandes ni prometer compatibilidad universal. Mantener controladores y toolkit diferenciados.
3. **Blender/Cycles:** CUDA y potencial OptiX según versión, pero RTX tiene aceleración RT y más VRAM. Cada dispositivo necesita sus datos; no sumar memorias. Blender permite seleccionar ambos, pero por x1, disparidad de velocidad y cableado no se recomienda render doble actual. Una vez resuelto el suministro, comparar RTX sola contra ambas con misma escena y tiempo, no asumir que es más rápido.
4. **OBS/stream:** NVENC ya es un motor separado en la RTX; copiar fotogramas RTX→GTX cuesta ancho de banda y latencia. En esta topología x1 puede empeorar juego/stream. Usar RTX para capturar su propio juego, GTX solo si un ensayo de carga ligera independiente lo justifica.
5. **Generación de cuadros externa / Lossless Scaling:** existe posibilidad dual-GPU en software de terceros. No añade RT/Tensor ni es DLSS; introduce cuadros interpolados y potencial latencia/artefactos, requiere tráfico PCIe. x1 y alimentación lo hacen mal candidato hoy. No comprar ni instalar como parte de esta fase.
6. **GPU de reserva:** diagnóstico de pantallas, usarla temporalmente si la principal falla, y tareas básicas cuando su consumo combinado sea mejor. No conectar monitores a GTX solo por intuición; comparar antes/después, incluyendo memoria a alta frecuencia por refrescos distintos.
7. **Gaming 1080p:** capaz de muchos títulos antiguos/esports, 6 GB limitan texturas modernas; jugar en RTX para máxima calidad como se decidió. No configurar juegos ahora.
8. **IA/edición local, render por lotes, compute independiente:** perfiles pueden separar dispositivos, pero no todas las aplicaciones respetan selección Windows y una tarea en GPU secundaria puede compartir CPU, memoria y potencia. Priorizar RTX si el trabajo es exigente.

## 10. Protocolo experimental propuesto (NO ejecutado)

- Antes de modificar: capturar GPU-Z con identificadores genéricos, SKU/rev de etiqueta, proveedor de memoria, curva V/F de GTX, refresco, estado P8; guardar/restaurar perfiles independientes y confirmar que RTX conserva el perfil previamente validado. No habilitar inicio automático de perfil nuevo hasta validar.
- Baseline A: 3–5 min de reposo y repetición con Discord/navegación; mantener monitores, refrescos, aplicaciones, temperatura ambiente y plan constantes. Carga real ligera únicamente; no usar FurMark, OCCT power test ni carga simultánea mientras persista el cable compartido.
- Perfil B: si hay una necesidad medible, limitar potencia a un valor menor al nominal, sin tocar voltaje ni memoria inicialmente, con autorización. Medir misma tarea 2–3 veces. Separar consumo GTX del total ambas GPU y, si disponible, del enchufe.
- Perfil C: si B mantiene utilidad, explorar undervolt gradual dentro de frecuencia de referencia observada; una variable cada vez. Probar transiciones reposo-carga y retorno P8, menos de 75 °C como objetivo conservador de núcleo del proyecto (no límite de fabricante).
- Criterios de aceptación: sin artefactos, errores aplicación, pantallas negras, reinicios, TDR (Visor de eventos), caídas significativas de fluidez, ventiladores erráticos ni temperatura anormal. Comparar mediana/variabilidad y energía por tarea = W promedio × segundos. Un test breve detecta fallos evidentes, no prueba estabilidad definitiva.
- Si empeora: reset de **GTX seleccionada**, sin reset global que pueda afectar RTX; comprobar estado stock y volver a perfil anterior. En caso de fallo persistente desactivar arranque automático desde entorno seguro según necesidad. Nunca revertir mediante firmware distinto.
- Tras varios ciclos de uso diario sin problemas, guardar perfil con nombre, fecha, parámetros medidos, versión, método de restauración y aplicar al inicio. Verificar tras reinicio autorizado; no reiniciar en esta fase.

Comandos de diagnóstico (solo lectura; el índice 0 fue GTX en esta sesión; validar cada vez):

```powershell
nvidia-smi --query-gpu=index,name,pci.device_id,pci.sub_device_id,vbios_version,driver_version,pcie.link.gen.current,pcie.link.width.current,memory.total,temperature.gpu,fan.speed,power.draw,power.limit,power.default_limit,power.min_limit,power.max_limit,clocks.current.graphics,clocks.current.memory,pstate,utilization.gpu,display_active --format=csv
nvidia-smi -i 0 -q -d TEMPERATURE,CLOCK,POWER,PERFORMANCE
nvidia-smi -i 0 --query-gpu=compute_cap --format=csv
```

Para muestreo en una sesión futura, añadir `-l 1` al primer comando y detener con Ctrl+C. GPU-Z Render Test es útil para verificar ancho de enlace bajo carga, pero no se lanzó hoy. No se han alterado discos, BIOS, drivers, aplicaciones, GPU ni preferencias.

## 11. Prioridad recomendada y pendientes

| Prioridad | Acción futura, si se autoriza | Motivo |
|---|---|---|
| 1 | Identificar modelo/revisión y proveedor GDDR6 sin desmontar | Evita errores de compatibilidad |
| 2 | Verificar ocupación PCI_E2/3/5; estudiar x4 sin perjudicar RTX | Ganancia potencial de enlace 4× |
| 3 | Comparar tareas ligeras reales y eficiencia GTX/RTX | P8 de ~6 W ya excelente |
| 4 | Perfil GTX de bajo consumo, pruebas sin cargas simultáneas | Silencio y vida útil |
| 5 | Evaluar afectación de cableado con fabricante antes de trabajo doble intenso | Restricción principal |
| 6 | Mantenimiento físico solo si evidencia de deterioro | Evita riesgo innecesario |
| Descartado ahora | Flash, shunt, 12 GB BGA, OC agresivo, overvolt y render doble intenso | Riesgo mayor que beneficio |

**Conclusión:** La GTX no muestra problemas de reposo. El mayor margen del conjunto no es necesariamente subir MHz, sino recuperar ancho de enlace donde sea posible y darle tareas útiles sin disparar consumo/ruido. Su límite mínimo deja margen para perfiles eficientes de carga. El techo de 150 W es un dato de firmware, no una invitación a utilizarlo. Investigación completada; resultados de optimización y autenticidad exacta de ROM/componente pendientes de validar, no se presentan como hechos.

## 12. Fuentes consultadas

- NVIDIA, [comparativa oficial GeForce](https://www.nvidia.com/es-es/geforce/graphics-cards/compare/) (especificaciones, funciones y potencia de referencia).
- Gigabyte, [GTX 1660 SUPER OC 6G](https://www.gigabyte.com/es/Graphics-Card/GV-N166SOC-6GD/sp) y [soporte de esa variante](https://www.gigabyte.com/es/Graphics-Card/GV-N166SOC-6GD/support); [Gaming OC](https://www.gigabyte.com/eu/Graphics-Card/GV-N166SGAMING-OC-6GD/sp) para diferenciar modelos. No certifican SKU exacto de la unidad.
- MSI, [B450-A PRO MAX](https://www.msi.com/Motherboard/B450-A-PRO-MAX/Specification) (restricción de ranuras).
- Corsair, [CV650 CP-9020236-EU](https://www.corsair.com/es/es/p/psu/cp-9020236-eu/cv-series-cv650-650-watt-80-plus-bronze-certified-psu-cp-9020236-eu) (cableado, revisión y clasificación multi-GPU).
- NVIDIA, [matriz NVENC/NVDEC](https://developer.nvidia.com/video-encode-decode-support-matrix), [CUDA compute capability](https://developer.nvidia.com/cuda-gpus), [Vulkan](https://developer.nvidia.com/vulkan-driver), [NVIDIA SMI](https://docs.nvidia.com/deploy/nvidia-smi/index.html).
- HEXUS, [análisis GTX 1660 SUPER Gaming OC](https://m.hexus.net/tech/reviews/graphics/136013-gigabyte-geforce-gtx-1660-super-gaming-oc/) (comparativa de arquitectura). Tom's Hardware, [análisis de lanzamiento](https://www.tomshardware.com/reviews/evga-nvidia-geforce-gtx_1660_super-sc-ultra) (silicio y memoria).
- KitGuru, [review Gaming OC](https://www.kitguru.net/components/graphic-cards/dominic-moass/gigabyte-gtx-1660-super-gaming-oc-6g-review/all/1/) (ejemplo externo de OC; no extrapolar).
- MSI, [guía Afterburner](https://es.msi.com/support/technical_details/VGA_MSI_Utility_AfterBurner) y [OC/UV](https://latam.msi.com/blog/msi-afterburner-overclocking-undervolting-guide).
- Blender, [manual de render GPU](https://docs.blender.org/manual/en/latest/render/cycles/gpu_rendering.html).
- OBS, [hardware encoding](https://obsproject.com/kb/hardware-encoding) y [discusión sobre costes de transferencia entre GPU](https://obsproject.com/forum/threads/unable-to-use-2nd-gpu-for-recording.118730/) (comunitaria).
- Microsoft, [preferencias gráficas por aplicación](https://devblogs.microsoft.com/directx/navigating-the-redesigned-graphics-settings-page/).
- Lossless Scaling, [guía comunitaria dual GPU](https://sageinfinity.github.io/docs/Guides/DualGPUGuide) (posibilidad de experimento, no resultados de este equipo).
- DxO, [publicación comunitaria con el mismo identificador y VBIOS](https://forum.dxo.com/t/pureraw4-stalls-after-running-once/37403) (pista de identificación, no fuente de autenticación).
- [TechPowerUp VBIOS database](https://www.techpowerup.com/vgabios/) (recurso para cotejo posterior, no se ha verificado un binario compatible).
