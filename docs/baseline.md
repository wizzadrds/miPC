# Escalón 0 — Baseline GTX 1660 SUPER (2026-12-09)

Estado: prueba sintética breve completada; pendiente aprobación antes de escalón 1. No cambios de configuración, instalación, escritura en discos locales, reinicio ni flash. Véase [expediente técnico](GTX-1660-SUPER.md).

## Ficha de estado
Gigabyte GTX 1660 SUPER, PCI 10DE:21C4 / 1458:4013, VBIOS 90.16.4D.00.73, 6144 MiB, CUDA 7.5, driver 621.40. Variante física y fabricante VRAM pendientes de confirmar. PCIe 2.0 x1; GTX índice SMI 0 en esta sesión, RTX índice 1. RTX salida activa; GTX salida desactivada según SMI. No implica que ninguna app use la GTX. Límite actual/default 125 W, mínimo 70 W, máximo 150 W. Temperatura objetivo 83 °C, máxima operativa 91, slowdown 93, shutdown 96; no son objetivos de ensayo. Máximo clocks declarado 2145 MHz core, 7001 MHz memoria. Voltaje no expuesto por consulta SMI VOLTAGE; no se inventa. Sensor VRAM no disponible. Curva V/F y offsets no verificados en esta sesión.

## Seguridad y selección de benchmark
Corsair CV650 con ramal PCIe compartido según inventario previo. No se realizará estrés sostenido simultáneo ni aumento de potencia hasta revisar alimentación. Seleccionada microprueba CUDA de copia VRAM a VRAM de 64 MiB, 6 repeticiones espaciadas 250 ms, primera descartada como calentamiento. Usa Python 3.12 y nvcuda.dll existentes; memoria temporal, no archivos en disco. Selección explícita de GTX por nombre CUDA. La GPU RTX no recibe comandos CUDA. Medición por eventos GPU, mediana de 5 pruebas, lectura de una palabra para integridad de muestra. No es benchmark de rasterización, rendimiento shader ni prueba exhaustiva de VRAM; no permite inferir FPS. No se midió ruido o temperatura ambiente. Sin carga prolongada intencionada.

## Resultados
| Métrica | Antes | Inmediatamente después | Recuperación |
|---|---:|---:|---:|
| GTX temperatura | 27,4 °C | 29,1 °C | 27,5 °C |
| GTX potencia instantánea | 5,61 W | 23,28 W | 6,11 W |
| GTX core MHz | 300 | 1530 | 300 |
| GTX memoria MHz | 405 | 7000 | 405 |
| GTX P-state | P8 | P0 | P8 |
| GTX utilización | 0% | 1% | 0% |
| RTX temperatura | 33,47 °C | 33,55 °C | 33,50 °C |
| RTX potencia instantánea | 14,65 W | 15,68 W | 15,08 W |

Historial SMI antes de prueba: 119 muestras/82,84 s, 5,32–5,92 W, promedio 5,66 W. Ventiladores de ambas 0% al recuperar reposo. No se capturaron máximos durante operación submilisegundo; potencia y temperatura posteriores no son máximos de carga.

| Prueba | ms | GB/s útiles |
|---|---:|---:|
| Calentamiento | 1,7567 | 38,20 |
| 1 | 0,4816 | 139,35 |
| 2 | 0,4833 | 138,85 |
| 3 | 0,5018 | 133,75 |
| 4 | 0,4977 | 134,85 |
| 5 | 0,5414 | 123,96 |

**Mediana: 134,85 GB/s útiles** (lectura + escritura equivaldrían a ~269,7 GB/s de tráfico teórico si ambos accesos llegan a VRAM). No comparar directamente con 336 GB/s de bus como si fueran la misma métrica. Integridad de palabra de muestra correcta. Proceso terminó y liberó contexto y buffers. GTX volvió a P8. No se observaron errores del proceso. No se verificaron artefactos visuales ni estabilidad prolongada.

## Reproducción
Comandos SMI de ficha y recuperación descritos en el expediente técnico. Script ejecutado directamente mediante PowerShell here-string piped a Python:

```python
import ctypes as c, time, statistics, subprocess
d=c.WinDLL("nvcuda.dll")
def call(n,*a):
 r=getattr(d,n)(*a)
 if r: raise RuntimeError(n+":"+str(r))
call("cuInit",0)
count=c.c_int();call("cuDeviceGetCount",c.byref(count))
dev=None
for i in range(count.value):
 x=c.c_int();call("cuDeviceGet",c.byref(x),i)
 name=c.create_string_buffer(128);call("cuDeviceGetName",name,128,x)
 if b"GTX 1660 SUPER" in name.value: dev=x; print("Target:",name.value.decode(),flush=True)
assert dev is not None
ctx=c.c_void_p();call("cuDevicePrimaryCtxRetain",c.byref(ctx),dev);call("cuCtxSetCurrent",ctx)
N=64*1024*1024
a=c.c_uint64();b=c.c_uint64()
call("cuMemAlloc_v2",c.byref(a),c.c_size_t(N));call("cuMemAlloc_v2",c.byref(b),c.c_size_t(N))
e=c.c_void_p();f=c.c_void_p();call("cuEventCreate",c.byref(e),0);call("cuEventCreate",c.byref(f),0)
call("cuMemsetD32_v2",a,0x12345678,c.c_size_t(N//4))
call("cuCtxSynchronize")
rates=[]
for i in range(6):
 call("cuEventRecord",e,c.c_void_p());call("cuMemcpyDtoDAsync_v2",b,a,c.c_size_t(N),c.c_void_p());call("cuEventRecord",f,c.c_void_p());call("cuEventSynchronize",f)
 ms=c.c_float();call("cuEventElapsedTime",c.byref(ms),e,f)
 rate=N/1e6/ms.value
 print("trial",i,"ms",round(ms.value,4),"GB/s payload",round(rate,2),flush=True)
 if i: rates.append(rate)
 time.sleep(.25)
check=c.c_uint32();call("cuMemcpyDtoH_v2",c.byref(check),b,c.c_size_t(4));assert check.value==0x12345678
print("median GB/s payload",round(statistics.median(rates),2),"sample data integrity OK",flush=True)
call("cuEventDestroy_v2",e);call("cuEventDestroy_v2",f);call("cuMemFree_v2",a);call("cuMemFree_v2",b);call("cuCtxSetCurrent",c.c_void_p());call("cuDevicePrimaryCtxRelease_v2",dev)

```

## Decisión
Baseline de memoria y reposo establecido. Para evaluar ganancia real de núcleo/fotogramas haría falta una prueba de núcleo representativa y lecturas V/F bajo carga; la restricción eléctrica impide recomendar carga intensa simultánea o power limit positivo. No se inicia escalón 1 sin aprobación expresa. El siguiente paso sería verificar acceso remoto a controles Afterburner y definir perfil conservador preservando RTX; medir con el mismo microbenchmark y añadir carga breve representativa compatible con seguridad. No se realizará escalón 2 al máximo mientras persista esta restricción. Fuente: telemetría real Remote Commander y [documentación SMI](https://docs.nvidia.com/deploy/nvidia-smi/index.html).
