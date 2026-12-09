# Escalón 1 — Software reversible GTX 1660 SUPER

**Fecha:** 2026-12-09 · Autorizado expresamente por el usuario. Resultado: ensayos completados hasta el límite seguro, sin ganancia demostrada; se vuelve al escalón 0. No reinicios, no flash, no instalación ni cambios persistentes. No se toca la RTX ni se cambia su PCIe. No se modifican discos. Referencia: [baseline.md](baseline.md), [expediente técnico](GTX-1660-SUPER.md).

## 1. Ficha inicial y control remoto
Remote Commander → PowerShell → NVIDIA SMI y Python 3.12 instalados. GTX identificada siempre por nombre y bus 00000000:25:00.0 / PCI 21C4; RTX 00000000:29:00.0 / 2D04. Inicial: GTX 27,5 °C, 6,41 W, 125 W límite, P8, 300/405 MHz, 0% utilización, sin pantalla activa. RTX 33,8 °C, 14,12 W, 180 W, P8, pantalla activa.

Afterburner ya ejecutándose en sesión interactiva, ventana oculta. Se intentó restaurar la ventana (ShowWindowAsync), pero no se obtuvo foco; PrintWindow devolvió imagen negra. No se hicieron clics a ciegas. Se localizaron SDK\Include\MACMSharedMemory.h y MAHMSharedMemory.h, y ejemplos oficiales de la instalación. Se pudo leer el control compartido MACM versión 2.3 con mutex de acceso y validar los dos IDs GPU; no se escribió en esa memoria. Se identificó que el comando FLUSH de ejemplo copia el snapshot completo y la RTX está marcada internamente como sincronizable; aunque la bandera global Sync está desactivada, no se puede garantizar que una aplicación global no reaplique la RTX. Por esa razón se descartó esa vía de escritura y no se modificaron los archivos de perfil.

Lectura MACM GTX: 127 puntos V/F, offset de núcleo y memoria cero, sin bloqueo de punto, PL 100% (rango 56–120%), térmico 83 °C (65–90), ventilador auto. Offset hash SHA-256 (pares voltaje/offset) inicial y final GTX: dd087acfe07da553e1695f4248fcab9278f5a671bea951cae93b007304b74a77. RTX: b844c1021d1f064e4b4c4b299d8e19894be9cfcdd6f4e96a23072cc237ed86d8, idéntico al inicio y final. Son hashes de pares de curva reportados por Afterburner, no de ROM ni garantía de telemetría de V/F instantánea.

| Punto V/F GTX leído | Frecuencia | Offset |
|---:|---:|---:|
| 850 mV | 1770 MHz | 0 |
| 875 mV | 1815 MHz | 0 |
| 900 mV | 1845 MHz | 0 |
| 925 mV | 1890 MHz | 0 |
| 950 mV | 1920 MHz | 0 |
| 975 mV | 1950 MHz | 0 |
| 1000 mV | 1965 MHz | 0 |
| 1050 mV | 2010 MHz | 0 |

Esto es la curva leída desde el SDK, no una medición de voltaje/frecuencia bajo carga. MAHM expone potencia, uso, clocks y temperatura pero no fuente activa de voltaje para esta GPU; NVIDIA SMI tampoco. No se inventan voltajes ni se aplica una curva personalizada a ciegas. El API NVML antiguo GetGpcClkVfOffset/GetMemClkVfOffset devuelve Not Supported; API nueva nvmlDeviceGetClockOffsets sí devuelve éxito en P0 y P2, núcleo 0 MHz (rango informado -1000/+1000), memoria 0 MHz (-2000/+6000). Solo se estudian offsets mínimos de núcleo (+15, +30), nada de OC memoria, sobrevoltaje ni límites positivos. El control de potencia por bus con SMI funcionó: 125→100 W, RTX siguió en 180 W. El control térmico SMI -gtt funcionó 83→75→83 °C, verificado por consulta; no se retiene ya que las cargas breves no alcanzaron ese objetivo y no existe evidencia de beneficio térmico en uso real.

