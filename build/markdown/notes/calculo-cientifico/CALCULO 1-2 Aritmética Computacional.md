---
created: 2026-11-28 16:48
title: Aritmética Computacional
semester: 5
subject:
  - "[[CALCULO 0-0 Nota Informativa|Cálculo Científico]]"
unit: 1
status: done
---

<h1 id="main-title"  align="center"> Aritmética Computacional </h1>

> [!TLDR] SÍNTESIS 
> La **aritmética computacional** estudia cómo los procesadores digitales representan los **números reales** mediante sistemas de **punto flotante** de precisión finita estandarizados por la norma **IEEE 754**. Su propósito fundamental es gestionar los límites de rango y resolución del hardware, anticipando patologías numéricas críticas como la **cancelación catastrófica** y la **absorción**, y aplicando reformulaciones algebraicas para garantizar la estabilidad en simulaciones científicas complejas.

Los números reales forman un continuo infinito y denso donde siempre es posible hallar infinitos valores intermedios entre dos puntos cualesquiera y donde sumar o multiplicar magnitudes sigue leyes algebraicas inmutables sin importar su escala. Sin embargo cuando se traslada a un procesador digital, cada número debe comprimirse dentro de una palabra de memoria de longitud fija construida con transistores que solo distinguen estados discretos.

Con apenas cuatro mil millones de combinaciones posibles en una palabra de $32\text{ bits}$, resulta imposible representar tanto la masa de un electrón ($10^{-31}\text{ kg}$) como la masa de una galaxia ($10^{41}\text{ kg}$) sin sacrificar cifras decimales o dejar brechas vacías entre números consecutivos. Comprender cómo el hardware organiza esos bits, qué ocurre cuando una operación excede la resolución disponible y por qué reglas tan básicas como $(a + b) + c = a + (b + c)$ fallan dentro de un computador exige estudiar formalmente la arquitectura de los sistemas en punto flotante.

# 1. Sistemas de Números en Punto Flotante

El enfoque más ingenuo para almacenar números reales en una memoria finita  consiste en usar una representación de punto fijo, reservando un número predeterminado de bits para la parte entera y otro número fijo para la parte fraccionaria. Este esquema distribuye los valores representables de manera uniforme sobre la recta real, pero fracasa de inmediato en el cálculo científico: si se asignan suficientes bits enteros para alcanzar magnitudes astronómicas ($10^{30}$), se pierde toda capacidad para representar fracciones pequeñas ($10^{-15}$), y viceversa.

Para superar este problema de escala, los computadores adoptan la aritmética de punto flotante, inspirada directamente en la notación científica. Se destina un campo de bits para almacenar las cifras significativas y otro campo independiente para guardar un exponente entero que eesplaza la coma hacia la izquierda o hacia la derecha según el orden de magnitud del número.

## 1.1. Anatomía y Normalización de un Número de Máquina

Un sistema de punto flotante $\mathbb{F}$ queda determinado por cuatro parámetros enteros: la base $\beta$ ($\beta = 2$ para binario y $\beta = 10$ para decimal), la precisión $p$ (número total de dígitos significativos en base $\beta$), y el rango $[L, U]$ de exponentes enteros permitidos, donde $L < 0$ es el exponente mínimo y $U > 0$ es el exponente máximo.

> [!QUOTE] **Definición 1:** Sistema Normalizado en Punto Flotante $\mathbb{F}(\beta, p, L, U)$
> 
> Sea$\beta = 2$ con exponente almacenado mediante sesgo (*bias*), todo número de máquina normalizado no nulo $x \in \mathbb{F}(2, p, L, U)$ se expresa de forma única como:
> 
> $$x = (-1)^s \times \left(1 + \sum_{k=1}^{p-1} d_k 2^{-k}\right) \times 2^{e - \text{bias}}, \qquad d_k \in \{0, 1\}, \quad L \le e - \text{bias} \le U$$
> 
> donde $s \in \{0, 1\}$ es el bit de signo, $m = 1 + \sum_{k=1}^{p-1} d_k 2^{-k} \in [1, 2)$ es la **mantisa** o **significando**, la cadena $d_1 d_2 \dots d_{p-1}$ constituye la **fracción** almacenada, y $E = e - \text{bias}$ es el exponente real. Incluyendo el cero (reservado mediante una codificación especial), la cardinalidad total del sistema normalizado en base $\beta$ es:
> 
> $$|\mathbb{F}| = 2(\beta - 1)\beta^{p-1}(U - L + 1) + 1$$

Un número en punto flotante funciona como una plantilla estandarizada dividida en tres partes: 

- **El signo:** Indica si el número es positivo cuando $s = 0$ o negativo cuando $s = 1$.
- **La mantisa:** Guarda los dígitos de detalle del número.
- **El exponente:** Indica el tamaño o escala multiplicando por una potencia de la base.
  
La condición de normalización exige que el primer dígito significativo nunca pueda ser cero ($d_0 \neq 0$) para todo número distinto del cero absoluto. Esta regla resuelve dos problemas simultáneos: 

1) Garantiza que cada número real representable tenga una única escritura posible, evitando desperdiciar memoria almacenando formas redundantes como $0.314 \times 10^1$ y $0.0314 \times 10^2$.

2) En base binaria ($\beta = 2$), dado que el único dígito distinto de cero es el $1$, el bit líder $d_0 = 1$ se conoce de antemano y no necesita guardarse físicamente en memoria, lo que regala un bit adicional de precisión gratuita conocido como bit implícito o bit oculto.

Adicionalmente, en lugar de guardar el exponente $E$ en complemento a dos, el hardware almacena un entero sin signo $e = E + \text{bias}$ sumándole una constante fija llamada sesgo (*bias*), lo que permite comparar rápidamente dos números flotantes usando circuitos comparadores enteros estándar. Por ejemplo, si los exponentes reales van de $−3$ a $+4$ y se usa un sesgo de $3$, el exponente real $−1$ se almacena como $+2$ ($010$) y el $+1$ como $+4$ ($100$); así, al leerlos como enteros sin signo, el hardware detecta inmediatamente que $100 \gt 010$ sin necesidad de circuitos especiales para interpretar números negativos en complemento a dos.

## 1.2. Distribución No Uniforme en la Recta Real

