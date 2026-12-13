# Clase 06

Fecha: martes 23 de noviembre de 2026


## Syphon y NDI

Syphon y NDI permiten compartir video en tiempo real entre aplicaciones. Sirven para enviar la imagen de una aplicación a otra sin tener que exportar un archivo de video.

### Syphon

- Protocolo de video en tiempo real para **macOS**.
- Una aplicación publica su salida como *Syphon Server* y otra la recibe como *Syphon Client*.
- Es útil para conectar programas visuales que corren en el mismo computador, por ejemplo, enviar la salida de un software generativo a una herramienta de composición o proyección.
- La aplicación que recibe debe tener soporte para Syphon; el servidor suele aparecer como una fuente seleccionable por su nombre.

### NDI

- Tecnología de transporte de audio y video sobre una **red IP**.
- Permite que una aplicación publique una fuente NDI y que otros equipos o aplicaciones de la red la reciban.
- Es útil para enviar video entre computadores, por ejemplo, desde un computador de visuales hacia un equipo de realización o transmisión.
- Los equipos deben estar conectados a una red que permita descubrirse entre sí. Una conexión Ethernet suele ofrecer más estabilidad que Wi-Fi.

### Flujo básico

1. En la aplicación de origen, activa la salida Syphon o NDI y asígnale un nombre reconocible.
2. En la aplicación de destino, selecciona esa fuente como entrada.
3. Comprueba que la imagen llegue y ajusta resolución y tasa de cuadros según lo que soporte el equipo.

| | Syphon | NDI |
| --- | --- | --- |
| Alcance típico | Aplicaciones en el mismo Mac | Aplicaciones y equipos en una red |
| Requisito principal | Soporte Syphon en ambas aplicaciones | Soporte NDI y conectividad de red |
| Uso común | Enrutamiento local de video en macOS | Transporte de video entre equipos |

**Idea clave:** ambos transportan una señal de video en vivo; no crean por sí mismos una grabación ni reemplazan la configuración de entrada y salida dentro de cada aplicación.


### Uso conjunto: Syphon + NDI

Se pueden encadenar para pasar una señal entre aplicaciones locales y equipos de una red. Por ejemplo, una aplicación visual en un Mac puede publicar por Syphon; una aplicación puente recibe esa fuente y la vuelve a publicar como NDI para que otro computador la reciba por la red.

```text
Aplicación visual (Mac)
        ↓ Syphon
Aplicación puente en el mismo Mac
        ↓ NDI por la red
Aplicación receptora en otro equipo
```

También se puede hacer el recorrido inverso: recibir una fuente NDI en una aplicación puente y publicarla por Syphon para que otra aplicación en el mismo Mac la use.

Para montarlo, verifica que la aplicación puente pueda **recibir Syphon y emitir NDI** (o recibir NDI y emitir Syphon). Selecciona la fuente de entrada, activa la salida del otro protocolo y elige esa salida en la aplicación receptora. Syphon por sí solo no convierte la señal a NDI: hace falta una aplicación compatible con ambos protocolos o una herramienta puente.

Al encadenar protocolos puede aumentar la latencia y el uso de CPU/GPU. Mantén resolución y tasa de cuadros razonables, y comprueba cada tramo por separado si no aparece la imagen.

## Ejercicio en clases arduino + processing

Esta es una adaptación del ejercicio de la Clase 06. En lugar del sensor SHARP se usan dos entradas analógicas:

- un **TMP36GZ**, cuya temperatura controla la **opacidad** del círculo;
- un **potenciómetro de 100k**, que controla el **tamaño** del círculo.

## Conexiones (Arduino UNO R4)

| Componente | Pata | Arduino |
| --- | --- | --- |
| TMP36GZ (cara plana hacia ti, patas abajo) | izquierda | 5V |
| | centro (Vout) | A0 |
| | derecha | GND |
| Potenciómetro 100k | extremo 1 | 5V |
| | centro (cursor) | A1 |
| | extremo 2 | GND |

## Flujo de datos

```text
TMP36 (A0) + potenciómetro (A1)
        ↓
Arduino: promedia lecturas, convierte A0 a °C
        ↓
Serial 9600 baudios, una línea por lectura: 23.4,512
        ↓
Processing: separa la línea con split(',')
        ↓
temperatura → map() → opacidad (0–255)
potenciómetro → map() → tamaño (20–450 px)
```

## Detalles de la adaptación

- **Conversión a °C:** `tempC = (voltaje - 0.5) * 100`. El sensor entrega 10 mV por °C, con un desfase de 0,5 V.
- **Dos valores por línea:** Arduino envía `temperatura,potenciómetro`. Processing usa `Float.parseFloat()` para la temperatura y `Integer.parseInt()` para el potenciómetro.
- **Lectura descartada:** antes de leer cada pin se hace una lectura que se descarta. Con un potenciómetro de 100k (impedancia alta), así se evita que la lectura de un pin altere la del otro.
- **Puerto automático:** Processing busca solo el puerto `cu.usbmodem…`, así que no es necesario ajustar `indicePuerto`.
- **Suavizado:** `lerp()` hace que la opacidad y el tamaño cambien de forma gradual.

## Uso

1. Carga el código en Arduino y revisa en el Monitor Serial que aparezcan líneas del tipo `23.4,512`.
2. **Cierra el Monitor Serial** y ejecuta el sketch de Processing.
3. Calibra el rango de temperatura:
   - **`f`**: con el sensor a temperatura ambiente, guarda ese valor como frío.
   - **`c`**: después de calentar el sensor con los dedos, guarda ese valor como caliente.
4. Gira el potenciómetro para cambiar el tamaño del círculo. Si responde al revés, intercambia los extremos 5V y GND.

## Problemas encontrados

| Síntoma | Causa | Solución |
| --- | --- | --- |
| La temperatura se queda en 0 | Processing estaba escuchando el puerto Bluetooth | Detección automática del puerto `cu.usbmodem` |
| `map(0, 0, 0, 0, 255)` devuelve NaN | Se calibraron `f` y `c` con el mismo valor | Revisar que `tempMax != tempMin` antes de usar `map()` |
| Aviso de `pixelDensity(2)` | Pantalla Retina | Solo es un aviso; se puede ignorar |