## 2. Diseño de pruebas y seguridad
Se mantienen las restricciones de la Corsair CV650 y cable compartido: sin carga prolongada ni GPU dobles deliberadas, sin mayor límite que 125 W de origen. Se redujo a 100 W para offsets. Python llama NVML por ID de bus y verifica nombre. Monitorización/guardas entre lotes: GTX <65 °C y <110 W de lectura instantánea; RTX <65 °C, <30 W y <25% utilización; no son límites eléctricos garantizados ni medición de transitorios. Los lotes duran milisegundos, pausa ~280 ms, ejecución total 4–5 s por perfil. Se comprueba una palabra VRAM y un elemento del resultado aritmético. No prueba exhaustiva de memoria, estabilidad de juego, ni imágenes/artifacts. CUDA_CACHE_DISABLE=1 para desactivar su caché de compilación durante el proceso; sin ficheros de benchmark en disco. No se crean ajustes de arranque.

Se realizó primero una serie dentro de un único contexto CUDA. Las primeras muestras 100 W A y 125 W fueron comparables (138,87 y 139,17 GB/s); al pasar a 100 W B se desplomó a 4,96 GB/s, clocks 300/405 MHz o 375/405, y offsets posteriores permanecieron en reposo. El rendimiento no es comparable (estado de energía distinto). No atribuimos esa caída al OC; se revirtió a 0 y 125 W. Se diseñó entonces una nueva prueba por cada contexto independiente, con calentamiento al principio de cada lote y 7 medidas de 10 (3 descartadas).

## 3. Comparación válida de microcargas
CUDA copia 64 MiB interno VRAM, media de 6 copias por muestra; kernel FP32 sintético de 32768 hilos, 4096 iteraciones y cuatro operaciones por iteración, promedio de 12 lanzamientos por medida. Se comparan tiempos propios del mismo kernel, no TFLOPS ni FPS. El benchmark ampliado cambia metodología respecto a escalón 0, por ello se usa control contemporáneo 125 W/0 MHz y no se presenta la diferencia frente a 134,85 GB/s como mejora de hardware.

| Perfil | VRAM útil mediana GB/s | Kernel mediana ms (menos es mejor) | Rendimiento kernel vs control | Memoria vs control |
|---|---:|---:|---:|---:|
| 125 W / 0 | 144,67 | 0,2671 | referencia | referencia |
| 100 W / 0 | 144,55 | 0,2664 | +0,26% | -0,08% |
| 100 W / P0 +15 MHz | 144,63 | 0,2661 | +0,38% | -0,03% |
| 100 W / P0 +30 MHz | 144,56 | 0,2652 | +0,72% | -0,08% |
| 100 W / P2 +15 MHz | 144,56 | 0,2657 | +0,53% | -0,08% |

El offset P0 +30 verificó además que CUDA estaba realmente en P2; por ello se probó P2 +15 por separado. Respecto al control de 100 W, P2 +15 solo +0,26% kernel, P0 +30 +0,45%, menores que el umbral práctico de 3% y de la variabilidad observada. Todos conservaron ~1530 MHz gráfico y 6801 MHz de memoria en lecturas posteriores de NVML. No hay evidencia de frecuencia efectiva superior ni de mayor rendimiento real, aunque el API confirmó escritura del offset solicitado y lectura posterior. La integridad de muestra fue correcta en todos. No se subió más el offset. Temperatura GTX posterior a muestras 29–30 °C, potencia post-muestra ~22,5–25,1 W; RTX ~15–20 W y 34–35 °C. No medimos máximo instantáneo durante kernel ni dBA. 100 W reduce 20% techo pero no demuestra ahorro bajo carga real porque prueba consume mucho menos que el límite.

