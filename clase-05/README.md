# Clase 05

Fecha: martes 17 de noviembre de 2026

## Apuntes

- **Rango dinámico:** diferencia entre el nivel más alto y el más bajo que un sistema de audio puede registrar, procesar o reproducir con claridad. Se expresa en decibelios (dB). El límite superior aparece cuando la señal satura y se distorsiona; el inferior, cuando queda demasiado cerca del ruido de fondo.

- **Rango dinámico de una interpretación:** diferencia entre sus pasajes más suaves y más fuertes. Una interpretación con rango amplio presenta contrastes marcados; una con rango reducido mantiene niveles más parejos. El rango de la interpretación y el rango que puede manejar un equipo están relacionados, pero no son lo mismo.

- **Ruido de fondo y piso de ruido:** todo sistema tiene un nivel residual de ruido, producido por el ambiente, los micrófonos, los circuitos o el procesamiento. Los sonidos útiles que apenas superan ese piso pueden perderse o resultar difíciles de distinguir. Reducir el ruido permite registrar detalles de menor nivel.

- **Saturación y clipping:** si la señal supera el nivel máximo que admite el sistema, sus picos se recortan. En audio digital esto se llama *clipping* y suele introducir una distorsión audible. Dejar margen antes de ese límite —*headroom*— ayuda a conservar los picos sin recortarlos.

- **Rango dinámico en audio digital:** la profundidad de bits determina cuántos niveles de amplitud se pueden representar. En condiciones ideales, cada bit aporta cerca de 6 dB de rango dinámico; por ejemplo, 16 bits permiten alrededor de 96 dB teóricos. En una grabación real también influyen el ruido de los convertidores y la calidad del equipo.

- **Umbral:** nivel de señal, normalmente expresado en dB, a partir del cual un procesador empieza a actuar. En un compresor, cuando la señal supera el umbral, se atenúa según la proporción (*ratio*) configurada.

- **Razón (*ratio*):** proporción que determina cuánto atenúa el compresor la señal que supera el umbral. Por ejemplo, con una razón de 4:1, por cada 4 dB que la señal excede el umbral, solo 1 dB sale por encima de él.

- **Ganancia de compensación (*make-up gain*):** aumento de nivel aplicado después de la compresión para compensar la reducción de volumen causada por el compresor. Sube el nivel de la señal de salida, pero no recupera el rango dinámico que se redujo.

- **Compresión dinámica:** proceso que reduce la diferencia entre los niveles fuertes y suaves al atenuar los que superan un umbral. Puede ayudar a controlar picos y hacer más uniforme el nivel, pero un uso intenso reduce el contraste dinámico y puede volver el sonido menos expresivo. La compresión no aumenta el rango dinámico: normalmente lo reduce.

- **Para recordar:** el rango dinámico útil está delimitado por el ruido abajo y la saturación arriba. Al grabar, conviene captar una señal suficientemente por encima del ruido y dejar margen para que los picos no lleguen al límite.