A diferencia de los números enteros, los elementos de $\mathbb{F}(\beta, p, L, U)$ no están repartidos uniformemente a lo largo de la recta real. Dentro de cada intervalo comprendido entre dos potencias consecutivas de la base, $[\beta^E, \beta^{E+1})$, existen exactamente $(\beta - 1)\beta^{p-1}$ números máquina equiespaciados con una separación absoluta constante igual a $\beta^{E - p + 1}$. Esta distancia mínima entre dos vecinos consecutivos en la escala de $x$ recibe el nombre de unidad en el último lugar o $\text{ulp}(x)$.

Cada vez que la magnitud de un número cruza una potencia exacta de $\beta$, el exponente $E$ se incrementa en una unidad y la separación absoluta entre números vecinos se multiplica por $\beta$. En consecuencia, los números de punto flotante se apilan con altísima densidad cerca del cero y se van separando cada vez más a medida que avanzan hacia valores grandes.

![[CALCULO 1-2 Aritmética Computacional - Sistema Punto Flotante Juguete.webp]]

# 2. Reglas de Redondeo

Durante las primeras décadas de la computación científica, cada fabricante de hardware diseñaba su propia aritmética de punto flotante con bases distintas, longitudes de palabra incompatibles y criterios arbitrarios para redondear o gestionar divisiones por cero. Como resultado, un mismo código numérico podía converger en una máquina y divergir catastróficamente en otra. Para erradicar estas anomalías, en 1985 se promulgó el estándar **IEEE 754**, que hoy gobierna prácticamente la totalidad de los procesadores, unidades gráficas y entornos de cómputo científico.

## 2.1. Arquitectura Binaria de Precisión Simple y Doble

El estándar IEEE 754-2008 define dos formatos binarios: precisión simple (`binary32`, conocida como `float` en C/C++ o `float32` en Python/NumPy) y precisión doble (`binary64`, conocida como `double` o `float64`).

En ambos formatos, los bits de la palabra se disponen de izquierda a derecha en tres campos contiguos: el bit más significativo corresponde al signo $s$, seguido por un campo de $w$ bits para el exponente sesgado $e$, y finalmente $p - 1$ bits para la fracción explícita $d_1 d_2 \dots d_{p-1}$. El sesgo se fija mediante la fórmula $\text{bias} = 2^{w - 1} - 1$ ($127$ para $w = 8$ bits en simple precisión y $1023$ para $w = 11$ bits en doble precisión). Dado que los patrones extremos $e = 0$ (todos los bits en $0$) y $e = 2^w - 1$ (todos los bits en $1$) se reservan para codificar el cero, los números subnormales y las excepciones, los exponentes normalizados válidos abarcan desde $e = 1$ hasta $e = 2^w - 2$, determinando exactamente los límites $L = 1 - \text{bias}$ y $U = \text{bias}$.

| Formato IEEE 754 | Bits Totales | Bit de Signo | Bits Exponente (Sesgo) | Bits Mantisa (Explícitos / Totales) | Épsilon de Máquina ($\epsilon_{\text{mach}}$) | Rango Normalizado Aproximado |
| --- | --- | --- | --- | --- | --- | --- |
| **Simple (`binary32`)** | $32$ | $1$ | $8$ ($127$) | $23$ ($24$ con bit oculto) | $2^{-23} \approx 1.19 \times 10^{-7}$ | $[1.18 \times 10^{-38},\; 3.40 \times 10^{38}]$ |
| **Doble (`binary64`)** | $64$ | $1$ | $11$ ($1023$) | $52$ ($53$ con bit oculto) | $2^{-52} \approx 2.22 \times 10^{-16}$ | $[2.23 \times 10^{-308},\; 1.80 \times 10^{308}]$ |

En la práctica, `binary32` garantiza alrededor de $7$ dígitos decimales significativos, mientras que `binary64` proporciona entre $15$ y $17$ dígitos decimales significativos.

## 2.2. Valores Especiales y Manejo de Excepciones

Uno de los mayores aportes de ingeniería del estándar IEEE 754-2008 es evitar que una operación fuera de rango aborte abruptamente una simulación. Para ello, reserva combinaciones específicas de bits en los campos de exponente y fracción que codifican valores simbólicos bien definidos:

- **Cero con signo (`+0` y `-0`):** Se codifica con exponente $e = 0$ y todos los bits de la fracción en $0$, diferenciándose únicamente por el bit de signo $s \in \{0, 1\}$. Aunque numéricamente $+0 = -0$ en cualquier comparación lógica, conservar el signo permite rastrear desde qué lado de la recta real ocurrió un subdesbordamiento a cero y preserva la consistencia en límites laterales, cumpliendo que $1 / (+0) = +\infty$ y $1 / (-0) = -\infty$.

- **Infinitos con signo (`+Inf` y `-Inf`):** Se codifican con todos los bits del exponente en $1$ ($e = 255$ en `binary32` o $e = 2047$ en `binary64`) y todos los bits de la fracción en $0$. Surgen cuando hay overflow en una operación o al dividir un número finito no nulo por cero (como $1.0 / 0.0$), propagándose de forma consistente (por ejemplo, $5.0 + (+\infty) = +\infty$).

- **No es un Número (`NaN`):** Se codifica con todos los bits del exponente en $1$ y al menos un bit distinto de cero en la fracción. Representa operaciones algebraicamente indeterminadas o inválidas en los reales, tales como $0 / 0$, $\infty - \infty$, $0 \times \infty$ o $\sqrt{-1}$. Todo cálculo en el que intervenga un `NaN` devuelve `NaN` y cualquier comparación con él resulta falsa, sirviendo como bandera diagnóstica para detectar corrupción numérica sin detener el flujo de ejecución.

## 2.3. Función de Redondeo y Modos Estándar

La inmensa mayoría de los números reales (incluidos todos los irracionales como $\pi$ y fracciones decimales exactas como $(0.1)_{10} = (0.0001100110011\dots)_2$) poseen expansiones binarias infinitas y no pertenecen a $\mathbb{F}$. Por ello, todo número real $x$ dentro del rango representable debe proyectarse sobre un elemento de $\mathbb{F}$ mediante un operador de redondeo $\text{fl}: \mathbb{R} \to \mathbb{F}$.