## 4. Restauración y ficha final
- NVML offsets GPU y memoria, P0/P2 ambos 0 MHz en GTX. Potencia 125 W. Objetivo térmico 83 °C. Ventilador 0% reposo y automático, P8 300/405 MHz, 28,2 °C, 6,05 W, PCIe Gen2 x1.
- RTX 180 W; P8, 34,62 °C, 15,70 W, 382/405 MHz, 0% fan, PCIe Gen1 x8 en reposo, pantalla activa. Los offsets NVML P0/P2 reportan 0 en ambas (no equivalen a los offsets de curva por punto del Afterburner). Curva por puntos RTX conservó exactamente el hash antes/después, mismo perfil y límites reportados. No se ejecutó carga CUDA en RTX ni se escribió en ella.
- Consulta de eventos System desde 18:18:00 filtrando nvlddmkm, Display y WHEA-Logger: 0 resultados. No acredita estabilidad extensa y no se pudo inspeccionar artifacts visuales.
- Ningún perfil de OC retenido ni guardado para inicio automático. No se ha tocado firmware ni firmware de placa; no se han cambiado discos ni archivos de configuración en PC.

**Decisión:** se detiene escalón 1 sin ganancia material medible y queda configuración previa. Límite térmico y power limit individual sí controlables; curva V/F de fábrica identificada. Personalizar punto por punto y verificar voltaje/carga 3D aún pendiente técnicamente: no se pudo controlar GUI de Afterburner ni garantizar aislamiento con su FLUSH global. No se considera agotado todo margen de la GTX; el benchmark es de microcarga y no representa boost 3D. No procede escalón 2 de elevar PL ni pruebas sostenidas de GPU doble mientras no se resuelva la alimentación compartida; la ficha Corsair CV650 indica un único ramal PCIe de dos conectores y no preparado para multi-GPU. La RTX se conserva como prioridad. Ningún reinicio requerido.

## 5. Registro reproducible
Control por SMI: `nvidia-smi -i 00000000:25:00.0 -pl 100` (restauración 125) y `-gtt 75` (restauración 83). Confirmación obligatoria por nombre, bus y lecturas actualizadas. No reproducir sin revisar bus y condiciones eléctricas. El script de ensayo fue ejecutado mediante PowerShell here-string piped a Python. Datos brutos de las líneas relevantes (sin información personal):

