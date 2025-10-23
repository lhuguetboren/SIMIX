# Proceso de arranque de un ordenador (BIOS / MBR)

## 1. Descripción general del proceso

Cuando encendemos un ordenador, el hardware debe inicializarse, verificarse y finalmente entregarse el control al software. El proceso de arranque consiste en:

1. Verificar que la energía es estable.  
2. Realizar pruebas automáticas al hardware (POST).  
3. Leer la configuración del BIOS / CMOS.  
4. Seleccionar un dispositivo de arranque válido (USB, CD, disco, red).  
5. Leer el sector de arranque (MBR o equivalente) del dispositivo seleccionado.  
6. Transferir el control al bootloader (cargador de arranque).  
7. El bootloader carga el sistema operativo (kernel, módulos, etc.).

---

## 2. Diagrama del inicio / POST

```mermaid
flowchart TD
  A[Power On] --> B[Señal Power-Good]
  B --> C[CPU: reset vector / arranque del firmware]
  C --> D[Verificación del BIOS]
  D --> E["Ejecutar POST (Power On Self Test)"]
  
  E --> F[Prueba de memoria RAM]
  E --> G["Inicialización del chipset y buses"]
  E --> H["Detección de dispositivos esenciales (teclado, discos, vídeo…)"]
  E --> I["Chequeo de Option ROMs / extensiones"]

  F --> J{¿Error?}
  G --> J
  H --> J
  I --> J

  J --> |Sí| K[Muestra código de error o pitidos / detiene arranque]
  J --> |No| L[Leer configuración del CMOS / NVRAM]
  L --> M["Determinar orden de arranque"]
```

---

## 3. Diagrama del bootloader / carga del sistema operativo

Este fragmento representa la transición entre el firmware (BIOS) y el software (bootloader y sistema operativo).

```mermaid
flowchart TD
  A["Encendido del equipo"] --> B["Consultar lista de arranque (USB, CD, disco, red)"]
  B --> C["Seleccionar primer dispositivo válido"]
  C --> D["Leer sector de arranque (MBR o equivalente)"]
  D --> E[Transferir control al bootloader]
  E --> F["Carga del sistema operativo"]
```

## 4. Glosario de términos

| Término | Qué significa | Ejemplo simple |
|---|---|---|
| **Power On** | Momento en que se enciende el equipo | El botón de encendido |
| **Señal Power-Good** | Verifica que la fuente entrega voltajes correctos | Si es inestable, no sigue el arranque |
| **CPU: reset vector / arranque del firmware** | CPU empieza en una dirección fija en el BIOS | La primera instrucción que ejecuta |
| **Verificación del BIOS** | Comprobar que el firmware no esté dañado | Si está corrupto, el equipo puede fallar |
| **POST (Power On Self Test)** | Pruebas al hardware esencial | Memoria, discos, teclado, etc. |
| **Prueba de memoria RAM** | Comprobar que los módulos de memoria funcionan correctamente | Si falla, no puede avanzar |
| **Inicialización del chipset y buses** | Configurar los componentes internos para que puedan comunicarse | Preparar las “vías” internas del PC |
| **Detección de dispositivos esenciales** | Identificar disco duro, unidad óptica, teclado, vídeo | Si no detecta disco, no puede arrancar desde él |
| **Chequeo de Option ROMs / extensiones** | Verificar firmware de tarjetas adicionales | Tarjeta de red, controladora, etc. |
| **¿Error?** | Punto donde se decide si hay fallo o no | Si algo falla, se emiten pitidos o códigos |
| **Mostrar código de error / pitidos / detener arranque** | Informar que algo falló y parar el proceso | “3 pitidos largos” podrían indicar fallo de RAM |
| **Leer configuración del CMOS / NVRAM** | Recuperar las opciones guardadas del BIOS | Orden de arranque, contraseñas, etc. |
| **Determinar orden de arranque** | Decidir desde qué dispositivo intentar arrancar primero | USB → CD → disco interno → red |
| **Consultar lista de arranque** | El BIOS revisa los dispositivos posibles | Prueba USB, si no funciona, pasa al CD, etc. |
| **Seleccionar primer dispositivo válido** | Elegir el dispositivo que puede arrancar | Si USB no arranca, intenta CD/DVD |
| **Leer sector de arranque (MBR o equivalente)** | Leer los primeros bytes que contienen el código de arranque | MBR contiene código + tabla de particiones |
| **Transferir control al bootloader** | El BIOS entrega ejecución al programa de arranque | Cambio de “control” de firmware a software |
| **Carga del sistema operativo** | El bootloader carga el kernel y módulos | Finalmente el sistema operativo se inicia |



## 5. Referencias

https://prezi.com/p/4cznqebn4ant/diagrama-de-flujo-del-arranque-del-ordenador/
https://www.youtube.com/watch?v=P56lWEma6UA