> [!QUOTE] **Definición 2:** Reglas de Redondeo $\text{fl}: \mathbb{R} \to \mathbb{F}$
> 
> Sea $x \in \mathbb{R}$ un número dentro del rango normalizado de $\mathbb{F}(\beta, p, L, U)$ ubicado entre dos números de máquina consecutivos $x_- \le x \le x_+$. Se distinguen dos reglas clásicas de asignación:
> 
> 1. **Truncamiento:** Se descartan todos los dígitos posteriores a $d_{p-1}$, eligiendo siempre el vecino más cercano al origen ($x_-$ si $x > 0$, o $x_+$ si $x < 0$).
> 2. **Redondeo al más cercano con desempate al par:** Se selecciona el número de máquina más próximo a $x$; si $x$ equidista exactamente de ambos vecinos ($x = \frac{x_- + x_+}{2}$), se elige aquel cuyo último bit almacenado $d_{p-1}$ sea par ($d_{p-1} = 0$).

El truncamiento consiste en cortar con tijera todos los decimales que no caben en la mantisa, lo cual es muy barato de construir en circuitos pero introduce un sesgo sistemático: siempre encoge los números hacia cero. En cambio, el modo por defecto del estándar IEEE 754  es el de «redondeo al más cercano, desempate al par» que busca la marca más próxima en la regla binaria y, cuando un valor cae exactamente en la mitad, rompe el empate eligiendo el número terminado en cero. Este desempate alternante evita que los errores de redondeo empujen los resultados sistemáticamente hacia arriba o hacia abajo tras millones de operaciones. (El estándar incluye además tres modos dirigidos (hacia $+\infty$, hacia $-\infty$ y hacia $0$) utilizados principalmente en aritmética de intervalos).

# 3. Fenómenos Críticos de Rango y Resolución

Al trabajar con un conjunto finito $\mathbb{F}(2, p, L, U)$, los cálculos numéricos están expuestos a dos fronteras de fallo de naturaleza completamente distinta: los límites de rango, gobernados por el ancho del campo exponente $[L, U]$, y los límites de resolución, gobernados por el ancho de la mantisa $p$.

## 3.1. Overflow y Underflow Abrupto vs Gradual

Cuando una operación aritmética genera un resultado cuya magnitud excede el mayor número representable del sistema, denominado nivel de desbordamiento ($\text{OFL} = 2^{U+1}(1 - 2^{-p})$), ocurre un overflow. Dado que no existe ninguna aproximación razonable dentro de $\mathbb{F}$ para cantidades arbitrariamente grandes, el overflow constituye un evento grave que en IEEE 754 produce $\pm\infty$ (o detiene el programa si las interrupciones están activas).

En el extremo opuesto, el menor número positivo estrictamente normalizado define el nivel de subdesbordamiento ($\text{UFL} = 2^L$, equivalente a $2^{-126} \approx 1.18 \times 10^{-38}$ en `binary32` y $2^{-1022} \approx 2.23 \times 10^{-308}$ en `binary64`). Si un sistema prohíbe sin excepciones que el bit líder $d_0$ sea cero, entonces no existe ningún número representable en todo el intervalo abierto $(0, 2^L)$. Esta brecha vacía alrededor del cero tiene un ancho de $2^L$, que es $2^{p-1}$ veces más grande que el espaciado $2^{L - p + 1}$ existente inmediatamente a la derecha de $\text{UFL}$. Si cualquier resultado en $(0, \text{UFL})$ se colapsa directamente a cero, se comete un error relativo del $100\%$:

$$E_{\text{rel}} = \frac{|0 - x|}{|x|} = \frac{|x|}{|x|} = 1 \quad (100\%)$$

además de violar el axioma básico de que $x - y = 0 \iff x = y$ cuando dos números normalizados muy cercanos se restan y su diferencia cae por debajo de $\text{UFL}$.

Para suavizar esta transición, el estándar IEEE 754-2008 implementa el subdesbordamiento gradual mediante los números subnormales (o denormalizados). Cuando el campo del exponente almacenado toma el valor reservado $e = 0$ con fracción no nula, el hardware fija el exponente efectivo en $E = L = 1 - \text{bias}$ y conmuta el bit implícito de $1$ a $0$:

$$x_{\text{subnormal}} = (-1)^s \times \left(0 + \sum_{k=1}^{p-1} d_k 2^{-k}\right) \times 2^{1 - \text{bias}}$$

De este modo, los números subnormales rellenan uniformemente la brecha $(0, 2^L)$ con paso constante $2^{L - p + 1}$, extendiendo el mínimo positivo representable hasta $2^{-149} \approx 1.40 \times 10^{-45}$ en `binary32` y hasta $2^{-1074} \approx 4.94 \times 10^{-324}$ en `binary64`. Aunque los subnormales van perdiendo dígitos significativos a medida que se acercan al cero (por los ceros a la izquierda de su fracción), garantizan que la resta de dos números máquina distintos jamás produzca cero por underflow.

## 3.2. Épsilon de Máquina, Unidad de Redondeo y Modelo Estándar de Error

Mientras que $\text{UFL}$ y $\text{OFL}$ delimitan cuán grande o pequeño puede ser el exponente, la granularidad relativa con la que el sistema distingue dos números vecinos se cuantifica mediante el épsilon de máquina y la unidad de redondeo.

> [!QUOTE] **Definición 3:** Épsilon de Máquina y Modelo Estándar de Punto Flotante
> 
> En un sistema binario normalizado $\mathbb{F}(2, p, L, U)$ con redondeo al más cercano, el épsilon de máquina ($\epsilon_{\text{mach}}$) es la distancia entre $1.0$ y el siguiente número de punto flotante representable, y la unidad de redondeo ($u$) es la cota máxima del error relativo de representación:
> 
> $$\epsilon_{\text{mach}} = 2^{-(p-1)}, \qquad \text{fl}(x) = x(1 + \delta), \quad |\delta| \le u = \frac{1}{2}\epsilon_{\text{mach}} = 2^{-p}$$
> 
> Para cualesquiera dos números de máquina $x, y \in \mathbb{F}$ y toda operación elemental $\odot \in \{+, -, \times, /\}$ cuyo resultado exacto permanezca dentro del rango normalizado ($y \neq 0$ en la división), la aritmética IEEE 754 satisface el **modelo estándar**:
> 
> $$\text{fl}(x \odot y) = (x \odot y)(1 + \delta), \qquad |\delta| \le u$$