```text
s1benchpoll
100W_offset0_A memory_GBs [139.27, 139.07, 138.66, 139.05, 138.68, 128.27] median 138.87 core_ms [0.2801, 0.2819, 0.3153, 0.3166, 0.3125, 0.2804] median 0.2972 post_samples [((28, 22.87, 1530, 6801, 4), (34, 15.868, 510, 405, 5)), ((28, 22.999, 1530, 6801, 4), (34, 15.862, 510, 405, 4)), ((29, 22.84, 1530, 6801, 4), (34, 15.941, 630, 405, 4)), ((29, 22.909, 1530, 6801, 4), (34, 15.862, 495, 405, 4)), ((29, 22.956, 1530, 6801, 0), (34, 15.807, 502, 405, 4)), ((29, 22.876, 1530, 6801, 0), (34, 15.731, 495, 405, 4))] integrity OK
125W_offset0 memory_GBs [136.11, 139.09, 126.48, 139.66, 139.25, 139.37] median 139.17 core_ms [0.314, 0.3149, 0.3509, 0.3143, 0.3162, 0.2928] median 0.3146 post_samples [((29, 23.038, 1530, 6801, 0), (34, 15.726, 525, 405, 4)), ((29, 22.985, 1530, 6801, 0), (34, 15.704, 510, 405, 3)), ((29, 22.938, 1530, 6801, 0), (34, 15.818, 532, 405, 4)), ((29, 23.009, 1530, 6801, 0), (34, 15.789, 517, 405, 4)), ((29, 22.97, 1530, 6801, 0), (34, 15.742, 495, 405, 4)), ((29, 22.956, 1530, 6801, 0), (34, 15.731, 517, 405, 4))] integrity OK

s1benchpoll2
100W_offset0_B memory_GBs [4.96, 4.96, 4.96, 4.97, 4.98, 4.89] median 4.96 core_ms [1.1152, 1.1163, 1.1236, 1.1196, 1.4856, 2.5552] median 1.1216 post_samples [((28, 6.43, 375, 405, 0), (34, 15.651, 510, 405, 4)), ((28, 6.142, 375, 405, 0), (34, 15.607, 495, 405, 4)), ((28, 5.965, 375, 405, 4), (35, 16.266, 502, 810, 9)), ((28, 5.994, 375, 405, 4), (34, 16.116, 607, 810, 2)), ((27, 5.859, 375, 405, 4), (34, 16.091, 562, 810, 5)), ((27, 5.954, 300, 405, 4), (34, 15.82, 615, 810, 18))] integrity OK
100W_offset15 memory_GBs [4.89, 4.87, 4.87, 4.88, 4.86, 4.87] median 4.87 core_ms [2.5445, 2.5502, 2.537, 2.5398, 2.5466, 2.5426] median 2.5436 post_samples [((27, 5.323, 300, 405, 2), (35, 15.874, 675, 810, 2)), ((27, 5.654, 300, 405, 5), (35, 15.69, 630, 810, 2)), ((27, 5.529, 300, 405, 5), (35, 15.651, 645, 810, 3)), ((27, 5.972, 300, 405, 5), (35, 15.643, 630, 810, 3)), ((27, 5.688, 300, 405, 5), (35, 15.533, 577, 810, 3)), ((27, 7.342, 300, 405, 5), (34, 15.391, 517, 810, 2))] integrity OK

s1benchpoll3
100W_offset30 memory_GBs [4.89, 4.88, 4.88, 4.88, 4.88, 4.86] median 4.88 core_ms [2.8898, 2.8876, 2.541, 2.9517, 2.57, 2.5449] median 2.7288 post_samples [((27, 7.067, 300, 405, 3), (35, 16.385, 577, 405, 7)), ((27, 5.942, 300, 405, 3), (34, 16.044, 540, 405, 4)), ((27, 5.992, 300, 405, 3), (34, 16.217, 495, 405, 4)), ((27, 5.823, 300, 405, 5), (35, 16.178, 502, 405, 4)), ((27, 5.694, 300, 405, 5), (34, 16.106, 517, 405, 4)), ((27, 6.045, 300, 405, 5), (35, 16.305, 645, 405, 5))] integrity OK
restored 0 125000 RTX 0 180000

fresh125end
125W_offset0 memory_GBs [144.67, 144.76, 144.71, 144.34, 143.91, 144.7, 144.34] median 144.67 core_ms [0.2673, 0.2671, 0.2657, 0.2667, 0.2641, 0.2671, 0.2673] median 0.2671 post_samples [((29, 23.336, 1530, 6801, 5), (35, 19.86, 1080, 7001, 3)), ((29, 23.439, 1530, 6801, 5), (35, 18.028, 1005, 7001, 3)), ((29, 23.672, 1530, 6801, 5), (35, 18.094, 982, 7001, 3)), ((29, 23.569, 1530, 6801, 5), (35, 18.077, 945, 810, 7)), ((29, 24.491, 1530, 6801, 3), (35, 18.42, 1027, 810, 9)), ((29, 25.07, 1530, 6801, 3), (35, 18.272, 915, 810, 6)), ((29, 23.727, 1530, 6801, 3), (35, 18.269, 900, 810, 10))] integrity OK
restored 0 125000 RTX 0 180000

fresh100end
100W_offset0 memory_GBs [144.55, 144.88, 144.64, 144.46, 144.47, 144.87, 144.4] median 144.55 core_ms [0.2674, 0.2645, 0.2667, 0.2664, 0.266, 0.2649, 0.2673] median 0.2664 post_samples [((29, 23.619, 1530, 6801, 4), (35, 15.882, 555, 405, 2)), ((29, 24.431, 1530, 6801, 4), (35, 16.132, 705, 810, 3)), ((29, 23.281, 1530, 6801, 2), (35, 16.216, 585, 405, 3)), ((29, 23.095, 1530, 6801, 2), (35, 16.727, 720, 405, 4)), ((29, 23.013, 1530, 6801, 2), (35, 16.748, 540, 405, 4)), ((29, 22.903, 1530, 6801, 2), (35, 16.791, 555, 405, 4)), ((29, 23.034, 1530, 6801, 3), (35, 16.516, 532, 405, 4))] integrity OK
restored 0 125000 RTX 0 180000

fresh15end
100W_offset15 memory_GBs [144.78, 144.97, 144.63, 143.83, 144.04, 144.56, 144.97] median 144.63 core_ms [0.2632, 0.2642, 0.2669, 0.2649, 0.2665, 0.2661, 0.2696] median 0.2661 post_samples [((29, 22.701, 1530, 6801, 6), (35, 16.427, 532, 405, 5)), ((29, 22.717, 1530, 6801, 6), (35, 16.469, 540, 405, 9)), ((29, 22.752, 1530, 6801, 6), (35, 16.62, 600, 405, 8)), ((29, 23.0, 1530, 6801, 2), (35, 16.734, 630, 405, 9)), ((29, 22.958, 1530, 6801, 2), (35, 17.077, 757, 810, 6)), ((29, 22.793, 1530, 6801, 2), (35, 16.808, 592, 405, 6)), ((29, 22.917, 1530, 6801, 2), (35, 16.637, 585, 405, 4))] integrity OK
restored 0 125000 RTX 0 180000

fresh30end
100W_offset30 memory_GBs [144.51, 145.15, 144.99, 144.49, 144.56, 144.05, 144.62] median 144.56 core_ms [0.2656, 0.2631, 0.2655, 0.2651, 0.2653, 0.2652, 0.263] median 0.2652 post_samples [((29, 22.708, 1530, 6801, 3, 2), (35, 16.498, 525, 405, 7, 8)), ((29, 22.626, 1530, 6801, 3, 2), (35, 16.403, 577, 405, 4, 8)), ((29, 22.575, 1530, 6801, 3, 2), (35, 16.4, 562, 405, 7, 8)), ((29, 22.514, 1530, 6801, 3, 2), (35, 16.511, 592, 405, 5, 8)), ((29, 22.72, 1530, 6801, 3, 2), (35, 16.67, 577, 405, 6, 8)), ((29, 22.777, 1530, 6801, 2, 2), (35, 16.653, 532, 405, 6, 8)), ((29, 22.773, 1530, 6801, 2, 2), (35, 16.604, 562, 405, 5, 8))] integrity OK
restored 0 125000 RTX 0 180000

freshP215end
100W_offset15 memory_GBs [144.79, 144.56, 144.7, 144.57, 144.35, 144.44, 144.56] median 144.56 core_ms [0.2653, 0.2674, 0.2675, 0.2657, 0.2648, 0.2654, 0.2661] median 0.2657 post_samples [((29, 22.967, 1530, 6801, 4, 2), (35, 16.398, 832, 810, 5, 5)), ((29, 22.97, 1530, 6801, 4, 2), (35, 16.799, 817, 405, 6, 8)), ((29, 22.84, 1530, 6801, 2, 2), (35, 17.112, 585, 405, 6, 8)), ((30, 22.94, 1530, 6801, 2, 2), (35, 17.153, 562, 405, 7, 8)), ((30, 22.972, 1530, 6801, 2, 2), (35, 17.571, 855, 810, 10, 5)), ((30, 23.194, 1530, 6801, 2, 2), (35, 17.661, 832, 810, 8, 5)), ((30, 23.375, 1530, 6801, 3, 2), (35, 17.79, 847, 810, 6, 5))] integrity OK
restored 0 125000 RTX 0 180000
```

Script de la variante final P2 +15; otros ensayos usan TARGET_PL=125/100, TARGET_OFFSET=0/15/30 y ps=0 para los ensayos P0. Es registro histórico, no una recomendación de ejecución indiscriminada:

```python
import ctypes as c, os, time, statistics as st
os.environ["CUDA_CACHE_DISABLE"]="1"
n=c.CDLL("nvml.dll");n.nvmlErrorString.restype=c.c_char_p
def nv(fn,*args):
 r=getattr(n,fn)(*args)
 if r: raise RuntimeError(fn+":"+n.nvmlErrorString(r).decode())
nv("nvmlInit_v2")
def handle(bus,expected):
 h=c.c_void_p();nv("nvmlDeviceGetHandleByPciBusId_v2",bus,c.byref(h))
 b=c.create_string_buffer(96);nv("nvmlDeviceGetName",h,b,len(b));assert expected in b.value;return h
gt=handle(b"00000000:25:00.0",b"GTX 1660 SUPER")
rt=handle(b"00000000:29:00.0",b"RTX 5060 Ti")
def get(fn,h,*args):
 v=c.c_uint();nv(fn,h,*args,c.byref(v));return v.value
class Util(c.Structure): _fields_=[("gpu",c.c_uint),("memory",c.c_uint)]
def tele(h):
 u=Util();nv("nvmlDeviceGetUtilizationRates",h,c.byref(u))
 return (get("nvmlDeviceGetTemperature",h,0),get("nvmlDeviceGetPowerUsage",h)/1000,get("nvmlDeviceGetClockInfo",h,0),get("nvmlDeviceGetClockInfo",h,2),u.gpu,get("nvmlDeviceGetPerformanceState",h))
def guard():
 a=tele(gt);b=tele(rt)
 if not (a[0]<65 and a[1]<110 and b[0]<65 and b[1]<30 and b[4]<25): raise RuntimeError("guard: "+str((a,b)))
 return a,b
class O(c.Structure): _fields_=[("version",c.c_uint),("type",c.c_uint),("pstate",c.c_uint),("offset",c.c_int),("min",c.c_int),("max",c.c_int)]
def off(h,typ=0,ps=2):
 x=O(c.sizeof(O)|(1<<24),typ,ps,0,0,0);nv("nvmlDeviceGetClockOffsets",h,c.byref(x));return x
def setoff(v):
 x=off(gt);assert 0<=v<=30 and x.min<=v<=x.max
 x.offset=v;nv("nvmlDeviceSetClockOffsets",gt,c.byref(x));assert off(gt).offset==v
 print("confirmed GTX P2 offset",v,flush=True)
def pl(w):
 assert w in (100,125);nv("nvmlDeviceSetPowerManagementLimit",gt,c.c_uint(w*1000));assert get("nvmlDeviceGetPowerManagementLimit",gt)==w*1000
 print("confirmed GTX power limit",w,flush=True)

TARGET_PL=100;TARGET_OFFSET=15
assert off(gt).offset==0 and get("nvmlDeviceGetPowerManagementLimit",gt)==125000
try:
 guard()
 if TARGET_PL!=125:pl(TARGET_PL)
 if TARGET_OFFSET:setoff(TARGET_OFFSET)
 time.sleep(.8)
 d=c.WinDLL("nvcuda.dll")
 def cu(fn,*args):
  r=getattr(d,fn)(*args)
  if r: raise RuntimeError(fn+":"+str(r))
 cu("cuInit",0);cnt=c.c_int();cu("cuDeviceGetCount",c.byref(cnt));dev=None
 for i in range(cnt.value):
  x=c.c_int();cu("cuDeviceGet",c.byref(x),i);nm=c.create_string_buffer(128);cu("cuDeviceGetName",nm,128,x)
  if b"GTX 1660 SUPER" in nm.value: dev=x
 assert dev is not None
 ctx=c.c_void_p();cu("cuDevicePrimaryCtxRetain",c.byref(ctx),dev);cu("cuCtxSetCurrent",ctx)
 N=64*1024*1024;a=c.c_uint64();b=c.c_uint64()
 cu("cuMemAlloc_v2",c.byref(a),c.c_size_t(N));cu("cuMemAlloc_v2",c.byref(b),c.c_size_t(N))
 e=c.c_void_p();f=c.c_void_p();cu("cuEventCreate",c.byref(e),0);cu("cuEventCreate",c.byref(f),0)
 cu("cuMemsetD32_v2",a,0x12345678,c.c_size_t(N//4));cu("cuCtxSynchronize")
 ptx=b"""
 .version 6.4
 .target sm_75
 .address_size 64
 .visible .entry test(.param .u64 out) {
 .reg .pred %p;
 .reg .b32 %r<5>;
 .reg .b64 %rd<4>;
 .reg .f32 %f<5>;
 ld.param.u64 %rd1,[out];
 mov.u32 %r1,%ctaid.x;
 mov.u32 %r2,%tid.x;
 mad.lo.u32 %r3,%r1,128,%r2;
 cvt.rn.f32.u32 %f1,%r3;
 mov.f32 %f2,0f00000000;
 mov.f32 %f3,0f00000000;
 mov.f32 %f4,0f00000000;
 mov.u32 %r4,4096;
 L:
 fma.rn.f32 %f1,%f1,0f3f800000,0f3f800000;
 fma.rn.f32 %f2,%f2,0f3f800000,0f40000000;
 fma.rn.f32 %f3,%f3,0f3f800000,0f40400000;
 fma.rn.f32 %f4,%f4,0f3f800000,0f40800000;
 sub.u32 %r4,%r4,1;
 setp.ne.u32 %p,%r4,0;
 @%p bra L;
 add.f32 %f1,%f1,%f2;
 add.f32 %f1,%f1,%f3;
 add.f32 %f1,%f1,%f4;
 mul.wide.u32 %rd2,%r3,4;
 add.u64 %rd3,%rd1,%rd2;
 st.global.f32 [%rd3],%f1;
 ret;
 }
 """
 mod=c.c_void_p();kernel=c.c_void_p();cu("cuModuleLoadData",c.byref(mod),c.c_char_p(ptx));cu("cuModuleGetFunction",c.byref(kernel),mod,b"test")
 args=(c.c_void_p*1)(c.cast(c.byref(b),c.c_void_p))
 def timeop(op):
  cu("cuEventRecord",e,c.c_void_p());op();cu("cuEventRecord",f,c.c_void_p());cu("cuEventSynchronize",f);ms=c.c_float();cu("cuEventElapsedTime",c.byref(ms),e,f);return ms.value
 def copy():cu("cuMemcpyDtoDAsync_v2",b,a,c.c_size_t(N),c.c_void_p())
 def compute():cu("cuLaunchKernel",kernel,256,1,1,128,1,1,0,c.c_void_p(),args,c.c_void_p())
 def trial(label):
  copies=[];cores=[];records=[]
  for i in range(10):
   guard()
   for _ in range(4): compute()
   cu("cuCtxSynchronize")
   cm=timeop(lambda:[copy() for _ in range(6)])/6;check=c.c_uint32();cu("cuMemcpyDtoH_v2",c.byref(check),b,c.c_size_t(4));assert check.value==0x12345678
   km=timeop(lambda:[compute() for _ in range(12)])/12;val=c.c_float();cu("cuMemcpyDtoH_v2",c.byref(val),b,c.c_size_t(4));assert val.value==40960.0, val.value
   ta,tb=guard()
   if i>=3: copies.append(N/1e6/cm);cores.append(km);records.append((ta,tb))
   time.sleep(.28)
  print(label,"memory_GBs", [round(x,2) for x in copies],"median",round(st.median(copies),2),"core_ms",[round(x,4) for x in cores],"median",round(st.median(cores),4),"post_samples",records,"integrity OK",flush=True)
  return st.median(copies),st.median(cores)
 

 assert off(gt).offset==TARGET_OFFSET and get("nvmlDeviceGetPowerManagementLimit",gt)==TARGET_PL*1000
 trial(str(TARGET_PL)+"W_offset"+str(TARGET_OFFSET))
finally:
 if off(gt).offset!=0: setoff(0)
 if get("nvmlDeviceGetPowerManagementLimit",gt)!=125000:pl(125)
 print("restored",off(gt).offset,get("nvmlDeviceGetPowerManagementLimit",gt),"RTX",off(rt).offset,get("nvmlDeviceGetPowerManagementLimit",rt),flush=True)
 nv("nvmlShutdown")

```