El épsilon de la máquina marca el tamaño del escalón más pequeño que puede sumarse a $1.0$ sin que el resultado vuelva a redondearse a $1.0$ ($1.0 + \epsilon_{\text{mach}} > 1.0$). Como al redondear al vecino más cercano el error nunca supera la mitad del escalón entre vecinos, la unidad de redondeo $u$ vale exactamente la mitad de $\epsilon_{\text{mach}}$ (es decir, $u = 2^{-24} \approx 5.96 \times 10^{-8}$ en `binary32` y $u = 2^{-53} \approx 1.11 \times 10^{-16}$ en `binary64`). Conviene notar que parte de la literatura anglosajona llama directamente $\epsilon_{\text{mach}}$ a la unidad de redondeo $u$, mientras que el estándar IEEE 754 reserva $\epsilon_{\text{mach}} = 2^{-(p-1)}$ para el espaciado en $1.0$ y $u = \frac{1}{2}\epsilon_{\text{mach}}$ para la cota de error relativo. En todo sistema práctico se cumple la jerarquía estricta:

$$0 < \text{UFL} < u < \epsilon_{\text{mach}} < \text{OFL}$$

El teorema del modelo estándar afirma algo extraordinario: cada suma, resta, multiplicación o división aislada en hardware IEEE 754 es tan exacta como tomar el resultado matemático real y perturbarlo en a lo sumo una fracción $u$. Desde el punto de vista del análisis hacia atrás, $\text{fl}(x + y) = x(1 + \delta) + y(1 + \delta)$ equivale a sumar exactamente dos operandos ligeramente perturbados en a lo sumo $u$.

Pensemos en una regla de carpintero de $2\text{ metros}$ de largo cuyas divisiones más finas están marcadas cada $1\text{ milímetro}$. La distancia de $1\text{ mm}$ respecto a una referencia de $1\text{ metro}$ equivale al épsilon de máquina ($\epsilon_{\text{mach}} = 10^{-3}$): es la menor variación que la escala puede registrar. Al medir cualquier pieza y redondear a la raya más próxima, el error máximo cometido será de medio milímetro, lo cual corresponde a la unidad de redondeo ($u = 0.5\text{ mm}$). Por otra parte, la longitud total de $2\text{ metros}$ de la regla equivale al nivel de desbordamiento ($\text{OFL}$): aumentar el largo de la regla permite medir objetos más grandes, pero no mejora su resolución milimétrica.

> [!QUESTION] ¿Cómo puede calcularse $\epsilon_{\text{mach}}$ en una sola línea de código sin conocer la arquitectura del procesador?
> 
> William Kahan y Cleve Moler demostraron que la expresión:
> 
> $$\text{eps} = |3.0 \times (4.0 / 3.0 - 1.0) - 1.0|$$
> 
> devuelve exactamente $\epsilon_{\text{mach}} = 2^{-(p-1)}$ en cualquier hardware binario ($\beta = 2$) con redondeo al más cercano. Esto ocurre porque $4/3 = (1.010101\dots)_2$ se redondea al bit $p$-ésimo con un error de $\frac{1}{3} 2^{-(p-1)}$; al restar $1.0$, el desplazamiento normalizador amplifica ese error por un factor de $3$, recuperando exactamente $2^{-(p-1)}$. Sin embargo, en un hipotético computador ternario ($\beta = 3$), $4/3 = (1.1)_3$ se representaría de forma exacta y la fórmula devolvería erróneamente $0$.

## 3.3. Ruptura de las Leyes Algebraicas Elementales

Aunque cada operación individual satisface $\text{fl}(x \odot y) = (x \odot y)(1 + \delta)$, el encadenamiento de operaciones rompe propiedades algebraicas fundamentales de los números reales. La suma y la multiplicación en punto flotante conservan la conmutatividad ($\text{fl}(x + y) = \text{fl}(y + x)$), pero pierden la asociatividad y la distributividad.

Para evidenciar la falla de la asociatividad, elijamos un número positivo $\epsilon$ ligeramente menor que la unidad de redondeo $u$ (por ejemplo, $\epsilon = 0.4\,\epsilon_{\text{mach}} < u$). Al evaluar la agrupación izquierda $\text{fl}(\text{fl}(1 + \epsilon) + \epsilon)$:

$$\text{fl}(1 + \epsilon) = 1 \implies \text{fl}(\text{fl}(1 + \epsilon) + \epsilon) = \text{fl}(1 + \epsilon) = 1$$

Sin embargo, si agrupamos primero los dos términos pequeños a la derecha, $\text{fl}(\epsilon + \epsilon) = 2\epsilon = 0.8\,\epsilon_{\text{mach}} > u$, superando el umbral de redondeo alrededor de $1.0$:

$$\text{fl}(1 + \text{fl}(\epsilon + \epsilon)) = \text{fl}(1 + 2\epsilon) = 1 + \epsilon_{\text{mach}} > 1$$

Por consiguiente, $(1 \oplus \epsilon) \oplus \epsilon \neq 1 \oplus (\epsilon \oplus \epsilon)$. Este mismo fenómeno provoca que la serie armónica divergente $\sum_{n=1}^{\infty} \frac{1}{n}$ converja a un valor finito en aritmética de punto flotante: mucho antes de que $1/n$ sufra underflow, la suma parcial $S_{n-1} = \sum_{k=1}^{n-1} \frac{1}{k}$ crece lo suficiente como para que el término entrante satisfaga $\frac{1}{n} < u \cdot S_{n-1}$, momento a partir del cual cada nuevo sumando es absorbido por el redondeo y la suma queda congelada indefinidamente.

# 4. Técnicas de Reformulación Numérica

En el cálculo numérico sobre precisión finita, dos expresiones algebraicamente idénticas en $\mathbb{R}$ pueden comportarse de forma opuesta en $\mathbb{F}$: una puede destruir por completo las cifras significativas, mientras que otra conserva la exactitud completa de la máquina.

## 4.1. Cancelación Catastrófica

La cancelación catastrófica ocurre cuando se restan dos números de igual signo y magnitud muy próxima ($x \approx y$) que ya contienen errores previos de redondeo o incertidumbre de medición en sus dígitos menos significativos.

Paradójicamente, la operación de resta en sí misma no comete error de redondeo alguno: por el Lema de Sterbenz, si dos números binarios positivos satisfacen $\frac{1}{2} \le \frac{x}{y} \le 2$, sus mantisas alineadas coinciden en los bits líderes y su diferencia exacta $x - y$ cabe sin pérdida alguna dentro de $p$ bits. El desastre ocurre porque al anularse entre sí las cifras principales confiables, los bits inferiores contaminados por errores de redondeo previos se desplazan hacia la izquierda hasta ocupar las posiciones más significativas del resultado.

Por ejemplo, en aritmética decimal de $4$ dígitos, al restar $0.5462 - 0.5460 = 0.0002 = 0.2000 \times 10^{-3}$, los tres primeros dígitos significativos desaparecen por completo y el error relativo se dispara si la cuarta cifra arrastraba un redondeo previo. De manera análoga, evaluar la serie de Taylor de la función exponencial para argumentos negativos grandes ($x > 0$):

$$e^{-x} = 1 - x + \frac{x^2}{2!} - \frac{x^3}{3!} + \frac{x^4}{4!} - \cdots$$

produce un fracaso total en punto flotante, pues términos intermedios gigantescos de signos alternos se cancelan entre sí dejando únicamente ruido de redondeo. La solución estable consiste en evitar los signos alternos evaluando $e^x$ (suma de términos estrictamente positivos) y tomando luego su recíproco $e^{-x} = \frac{1}{e^x}$.

## 4.2. Absorción en Sumas de Magnitudes Dispares

La absorción es el problema inverso a la cancelación y ocurre al sumar dos números de magnitudes muy dispares ($\vert{}x\vert{} \gg \vert{}y\vert{}$). Para sumar en punto flotante, el hardware debe igualar primero los exponentes desplazando la mantisa del operando menor $y$ hacia la derecha $E_x - E_y$ posiciones.

Si $E_x - E_y > p$, toda la mantisa de $y$ queda desplazada fuera del ancho del registro y se pierde por completo: $\text{fl}(x + y) = x$ (absorción total). Si $0 < E_x - E_y \le p$, los bits inferiores de $y$ caen fuera del registro (absorción parcial), de modo que al acumular millones de sumandos pequeños sobre una base grande, el error de truncamiento de mantisa se acumula linealmente como $O(N \cdot u)$.

## 4.3. Estrategias de Estabilización Algebraica y Algorítmica

Para neutralizar la cancelación catastrófica y la absorción sin necesidad de recurrir a aritmética de precisión múltiple en software, se emplean cuatro estrategias fundamentales:

1. **Fórmula Cuadrática Estable (Identidad de Viète):** Al resolver $ax^2 + bx + c = 0$ cuando $b^2 \gg 4ac$, el radical $\sqrt{b^2 - 4ac}$ resulta casi igual a $|b|$. En la fórmula tradicional $x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$, una de las dos elecciones de signo suma cantidades de igual signo (operación estable), mientras que la otra resta dos números casi iguales (cancelación catastrófica). Para evitarlo, se calcula primero la raíz estable $x_1$ forzando que ambos términos del numerador tengan el mismo signo mediante $-\text{sign}(b)$, y se obtiene la segunda raíz $x_2$ aplicando la relación de Viète $x_1 x_2 = c/a$ (o racionalizando el numerador):

$$x_1 = \frac{-b - \text{sign}(b)\sqrt{b^2 - 4ac}}{2a}, \qquad x_2 = \frac{c}{a \cdot x_1}$$

	Adicionalmente, cuando los coeficientes son extremadamente grandes o pequeños, conviene dividir previamente $a, b, c$ por $\max(|a|, |b|, |c|)$ para evitar overflow o underflow innecesario al calcular $b^2$ y $4ac$.

2. **Racionalización y Factorización:** Cuando aparece una diferencia de raíces cuadradas cercanas como $\sqrt{x + 1} - \sqrt{x}$ para $x \gg 1$, multiplicar y dividir por el conjugado $\sqrt{x + 1} + \sqrt{x}$ transforma la resta en una suma estable en el denominador: $\frac{1}{\sqrt{x + 1} + \sqrt{x}}$. De igual modo, evaluar $(x - y)(x + y)$ evita el desbordamiento y la cancelación que produce $x^2 - y^2$ cuando $x \approx y$.

3. **Identidades Trigonométricas y Desarrollos de Taylor:** Cerca de singularidades removibles donde numerador y denominador tienden a cero, se sustituyen las restas por identidades exactas o series locales. Por ejemplo, $1 - \cos(x)$ se reemplaza por $2\sin^2(x/2)$ para $|x| \ll 1$, y $\frac{e^x - 1}{x}$ se evalúa mediante su serie de Taylor $1 + \frac{x}{2!} + \frac{x^2}{3!} + \cdots$ (o la primitiva IEEE `expm1(x)/x`).

4. **Algoritmo de Suma Compensada de Kahan:** Para acumular sumas largas evitando la absorción de sumandos pequeños, William Kahan diseñó un algoritmo que captura en una variable auxiliar $c$ los bits de orden bajo descartados en cada suma y los reinyecta en la iteración siguiente.

> [!QUOTE] **Teorema 1:** Suma Compensada de Kahan
> 
> Dada una secuencia de números en punto flotante $x_1, x_2, \dots, x_N \in \mathbb{F}$, el algoritmo mantiene un acumulador principal $s$ y una variable de compensación $c$:
> 
> $$s = x_1, \qquad c = 0$$
> 
> Para cada $i = 2, \dots, N$:
> 
> $$y_i = x_i - c, \qquad t = s + y_i, \qquad c = (t - s) - y_i, \qquad s = t$$

Aunque en aritmética real exacta la expresión $(t - s) - y_i = (s + y_i - s) - y_i$ sería idénticamente cero, en aritmética de punto flotante la operación $\text{fl}(t - s)$ recupera la parte de $y_i$ que efectivamente sobrevivió al redondeo dentro de $t$, de modo que al restarle $y_i$ se obtiene con signo negativo el error de redondeo exacto cometido en ese paso. Con apenas cuatro operaciones flotantes por iteración, la suma de Kahan reduce la cota de error de $O(N \cdot u)$ a $O(u + N u^2)$, logrando en `float32` una exactitud casi equivalente a la de `float64`.