## 6. Fuentes
- [SDK NVML, comandos](https://docs.nvidia.com/deploy/nvml-api/latest/api/group__nvmlDeviceCommands.html), [consultas](https://docs.nvidia.com/deploy/nvml-api/latest/api/group__nvmlDeviceQueries.html), [estructura ClockOffset](https://docs.nvidia.com/deploy/nvml-api/620/api/structnvmlClockOffset__v1__t.html).
- [NVIDIA SMI](https://docs.nvidia.com/deploy/nvidia-smi/).
- [Guía MSI de Afterburner](https://www.msi.com/support/technical_details/VGA_MSI_Utility_AfterBurner) y SDK incluido en instalación local (MACM y MAHM).
- [Corsair CV650](https://www.corsair.com/es/es/p/psu/cp-9020236-eu/cv-series-cv650-650-watt-80-plus-bronze-certified-psu-cp-9020236-eu). 


## 7. Ampliación: longevidad y eficiencia (2026-12-09)
El usuario prioriza no acortar la vida útil. Se descartan aumento de voltaje, power limit por encima de 125 W, modificación de protecciones y firmware de rendimiento. Sin garantía de longevidad absoluta. Se explora exclusivamente reducción de techo de potencia con clocks/voltaje de fábrica. Prueba anterior adaptada a 240 lanzamientos CUDA por lote (aprox. 63 ms de kernel acumulado), 750 ms de pausa, 7 muestras válidas previstas por perfil; contexto nuevo, guardas de ambas GPU, restauración automática. No es estrés sostenido. No se toca la RTX.
| Techo | Memoria útil mediana GB/s | Kernel ms | Temperatura posterior a muestras | Potencia posterior muestreada |
|---|---:|---:|---:|---:|
| 100 W | 144,47 | 0,2625 | 29 °C | 22,18–32,12 W |
| 85 W | 144,56 | 0,2626 | 29–30 °C | 17,26–29,46 W |
| 70 W | 144,49 | 0,2626 | 30 °C | 19,55–30,93 W |
Integridad de muestra correcta. Primer ensayo 85 W abortó automáticamente al detectar RTX al 48% de utilización (17,67 W); se restauró GTX a 125 W/0 MHz. Se reintentó al regresar la RTX al reposo. Segundo ensayo 85 W y ensayo 70 W completados con guardas. Variabilidad puntual por cambios P-state: no se descarta ninguna muestra de las siete y se usa mediana. Con 70 W se reduce 44% el máximo permitido frente a 125 W, no consumo real medido; carga muy por debajo de los límites, por tanto no acredita rendimiento de carga pesada, ahorro energético real ni mayor vida útil. Candidato de bajo consumo para tareas básicas, no perfil permanente. Por la regla de no retener ajustes sin ventaja inequívoca se restauró configuración inicial, sin persistencia. Verificación final GTX 28,8 °C, 5,99 W, P8, 0% GPU/fan, 125 W; RTX 34,35 °C, 16,44 W, P8, 180 W, 0% fan. No reinicios, no firmware, no OC. Escalón 2 de aumentar potencia descartado por nuevo objetivo y alimentación compartida. Curva punto por punto sigue pendiente si se puede aislar y verificar. 

## 7. Revisión final de alcance (2026-12-09)
Usuario descarta también intervención física, cambio de firmware y BIOS. Remote Commander → PowerShell: nueva consulta SMI por bus GTX confirma driver 621.40, rango PL 70–150 W (se conserva 125 W), objetivo térmico 83 °C; reporte VOLTAGE no aporta voltaje activo. Sin método de escritura selectiva de curva previamente validado ni lectura de voltaje efectiva, no se experimenta con API no documentada o FLUSH global. Consulta System últimas 2 horas: 0 eventos nvlddmkm/Display/WHEA-Logger; no equivale a estabilidad bajo carga. GTX final 27,6 °C, 5,87 W, P8, fan 0%, 125 W; RTX 35,78 °C, 25,62 W, P0, fan 0%, 180 W. Ningún ajuste nuevo. Escalón 3 de validación prolongada no ejecutado: no hay perfil candidato con ventaja demostrada. Se cierra con configuración original y recomendación de no forzar ajustes.