| Patología Numérica | Expresión Ingenua (Inestable) | Mecanismo de Falla                                     | Reformulación Estable en $\mathbb{F}$ |
| --- | --- | --- | --- |
| **Raíces cuadráticas** ($b^2 \gg 4ac$) | $x_{1,2} = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$ | Cancelación cuando $\text{sign}(\pm) = \text{sign}(b)$ | $x_1 = \frac{-b - \text{sign}(b)\sqrt{b^2 - 4ac}}{2a}$, $x_2 = \frac{c}{a x_1}$ |
| **Diferencia de raíces** ($x \gg 1$) | $\sqrt{x + 1} - \sqrt{x}$ | Cancelación de dígitos líderes idénticos               | $\frac{1}{\sqrt{x + 1} + \sqrt{x}}$ |
| **Coseno ángulo pequeño** ($\vert{}x\vert{} \ll 1$) | $\frac{1 - \cos(x)}{x^2}$ | $\text{fl}(\cos(x)) = 1$ cuando $x^2/2 < u$            | $\frac{1}{2}\left(\frac{\sin(x/2)}{x/2}\right)^2$ |
| **Exponencial cercana** ($\vert{}x\vert{} \ll 1$) | $\frac{e^x - 1}{x}$ | Cancelación en $e^x - 1$ ($\text{fl}(e^x) = 1$)        | $1 + \frac{x}{2!} + \frac{x^2}{3!} + \cdots$ o $\frac{\text{expm1}(x)}{x}$ |
| **Punto medio** en $[a, b]$ | $m = \frac{a + b}{2}$ | Overflow en $a + b$ o $m \notin [a, b]$                | $m = a + \frac{b - a}{2}$ |
| **Suma masiva** ($\sum_{i=1}^N x_i$) | Acumulación secuencial $s \leftarrow s + x_i$ | Absorción (*swamping*), error $O(N \cdot u)$           | Suma compensada de Kahan o suma por pares |

# 5. Compromisos de Diseño en Arquitectura y Simulación Científica

La elección entre `binary32` (`float32`) y `binary64` (`float64`) constituye una decisión importante en situaciones de alto rendimiento. Aunque `binary64` ofrece más del doble de bits de mantisa y una unidad de redondeo nueve órdenes de magnitud menor ($1.11 \times 10^{-16}$ frente a $5.96 \times 10^{-8}$), utilizar precisión doble por defecto conlleva penalizaciones severas de hardware:

1. **Huella de memoria y ancho de banda:** Un arreglo de $10^9$ variables en `float64` consume $8\text{ GB}$ de memoria RAM o VRAM, mientras que en `float32` ocupa exactamente la mitad ($4\text{ GB}$). En los procesadores modernos, el verdadero cuello de botella de la mayoría de los algoritmos científicos no es la velocidad de la unidad aritmética, sino la transferencia de datos desde la memoria principal hacia los registros del procesador; reducir el tamaño de palabra a la mitad duplica instantáneamente la cantidad de datos que caben en las memorias caché L1/L2 y duplica el ancho de banda efectivo.

2. **Rendimiento en GPU y unidades vectoriales (SIMD):** Las unidades de procesamiento gráfico (GPU) y los aceleradores matriciales modernos poseen muchas más unidades aritméticas de $32\text{ bits}$ (e incluso de $16\text{ bits}$ como `float16` o `bfloat16`) que de $64\text{ bits}$, alcanzando rendimientos entre $2\times$ y $32\times$ superiores en precisión simple frente a precisión doble.

3. Acumulación de error en simulaciones iterativas largas: En simulaciones que ejecutan millones de pasos temporales (como dinámica molecular, predicción meteorológica o mecánica orbital) o en sistemas lineales mal condicionados, el error acumulado de orden $O(N \cdot u)$ en `float32` degrada rápidamente las leyes de conservación física, obligando a emplear `float64` o arquitecturas de precisión mixta (*mixed precision*, donde los datos se almacenan y multiplican en `float32`, pero las sumas de reducción y los residuos críticos se acumulan en `float64` o mediante Kahan).

# 6.  Ejercicios Prácticos Resueltos

## 6.1. Absorción y Cancelación Catastrófica en Finanzas

> [!EXAMPLE] **Ejemplo 1:** El Ataque de los Centavos Fantasma
> 
> Un sistema bancario mantiene un fondo institucional con un saldo inicial elevado $S_0 = 10^9$ unidades monetarias y procesa secuencialmente $N = 10^7$ micro-transacciones de intereses de $\epsilon_i = 10^{-2}$ ($0.01$ unidades monetarias cada una) utilizando aritmética IEEE 754 de precisión simple (`float32`).
> 
> 1. Calcule analíticamente el espaciado entre números flotantes vecinos $\text{ulp}(S_0)$ alrededor de $10^9$ y demuestre por qué la acumulación secuencial ingenua $S \leftarrow \text{fl}(S + \epsilon_i)$ pierde el $100\%$ de los intereses generados, provocando además cancelación catastrófica al auditar la variación neta $\Delta V = V_{\text{final}} - S_0$.
> 
> 2. Trace paso a paso cómo el **algoritmo de suma compensada de Kahan** en `float32` recupera los fondos perdidos sin cambiar el tipo de dato.

El propósito de este caso de estudio es demostrar cómo la disparidad de escalas entre un saldo base grande y micro-transacciones continuas provoca la desaparición silenciosa de fondos en hardware real (`float32`), ilustrando directamente los escenarios de absorción y balances diferenciales del Taller 1. Analizaremos primero el ancho del intervalo binario que contiene a $S_0$ para cuantificar el umbral de redondeo, y luego ejecutaremos la traza algebraica de la compensación de Kahan.

**1. Cálculo del valor exacto de referencia y de la variación neta esperada:**

Sumando exactamente las $N = 10^7$ transacciones de $\epsilon_i = 0.01$ al capital inicial $S_0 = 10^9$, la variación neta verdadera y el saldo final exacto son:

$$\Delta V_{\text{ref}} = \sum_{i=1}^{10^7} 0.01 = 10^7 \times 10^{-2} = 10^5 = 100\,000$$

$$S_{\text{ref}} = S_0 + \Delta V_{\text{ref}} = 10^9 + 10^5 = 1\,000\,100\,000$$

**2. Determinación del espaciado $\text{ulp}(S_0)$ y diagnóstico de absorción total en `float32`:**

En precisión simple IEEE 754 ($p = 24$ bits de mantisa), ubicamos $S_0 = 10^9$ entre dos potencias consecutivas de $2$:

$$2^{29} = 536\,870\,912 \le 10^9 < 1\,073\,741\,824 = 2^{30}$$

El exponente binario de $S_0$ es por tanto $E = 29$. Calculamos la separación absoluta entre dos números `float32` consecutivos en esa escala:

$$\text{ulp}(10^9) = 2^{E - p + 1} = 2^{29 - 24 + 1} = 2^6 = 64$$

Bajo la regla de redondeo al más cercano, cualquier incremento menor que la mitad de $\text{ulp}(10^9)$, es decir, menor que $\frac{64}{2} = 32$, se redondea a cero al sumarse con $10^9$. Como cada micro-transacción vale $\epsilon_i = 0.01 \ll 32$, en cada una de las $10^7$ iteraciones ocurre:

$$\text{fl}_{32}(10^9 + 0.01) = 10^9$$

Al finalizar el bucle ingenuo, el saldo reportado es $S_{\text{ingenuo}} = 10^9$, generando una pérdida absoluta de $E_{\text{abs}} = |10^9 - 1\,000\,100\,000| = 100\,000$ unidades monetarias. Al auditar la variación neta mediante resta de balances, $V_{\text{final}} - S_0 = 10^9 - 10^9 = 0$, lo que representa un error relativo del $100\%$ en la ganancia del fondo.

**3. Traza paso a paso de la corrección mediante Suma Compensada de Kahan en `float32`:**

Inicializamos $s = 10^9$ y $c = 0.0$ en `float32` (donde $\epsilon_{\text{fl}} = \text{fl}_{32}(0.01) \approx 0.0099999998$) y ejecutamos las primeras iteraciones:

* **Iteración $i = 1$:** Calculamos el sumando corregido $y_1 = \text{fl}_{32}(\epsilon_{\text{fl}} - 0) = \epsilon_{\text{fl}}$ y la suma provisional $t_1 = \text{fl}_{32}(10^9 + \epsilon_{\text{fl}}) = 10^9$. Al actualizar la compensación:

$$c_1 = \text{fl}_{32}\big(\text{fl}_{32}(t_1 - s) - y_1\big) = \text{fl}_{32}\big((10^9 - 10^9) - \epsilon_{\text{fl}}\big) = -\epsilon_{\text{fl}}, \qquad s_1 = 10^9$$

La variable $c_1$ captura íntegramente el céntimo que fue rechazado por el acumulador $s_1$.

* **Iteraciones $i = 2 \dots 3200$:** En cada paso, $-c_{i-1}$ se suma a $\epsilon_{\text{fl}}$ antes de tocar $s$, acumulando los céntimos en $y_i \approx i \times 0.01$ mientras $s_i$ permanece en $10^9$. Al completar $3200$ pasos, $-c_{3200} \approx 32.00$.

* **Iteración $i = 3201$ (cruce del umbral de redondeo):** El término corregido alcanza $y_{3201} \approx 32.01 > \frac{1}{2}\text{ulp}(10^9) = 32$. Al sumarlo a $s_{3200} = 10^9$, el resultado supera la mitad del escalón binario y salta exactamente un $\text{ulp}$ hacia arriba:

$$t_{3201} = \text{fl}_{32}(10^9 + 32.01) = 10^9 + 64 = 1\,000\,000\,064$$

Inmediatamente, la variable de compensación registra el exceso de $64 - 32.01 = 31.99$ para descontarlo en las siguientes iteraciones:

$$c_{3201} = \text{fl}_{32}\big((1\,000\,000\,064 - 10^9) - 32.01\big) = +31.99, \qquad s_{3201} = 1\,000\,000\,064$$

**4. Resultado final y comparación de exactitud:**

Repitiendo este ciclo de acumulación y descarga en saltos de $64$ a lo largo de las $N = 10^7$ transacciones, Kahan transfiere la totalidad de las $100\,000$ unidades monetarias al acumulador principal, entregando $S_{\text{Kahan}} = 1\,000\,099\,968$ (el número `float32` más cercano posible a $10^9 + 10^7 \cdot \text{fl}_{32}(0.01)$). El error absoluto se reduce de $100\,000$ a apenas $32$ unidades (el mínimo inevitable impuesto por la resolución $\text{ulp}(10^9) = 64$), reduciendo el error relativo en $\Delta V$ del $100\%$ al $0.032\%$ sin abandonar la precisión simple.

## 6.2. Refactorización de Expresiones Inestables en Aritmética Simulada de 4 Dígitos

> [!EXAMPLE] **Ejemplo 2:** Refactorización de Expresiones Inestables en Aritmética Simulada de 4 Dígitos
> 
> Considere un sistema de punto flotante decimal normalizado ($\beta = 10$) con $p = 4$ dígitos significativos y regla de redondeo al más cercano. Evalúe en este sistema:
> 1. La función $f(x) = \sqrt{x^2 + 1} - x$ para $x = 10^8$, comparando su evaluación directa frente a su forma racionalizada estable.
> 
> 2. La función $g(x) = \frac{1 - \cos(x)}{x^2}$ para $x = 10^{-8}$, comparando su evaluación directa frente a su reformulación mediante la identidad trigonométrica del ángulo medio.

El objetivo de este ejercicio es contrastar cuantitativamente el colapso de precisión que sufren las expresiones mal formuladas cuando operan en regímenes asintóticos extremos ($x \gg 1$ o $|x| \ll 1$) frente a la estabilidad total obtenida al eliminar las sustracciones entre términos casi idénticos. En cada apartado determinaremos primero el valor verdadero de referencia y luego ejecutaremos paso a paso las operaciones redondeadas a $4$ cifras significativas.

**1. Análisis y evaluación de $f(x) = \sqrt{x^2 + 1} - x$ en $x = 10^8$:**

* **Valor verdadero de referencia:** Mediante la expansión $\sqrt{x^2 + 1} = x\sqrt{1 + x^{-2}} = x\left(1 + \frac{1}{2x^2} - \frac{1}{8x^4} + \cdots\right)$, el valor exacto para $x = 10^8$ es:

$$f(10^8) = \frac{1}{2 \times 10^8} - \frac{1}{8 \times 10^{24}} + \cdots \approx 5.000 \times 10^{-9}$$

* **Evaluación directa (inestable):** Calculamos cada operación redondeando a $p = 4$ dígitos significativos:
* Cuadrado: $\text{fl}(x^2) = \text{fl}\big((1.000 \times 10^8)^2\big) = 1.000 \times 10^{16}$.
* Suma interna (absorción total, pues $10^{16}$ y $10^0$ difieren en $16 > 4$ órdenes de magnitud):

$$\text{fl}(1.000 \times 10^{16} + 1.000) = 1.000 \times 10^{16}$$

* Raíz cuadrada: $\text{fl}\big(\sqrt{1.000 \times 10^{16}}\big) = 1.000 \times 10^8$.
* Resta final (cancelación catastrófica): $\hat{f}_{\text{dir}}(10^8) = \text{fl}(1.000 \times 10^8 - 1.000 \times 10^8) = 0$.
* **Error relativo:** $E_{\text{rel}} = \frac{|0 - 5.000 \times 10^{-9}|}{5.000 \times 10^{-9}} = 1 = 100\%$ ($0$ dígitos correctos).

* **Refactorización por racionalización (estable):** Multiplicamos y dividimos por el conjugado $\sqrt{x^2 + 1} + x$ para eliminar la resta del numerador:

$$f_{\text{est}}(x) = \frac{(\sqrt{x^2 + 1} - x)(\sqrt{x^2 + 1} + x)}{\sqrt{x^2 + 1} + x} = \frac{(x^2 + 1) - x^2}{\sqrt{x^2 + 1} + x} = \frac{1}{\sqrt{x^2 + 1} + x}$$

Evaluando en $4$ dígitos significativos para $x = 10^8$:

* Radical redondeado: $\text{fl}\big(\sqrt{x^2 + 1}\big) = 1.000 \times 10^8$.
* Suma en el denominador (sin cancelación): $\text{fl}(1.000 \times 10^8 + 1.000 \times 10^8) = 2.000 \times 10^8$.
* Cociente final: $\hat{f}_{\text{est}}(10^8) = \text{fl}\left(\frac{1.000}{2.000 \times 10^8}\right) = 5.000 \times 10^{-9}$.
* **Error relativo:** $E_{\text{rel}} \approx 0\%$ (se conservan íntegros los $4$ dígitos significativos).

**2. Análisis y evaluación de $g(x) = \frac{1 - \cos(x)}{x^2}$ en $x = 10^{-8}$:**

* **Valor verdadero de referencia:** Sustituyendo $\cos(x) = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \cdots$ en $g(x)$, el valor exacto para $x = 10^{-8}$ es:

$$g(10^{-8}) = \frac{1}{2} - \frac{10^{-16}}{24} + \cdots \approx 5.000 \times 10^{-1} = 0.5000$$

* **Evaluación directa (inestable):** Ejecutamos las operaciones en $p = 4$ dígitos significativos:
* Evaluación del coseno: $\cos(10^{-8}) = 1 - 0.5 \times 10^{-16} + \cdots = 0.99999999999999995\dots$. Al redondear a $4$ dígitos significativos, $\text{fl}(\cos(10^{-8})) = 1.000$.

* Numerador (cancelación catastrófica): $\text{fl}(1.000 - 1.000) = 0$.

* Denominador: $\text{fl}\big((1.000 \times 10^{-8})^2\big) = 1.000 \times 10^{-16}$.
* Cociente final: $\hat{g}_{\text{dir}}(10^{-8}) = \text{fl}\left(\frac{0}{1.000 \times 10^{-16}}\right) = 0$.

* **Error relativo:** $E_{\text{rel}} = \frac{|0 - 0.5000|}{0.5000} = 1 = 100\%$.

* **Refactorización trigonométrica mediante ángulo medio (estable):** Aplicamos la identidad $1 - \cos(x) = 2\sin^2(x/2)$ para reemplazar la resta por un producto de senos:

$$g_{\text{est}}(x) = \frac{2\sin^2(x/2)}{x^2} = \frac{1}{2}\left(\frac{\sin(x/2)}{x/2}\right)^2$$

Evaluando en $4$ dígitos significativos para $x = 10^{-8}$:

* Semiángulo: $\text{fl}(x/2) = \text{fl}\left(\frac{1.000 \times 10^{-8}}{2.000}\right) = 5.000 \times 10^{-9}$.
* Seno del semiángulo (como $\sin(z) = z - \frac{z^3}{6} + \cdots$, para $z = 5.000 \times 10^{-9}$ la desviación respecto a $z$ es de orden $10^{-26}$, por lo que $\text{fl}(\sin(z)) = z$ sin pérdida de precisión): $\text{fl}\big(\sin(5.000 \times 10^{-9})\big) = 5.000 \times 10^{-9}$.
* Cociente interno: $\text{fl}\left(\frac{5.000 \times 10^{-9}}{5.000 \times 10^{-9}}\right) = 1.000$.
* Producto final: $\hat{g}_{\text{est}}(10^{-8}) = \text{fl}\big(0.5000 \times (1.000)^2\big) = 5.000 \times 10^{-1} = 0.5000$.
* **Error relativo:** $E_{\text{rel}} \approx 0\%$ (se recuperan todos los dígitos significativos del límite real).

| Expresión Evaluada               | Argumento     | Valor Verdadero        | Evaluación Directa ($p=4$) | Error Relativo Directo | Evaluación Refactorizada ($p=4$) | Error Relativo Estable |
| -------------------------------- | ------------- | ---------------------- | -------------------------- | ---------------------- | -------------------------------- | ---------------------- |
| $f(x) = \sqrt{x^2 + 1} - x$      | $x = 10^8$    | $5.000 \times 10^{-9}$ | $0$                        | $100\%$                | $5.000 \times 10^{-9}$           | $\approx 0\%$          |
| $g(x) = \frac{1 - \cos(x)}{x^2}$ | $x = 10^{-8}$ | $5.000 \times 10^{-1}$ | $0$                        | $100\%$                | $5.000 \times 10^{-1}$           | $\approx 0\%$          |

---

> [!RESOURCES] REFERENCIAS
> - **Burden, Hernández L., Faires, J. D.** *Análisis numérico* (10.ª ed.). Cengage Learning.
> - **De Boor, C.** *A Practical Guide to Splines*. Springer-Verlag.
> - **Hildebrand, F. B.** *Introduction to Numerical Analysis*. Dover Publications.
> - **Powell, M. J. D.** *Approximation Theory and Methods*. Cambridge University Press.
> - **Schultz, M. H.** *Spline Analysis*. Prentice-Hall.