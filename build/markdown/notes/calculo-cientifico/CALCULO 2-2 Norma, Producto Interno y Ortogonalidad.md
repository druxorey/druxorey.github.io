---
created: 2026-12-03 23:16
title: Norma, Producto Interno y Ortogonalidad
semester: 5
subject:
  - "[[CALCULO 0-0 Nota Informativa|Cálculo Científico]]"
unit: 2
status: done
---

<h1 id="main-title"  align="center"> Norma, Producto Interno y Ortogonalidad </h1>

> [!TLDR] SÍNTESIS 
> El análisis cuantitativo de sistemas en alta dimensión requiere una **jerarquía métrica** que unifique las nociones de **normas vectoriales**, **normas matriciales inducidas** y **productos internos**, extendiendo conceptos geométricos clásicos de longitud, distancia y ángulo. Mediante el uso de **espacios normados** y **espacios con producto interno**, es posible evaluar la convergencia numérica, cuantificar deformaciones lineales y garantizar la estabilidad mediante **matrices ortogonales**, optimizando el cálculo científico frente a incertidumbres y errores de redondeo.

Si un procedimiento genera una secuencia de estimaciones sucesivas, es indispensable decidir con rigor si dos estados están realmente «cerca» entre sí, cuánto se ha reducido la discrepancia respecto al paso anterior o qué tan sensible resulta una transformación ante pequeñas incertidumbres en los datos iniciales.

Mientras que medir la longitud de una flecha en un plano bidimensional es sencillo, el cálculo científico opera simultáneamente con listas de millones de variables, tablas de datos y curvas continuas. Sin una arquitectura matemática unificada que extienda las nociones de longitud, distancia y perpendicularidad a todos estos objetos sin ambigüedades, resulta imposible formular criterios de parada confiables ni garantizar que las operaciones geométricas conserven la estabilidad de los datos.

# 1. Medición de Distancia y Tamaño

Para evaluar si una sucesión de vectores $\{x^{(k)}\}$ se acerca hacia un límite $x^*$ o para acotar el tamaño de un error $e = \hat{x} - x$, un espacio vectorial debe enriquecerse con una función que asigne a cada objeto una magnitud numérica no negativa. El punto de partida más elemental consiste en distinguir entre medir la separación entre dos objetos (distancia) y medir la longitud propia de un objeto respecto al origen (norma).

## 1.1. Distancia y Axiomas de Norma

La herramienta geométrica más básica que puede definirse sobre un conjunto es una función de distancia, análoga a una cinta métrica que únicamente indica qué tan separados están dos puntos entre sí, sin necesidad de saber sumar vectores ni multiplicarlos por escalares. 

> [!QUOTE] **Definición 1:** Espacio Métrico
> 
> Sea $V$ un espacio vectorial sobre el cuerpo de escalares $\mathbb{F}$ ($\mathbb{R}$ o $\mathbb{C}$). Una función $d : V \times V \to \mathbb{R}$ es una **métrica** si para todo $x, y, z \in V$ satisface:
> 
> - **No negatividad y definitividad:** $d(x, y) \ge 0$, y $d(x, y) = 0 \iff x = y$.
> - **Simetría:** $d(x, y) = d(y, x)$.
> - **Desigualdad triangular:** $d(x, z) \le d(x, y) + d(y, z)$.
> 
> El par $(V, d)$ se denomina **espacio métrico**.

Una métrica $d(x, y)$ recibe dos puntos y devuelve la separación entre ellos, exigiendo que la distancia sea siempre positiva (cero solo si ambos puntos coinciden), que ir de $x$ a $y$ mida lo mismo que regresar de $y$ a $x$, y que hacer escala en un punto intermedio $z$ nunca acorte el camino directo. Sin embargo, en un espacio vectorial necesitamos además una medida de «tamaño» o longitud que respete las proporciones al estirar o encoger un vector: esta herramienta es la norma vectorial.

> [!QUOTE] **Definición 2:** Norma Vectorial
> 
> Sea $V$ un espacio vectorial sobre el cuerpo de escalares $\mathbb{F}$. Una aplicación $\lVert \cdot \rVert : V \to \mathbb{R}$ es una **norma** si para todo $x, y \in V$ y todo escalar $\alpha \in \mathbb{F}$ verifica los tres axiomas siguientes:
> 
> - **No negatividad y definitividad:** $\lVert x \rVert \ge 0$, y además $\lVert x \rVert = 0 \iff x = \mathbf{0}$.
> - **Homogeneidad absoluta:** $\lVert \alpha x \rVert = \lvert \alpha \rvert \lVert x \rVert$.
> - **Desigualdad triangular:** $\lVert x + y \rVert \le \lVert x \rVert + \lVert y \rVert$.
> 
> El par $(V, \lVert \cdot \rVert)$ se denomina **espacio normado**.

Una norma $\lVert x \rVert$ mide el tamaño o longitud de un vector individual desde el origen $\mathbf{0}$. El primer axioma exige que ningún vector tenga longitud negativa y que el único vector con tamaño cero sea el vector nulo; el segundo axioma (homogeneidad) garantiza que si multiplicamos un vector por un factor de escala $\alpha$ (por ejemplo, duplicándolo o invirtiendo su sentido con $-1$), su longitud se multiplique por $\lvert \alpha \rvert$; y el tercer axioma (desigualdad triangular) expresa que caminar directamente desde el origen hasta $x + y$ nunca es más largo que caminar primero hasta $x$ y luego recorrer el tramo $y$ (Teorema de Pitágoras).

Un hecho fundamental es que toda norma induce (fabrica) automáticamente una métrica: si ya sabemos medir el tamaño de cualquier vector, la distancia entre dos vectores $x$ e $y$ se obtiene simplemente formando el vector diferencia $x - y$ que los conecta y midiendo su tamaño:

$$d(x, y) = \lVert x - y \rVert$$

## 1.2. Normas Clásicas en $\mathbb{F}^n$ y Geometría de la Bola Unitaria

En el espacio de tuplas $\mathbb{F}^n$, existe una familia paramétrica de normas conocida como normas $L_p$ (o normas de Hölder), de la cual destacan tres casos particulares de uso constante en el cálculo científico.

> [!QUOTE] **Definición 3:** Familia de Normas $L_p$ en $\mathbb{F}^n$
> 
> Sea $x = (x_1, x_2, \dots, x_n)^T \in \mathbb{F}^n$ y sea un número real $p \ge 1$. Se define la **norma-$p$** de $x$ como:
> 
> $$\lVert x \rVert_p = \left( \sum_{i=1}^n \lvert x_i \rvert^p \right)^{1/p}$$
> 
> Los tres casos fundamentales de esta familia son:
> 
> 1. **Norma uno ($p = 1$):** $\lVert x \rVert_1 = \sum_{i=1}^n \lvert x_i \rvert$.
> 2. **Norma euclídea o norma dos ($p = 2$):** $\lVert x \rVert_2 = \left( \sum_{i=1}^n \lvert x_i \rvert^2 \right)^{1/2}$.
> 3. **Norma infinito o del máximo ($p \to \infty$):** $\lVert x \rVert_\infty = \max_{1 \le i \le n} \lvert x_i \rvert$.

Cada una de estas tres normas representa una manera distinta de medir el «tamaño» o la magnitud total de un vector $x = (x_1, x_2, \dots, x_n)^T \in \mathbb{R}^n$ a partir de sus componentes individuales:

- **Norma $L_1$ (Distancia de Manhattan):** Mide la magnitud del vector sumando directamente los valores absolutos de todas sus coordenadas, una por una. Contabiliza el desplazamiento acumulado al recorrer cada eje coordenado por separado, de modo que todas las componentes aportan exactamente su propio valor al total sin combinar direcciones.

- **Norma $L_2$ (Euclídea):** Mide la distancia geométrica directa en línea recta desde el origen hasta el extremo del vector, generalizando el teorema de Pitágoras a $n$ dimensiones. Integra todas las coordenadas de manera equilibrada (elevándolas al cuadrado antes de sumarlas y extraer la raíz), lo que corresponde a la noción habitual de longitud en el espacio.

- **Norma $L_\infty$ ($\lVert x \rVert_\infty = \max_{1 \le i \le n} \lvert x_i \rvert$):** Evalúa el tamaño del vector fijándose exclusivamente en su componente de mayor magnitud absoluta e ignorando por completo las demás. En palabras sencillas, mide el «peor caso» o el desplazamiento máximo registrado en una sola coordenada, sin importar el valor de las otras componentes mientras no superen a esa mayor.

Para visualizar cómo cada norma distorsiona la noción de tamaño, analizamos la bola unitaria cerrada $B_p = \{ x \in \mathbb{R}^2 : \lVert x \rVert_p \le 1 \}$, es decir, el conjunto de todos los puntos del plano cuya distancia al origen es menor o igual a $1$:

1. **Para $p = 1$ (El Rombo):** La condición $\lvert x_1 \rvert + \lvert x_2 \rvert \le 1$ delimita un rombo (un cuadrado inclinado $45^\circ$) cuyos cuatro vértices se ubican sobre los ejes coordenados en $(1, 0)$, $(0, 1)$, $(-1, 0)$ y $(0, -1)$.

2. **Para $p = 2$ (El Círculo):** La condición $x_1^2 + x_2^2 \le 1$ describe el círculo unitario estándar centrado en el origen de radio $1$.

3. **Para $p = \infty$ (El Cuadrado):** La condición $\max(\lvert x_1 \rvert, \lvert x_2 \rvert) \le 1$ equivale a exigir simultáneamente $-1 \le x_1 \le 1$ y $-1 \le x_2 \le 1$, formando un cuadrado alineado con los ejes coordenados con vértices en $(1, 1)$, $(-1, 1)$, $(-1, -1)$ y $(1, -1)$.

## 1.3. Equivalencia de Normas en Dimensión Finita y Normas Funcionales en $C[a, b]$

Cuando un algoritmo iterativo produce una sucesión de vectores $x^{(k)} \in \mathbb{F}^n$, surge una pregunta crítica: si el error $\lVert x^{(k)} - x^* \rVert_\infty$ tiende a cero, ¿podemos asegurar que también tiende a cero medido en norma euclídea $\lVert x^{(k)} - x^* \rVert_2$ o en cualquier otra norma? En espacios de dimensión finita, la respuesta es siempre afirmativa gracias al teorema de equivalencia de normas.

> [!QUOTE] **Teorema 1:** Equivalencia de Normas en $\mathbb{F}^n$
> 
> Todas las normas definidas sobre el espacio vectorial de dimensión finita $\mathbb{F}^n$ son **equivalentes**. Es decir, dadas dos normas cualesquiera $\lVert \cdot \rVert$ y $\lVert \cdot \rVert_*$ en $\mathbb{F}^n$, existen constantes reales positivas $c_1, c_2 > 0$ (independientes de $x$, aunque dependientes de la dimensión $n$) tales que:
> 
> $$c_1 \lVert x \rVert \le \lVert x \rVert_* \le c_2 \lVert x \rVert \qquad \forall x \in \mathbb{F}^n$$
> 
> En particular, entre las tres normas principales de $\mathbb{F}^n$ se verifican las desigualdades óptimas:
> 
> $$\lVert x \rVert_2 \le \lVert x \rVert_1 \le \sqrt{n}\lVert x \rVert_2, \qquad \lVert x \rVert_\infty \le \lVert x \rVert_2 \le \sqrt{n}\lVert x \rVert_\infty, \qquad \lVert x \rVert_\infty \le \lVert x \rVert_1 \le n\lVert x \rVert_\infty$$

La equivalencia de normas significa que en $\mathbb{R}^n$ o $\mathbb{C}^n$ ninguna norma puede engañarnos haciéndonos creer que un vector es diminuto cuando en otra norma es gigante: todas las normas están atrapadas unas dentro de otras mediante factores constantes. Sin embargo, debe prestarse mucha atención a la dependencia respecto a la dimensión $n$: si $n = 10^6$, un vector cuyas componentes valen todas $10^{-3}$ tiene norma infinito $\lVert x \rVert_\infty = 10^{-3}$, pero su norma euclídea alcanza $\lVert x \rVert_2 = \sqrt{10^6} \times 10^{-3} = 1$ y su norma uno llega a $\lVert x \rVert_1 = 10^6 \times 10^{-3} = 1000$.

Cuando abandonamos $\mathbb{F}^n$ y pasamos al espacio de funciones continuas $C[a, b]$ (que posee dimensión infinita), las sumatorias discretas se transforman en integrales definidas sobre el intervalo $[a, b]$.

> [!QUOTE] **Definición 4:** Normas en el Espacio de Funciones Continuas $C[a, b]$
> 
> Sea $V = C[a, b]$ el espacio vectorial de las funciones continuas $f : [a, b] \to \mathbb{F}$. Se definen las normas funcionales estándar:
> 
> 1. **Norma funcional uno:** $\lVert f \rVert_1 = \int_a^b \lvert f(x) \rvert \, dx$.
> 2. **Norma funcional dos:** $\lVert f \rVert_2 = \left( \int_a^b \lvert f(x) \rvert^2 \, dx \right)^{1/2}$.
> 3. **Norma funcional infinito (o uniforme):** $\lVert f \rVert_\infty = \max_{x \in [a, b]} \lvert f(x) \rvert$.
> 4. **Norma funcional-$p$ ($p \ge 1$):** $\lVert f \rVert_p = \left( \int_a^b \lvert f(x) \rvert^p \, dx \right)^{1/p}$.

Considere el registro continuo de la temperatura en una sala durante $24\text{ horas}$ representado por $f(t)$. La norma uniforme $\lVert f \rVert_\infty$ detecta el pico máximo de calor registrado en algún instante del día (criterio crítico para evitar que un equipo se funda por sobrecalentamiento), mientras que la norma $\lVert f \rVert_1$ mide el área total bajo la curva (la exposición térmica acumulada a lo largo de toda la jornada).

A diferencia de $\mathbb{F}^n$, en el espacio de dimensión infinita $C[a, b]$ las normas no son equivalentes. Basta imaginar una sucesión de pulsos triangulares estrechos $f_k \in C[0, 1]$ de altura máxima $1$ y base cada vez más angosta de ancho $2/k$: para todo $k \ge 1$ se cumple $\lVert f_k \rVert_\infty = 1$, mientras que su área $\lVert f_k \rVert_1 = \frac{1}{2} \cdot \frac{2}{k} \cdot 1 = \frac{1}{k} \to 0$ cuando $k \to \infty$. Esto demuestra que una sucesión de funciones puede converger a cero en promedio integral ($\lVert f_k \rVert_1 \to 0$) sin acercarse jamás a cero punto a punto ($\lVert f_k \rVert_\infty = 1$).

# 2. Medición de Tamaño en Operadores

Una vez establecidas las herramientas para medir vectores y funciones, surge la necesidad de cuantificar el «tamaño» de una matriz $A \in \mathbb{F}^{m \times n}$. Si miráramos una matriz únicamente como una tabla de $m \times n$ números apilados, podríamos aplicarle cualquier norma vectorial de $\mathbb{F}^{mn}$. Sin embargo, las matrices representan transformaciones lineales que actúan sobre vectores ($y = Ax$) y se componen entre sí mediante multiplicación matricial ($C = AB$). Por ello, una norma matricial útil en análisis numérico debe ser compatible con el producto de matrices.

## 2.1. Axiomas de Norma Matricial y Submultiplicatividad

> [!QUOTE] **Definición 5:** Norma Matricial y Propiedad Submultiplicativa
> 
> Una **norma matricial** es una aplicación $\lVert \cdot \rVert : \mathbb{F}^{m \times n} \to \mathbb{R}$ que satisface los cuatro axiomas de norma vectorial para cualesquiera matrices $A, B \in \mathbb{F}^{m \times n}$ y todo escalar $\alpha \in \mathbb{F}$:
> 
> 1. **No negatividad:** $\lVert A \rVert \ge 0$.
> 2. **Definitividad:** $\lVert A \rVert = 0 \iff A = O$ (matriz nula).
> 3. **Homogeneidad absoluta:** $\lVert \alpha A \rVert = \lvert \alpha \rvert \lVert A \rVert$.
> 4. **Desigualdad triangular:** $\lVert A + B \rVert \le \lVert A \rVert + \lVert B \rVert$.
> 
> Adicionalmente, se exige que la norma sea **submultiplicativa** (consistente con la multiplicación matricial) y **compatible** con una norma vectorial $\lVert \cdot \rVert_v$:
> 
> $$\lVert AB \rVert \le \lVert A \rVert \lVert B \rVert, \qquad \lVert Ax \rVert_v \le \lVert A \rVert \lVert x \rVert_v$$

La submultiplicatividad garantiza que el efecto combinado de aplicar dos transformaciones sucesivas $B$ y luego $A$ nunca puede exceder el producto de sus magnitudes individuales. 

## 2.2. Normas Matriciales Inducidas (Subordinadas)

La manera más natural de construir una norma matricial compatible con una norma vectorial dada $\lVert \cdot \rVert_p$ consiste en medir el mayor factor de estiramiento que la matriz $A$ es capaz de producir al multiplicarse por vectores no nulos.

> [!QUOTE] **Definición 6:** Norma Matricial Inducida (o Subordinada)
> 
> Dada una norma vectorial $\lVert \cdot \rVert_p$, la **norma matricial inducida** por $\lVert \cdot \rVert_p$ para cualquier matriz $A \in \mathbb{F}^{m \times n}$ se define como:
> 
> $$\lVert A \rVert_p = \sup_{x \neq \mathbf{0}} \frac{\lVert Ax \rVert_p}{\lVert x \rVert_p} = \max_{\lVert x \rVert_p = 1} \lVert Ax \rVert_p$$

La segunda expresión sustituye el supremo por el máximo porque toda norma es una función continua y la esfera unitaria $\{x \in \mathbb{F}^n : \lVert x \rVert_p = 1\}$ es un conjunto cerrado y acotado (compacto) en dimensión finita, por lo que el máximo siempre se alcanza en al menos un vector unitario. Geométricamente, $\lVert A \rVert_p$ mide el radio máximo de la figura resultante al deformar la bola unitaria bajo la acción de $A$.

De esta definición se desprenden de inmediato dos propiedades universales para toda norma inducida:

- **Compatibilidad automática:** Para todo $x \neq \mathbf{0}$, $\frac{\lVert Ax \rVert_p}{\lVert x \rVert_p} \le \lVert A \rVert_p \implies \lVert Ax \rVert_p \le \lVert A \rVert_p \lVert x \rVert_p$ (y si $x = \mathbf{0}$, ambos lados valen $0$).

- **Norma de la matriz identidad:** $\lVert I_n \rVert_p = \max_{\lVert x \rVert_p = 1} \lVert I_n x \rVert_p = \max_{\lVert x \rVert_p = 1} \lVert x \rVert_p = 1$.

Dado que evaluar todos los infinitos vectores de la esfera unitaria resulta imposible en la práctica, se demuestran fórmulas cerradas para calcular las normas inducidas más importantes directamente a partir de las entradas $a_{ij}$ de la matriz.

> [!QUOTE] **Teorema 2:** Fórmulas de Cálculo para Normas Inducidas $\lVert A \rVert_1$, $\lVert A \rVert_\infty$ y $\lVert A \rVert_2$
> 
> Sea $A = (a_{ij}) \in \mathbb{F}^{m \times n}$ una matriz cualquiera:
> 
> 1. **Norma matricial uno (máxima suma por columna):**
> 
> $$\lVert A \rVert_1 = \max_{1 \le j \le n} \sum_{i=1}^m \lvert a_{ij} \rvert$$
> 
> 1. **Norma matricial infinito (máxima suma por fila):**
> 
> $$\lVert A \rVert_\infty = \max_{1 \le i \le m} \sum_{j=1}^n \lvert a_{ij} \rvert$$
> 
> 1. **Norma matricial dos o espectral:**
> 
> $$\lVert A \rVert_2 = \sqrt{\rho(A^* A)} = \sigma_{\max}(A)$$
> 
> donde $\rho(A^* A) = \max \{ \lvert \lambda \rvert : \lambda \text{ es autovalor de } A^* A \}$ es el **radio espectral** de $A^* A$ (en matrices reales, $A^T A$) y $\sigma_{\max}(A)$ denota el mayor valor singular de $A$ (el mayor factor de estiramiento intrínseco de la matriz).

Existe un contraste drástico entre estas tres normas inducidas. Calcular $\lVert A \rVert_1$ (sumar los valores absolutos de cada columna y quedarse con la columna de mayor suma) y $\lVert A \rVert_\infty$ (sumar los valores absolutos de cada fila y quedarse con la fila de mayor suma) requiere únicamente recorrer las $mn$ entradas de la matriz mediante sumas y comparaciones elementales ($O(mn)$ operaciones).

Por el contrario, calcular $\lVert A \rVert_2$ (la norma espectral) no admite ninguna fórmula cerrada algebraica en función de sumas directas de las entradas $a_{ij}$: exige construir o descomponer $A^* A$ para encontrar su mayor autovalor (es decir, el mayor factor escalar $\lambda$ tal que $(A^*A)v = \lambda v$ para algún vector no nulo $v$), lo cual conlleva un costo computacional de orden $O(n^3)$ y el uso de algoritmos iterativos especializados.

## 2.3. Norma de Frobenius y Comparación Global de Normas

Para evitar el elevado costo computacional de la norma espectral $\lVert A \rVert_2$ sin renunciar a la suavidad cuadrática ni a la propiedad submultiplicativa, se utiliza la norma de Frobenius, que generaliza la norma euclídea directamente sobre todas las entradas de la matriz.

> [!QUOTE] **Definición 7:** Norma de Frobenius y Caracterización mediante Traza
> 
> Sea $A = (a_{ij}) \in \mathbb{F}^{m \times n}$. La **norma de Frobenius** de $A$ se define como la raíz cuadrada de la suma de los cuadrados de los módulos de todas sus entradas:
> 
> $$\lVert A \rVert_F = \left( \sum_{i=1}^m \sum_{j=1}^n \lvert a_{ij} \rvert^2 \right)^{1/2} = \sqrt{\operatorname{tr}(A^* A)}$$
> 
> donde $\operatorname{tr}(M) = \sum_{k=1}^n m_{kk}$ denota la **traza** de una matriz cuadrada $M$ (la suma de los elementos de su diagonal principal). Esta norma satisface las propiedades de submultiplicatividad y compatibilidad euclídea:
> 
> $$\lVert AB \rVert_F \le \lVert A \rVert_F \lVert B \rVert_F, \qquad \lVert Ax \rVert_2 \le \lVert A \rVert_F \lVert x \rVert_2$$

La norma de Frobenius trata a la matriz $A \in \mathbb{F}^{m \times n}$ exactamente como si fuera un vector largo de $mn$ componentes bajo la norma euclídea ordinaria, permitiendo calcularla en apenas $O(mn)$ operaciones sin necesidad de calcular autovalores. Un detalle teórico fundamental es que la norma de Frobenius no es una norma inducida por ninguna norma vectorial: toda norma inducida cumple $\lVert I_n \rVert = 1$, mientras que $\lVert I_n \rVert_F = \sqrt{n} > 1$ para todo $n \ge 2$. Además, la norma espectral y la de Frobenius se acotan mutuamente mediante $\lVert A \rVert_2 \le \lVert A \rVert_F \le \sqrt{\operatorname{rango}(A)}\,\lVert A \rVert_2$.

| Tipo de Norma | Expresión Vectorial ($x \in \mathbb{R}^n$) | Expresión Funcional ($f \in C[a,b]$) | Norma Matricial Asociada ($A \in \mathbb{R}^{m\times n}$) | Propiedad Computacional Clave |
| --- | --- | --- | --- | --- |
| **Norma $1$** | $\sum_{i=1}^n \lvert x_i \rvert$ | $\int_a^b \lvert f(x) \rvert \, dx$ | $\max_{1 \le j \le n} \sum_{i=1}^m \lvert a_{ij} \rvert$ (máx. suma por columna) | Cálculo lineal rápido en $O(mn)$; promueve dispersión (*sparsity*). |
| **Norma $2$ (Euclídea)** | $\left(\sum_{i=1}^n x_i^2\right)^{1/2}$ | $\left(\int_a^b \lvert f(x) \rvert^2 \, dx\right)^{1/2}$ | $\sqrt{\rho(A^T A)} = \sigma_{\max}(A)$ (norma espectral) | Inducida por producto interno; invariante ortogonal; costo $O(n^3)$. |
| **Norma Infinito ($\infty$)** | $\max_{1 \le i \le n} \lvert x_i \rvert$ | $\max_{x \in [a,b]} \lvert f(x) \rvert$ | $\max_{1 \le i \le m} \sum_{j=1}^n \lvert a_{ij} \rvert$ (máx. suma por fila) | Cálculo lineal rápido en $O(mn)$; controla el error pico máximo. |
| **Norma de Frobenius** | No aplica (es matricial) | No aplica | $\sqrt{\sum_{i=1}^m \sum_{j=1}^n \lvert a_{ij} \rvert^2} = \sqrt{\operatorname{tr}(A^T A)}$ | Submultiplicativa en $O(mn)$; **no** es inducida ($\lVert I_n \rVert_F = \sqrt{n}$). |

# 3. Medición de Ángulos y Orientación

Las normas permiten cuantificar longitudes y distancias, pero permanecen ciegas ante la orientación relativa entre dos vectores: dos vectores de longitud $1$ pueden apuntar exactamente en la misma dirección, en sentidos opuestos o formar un ángulo recto sin que sus normas individuales lo revelen. Para incorporar un «transportador de ángulos» en espacios vectoriales generales, introducimos el producto interno.

## 3.1. Axiomas de Producto Interno

> [!QUOTE] **Definición 8:** Producto Interno
> 
> Sea $V$ un espacio vectorial sobre $\mathbb{F}$ ($\mathbb{R}$ o $\mathbb{C}$). Un **producto interno** es una aplicación $\langle \cdot, \cdot \rangle : V \times V \to \mathbb{F}$ que asigna a cada par ordenado $x, y \in V$ un escalar $\langle x, y \rangle \in \mathbb{F}$ verificando los tres axiomas siguientes:
> 
> 1. **Positividad y definitividad:** $\langle x, x \rangle \ge 0$ para todo $x \in V$, y $\langle x, x \rangle = 0 \iff x = \mathbf{0}$.
>    
> 2. **Linealidad en la primera componente:** $\langle \alpha x + \beta y, z \rangle = \alpha \langle x, z \rangle + \beta \langle y, z \rangle$ para todo $x, y, z \in V$ y todo $\alpha, \beta \in \mathbb{F}$.
>    
> 3. **Simetría (en $\mathbb{R}$) o Simetría Hermitiana (en $\mathbb{C}$):**
> 
> $$\langle x, y \rangle = \overline{\langle y, x \rangle} \qquad \forall x, y \in V$$
> 
> El par $(V, \langle \cdot, \cdot \rangle)$ se denomina **espacio con producto interno**. En particular, cuando $\mathbb{F} = \mathbb{R}$, el conjugado no altera los escalares reales y la condición se reduce a la simetría bilineal $\langle x, y \rangle = \langle y, x \rangle$.

Un producto interno es una operación que toma dos vectores y devuelve un número escalar que mide qué tanto «coinciden» o se alinean entre sí. La presencia de la conjugación compleja en el tercer axioma responde a una necesidad matemática ineludible: para que $\langle x, x \rangle$ pueda definir la longitud al cuadrado de un vector, debe ser siempre un número real no negativo. Si en $\mathbb{C}$ exigiéramos simetría sin conjugar, un vector con componente imaginaria $i$ produciría $i \cdot i = -1 < 0$, destruyendo el primer axioma. Al imponer $\langle x, y \rangle = \overline{\langle y, x \rangle}$, el producto de un número complejo por su propio conjugado resulta $z \bar{z} = \lvert z \rvert^2 \ge 0$; como consecuencia directa, el producto interno complejo es sesquilineal (lineal en la primera entrada y antilineal en la segunda: $\langle x, \alpha y \rangle = \overline{\langle \alpha y, x \rangle} = \bar{\alpha}\overline{\langle y, x \rangle} = \bar{\alpha}\langle x, y \rangle$).

A continuación recopilamos los productos internos estándar sobre los espacios fundamentales del cálculo científico:

> [!QUOTE] **Definición 9:** Productos Internos Canónicos y Ponderados
> 
> 1. **Producto punto estándar en $\mathbb{R}^n$ y $\mathbb{C}^n$:** Para $x, y \in \mathbb{R}^n$, $\langle x, y \rangle = x^T y = \sum_{i=1}^n x_i y_i$. Para $x, y \in \mathbb{C}^n$, $\langle x, y \rangle = y^* x = \sum_{i=1}^n x_i \overline{y_i}$ (nota: si la convención fija linealidad en el segundo argumento, se escribe $x^* y = \sum_{i=1}^n \overline{x_i} y_i$).
>    
> 2. **Producto interno integral en $C[a, b]$:** Para $f, g \in C[a, b]$ (en $\mathbb{R}$) y una función peso continua $w(x) > 0$:
> 
> $$\langle f, g \rangle = \int_a^b f(x)g(x) \, dx, \qquad \langle f, g \rangle_w = \int_a^b w(x)f(x)g(x) \, dx$$
> 
> 1. **Producto interno de Frobenius en $\mathbb{R}^{m \times n}$:** Para dos matrices $A, B \in \mathbb{R}^{m \times n}$:
> 
> $$\langle A, B \rangle_F = \operatorname{tr}(A^T B) = \sum_{i=1}^m \sum_{j=1}^n a_{ij} b_{ij}$$
> 
> 1. **Producto interno ponderado por matriz Simétrica Definida Positiva (SPD):** Sea $A \in \mathbb{R}^{n \times n}$ una matriz cuadrada **simétrica** ($A = A^T$) y **definida positiva** ($x^T A x > 0$ para todo vector no nulo $x \neq \mathbf{0}$). La forma bilineal:
> 
> $$\langle x, y \rangle_A = x^T A y$$
> 
> define un producto interno en $\mathbb{R}^n$.

## 3.2. Norma Inducida por Producto Interno y Desigualdad de Cauchy-Schwarz

Así como toda norma fabrica una métrica ($d(x, y) = \lVert x - y \rVert$), todo producto interno fabrica automáticamente una norma (induce una norma natural) midiendo el producto de un vector consigo mismo:

$$\lVert x \rVert = \sqrt{\langle x, x \rangle}$$

Por ejemplo, el producto punto estándar en $\mathbb{R}^n$ induce la norma euclídea $\lVert x \rVert_2 = \sqrt{x^T x}$, el producto interno de Frobenius induce la norma de Frobenius $\lVert A \rVert_F = \sqrt{\langle A, A \rangle_F}$, y el producto interno ponderado por una matriz SPD induce la norma elíptica $\lVert x \rVert_A = \sqrt{x^T A x}$.

Para comprobar que la expresión $\lVert x \rVert = \sqrt{\langle x, x \rangle}$ cumple efectivamente la desigualdad triangular de toda norma ($\lVert x + y \rVert \le \lVert x \rVert + \lVert y \rVert$) y para poder definir ángulos sin salirnos del rango $[-1, 1]$, se requiere una de las desigualdades más importantes de toda la matemática aplicada: la Desigualdad de Cauchy-Schwarz.

> [!QUOTE] **Teorema 3:** Norma Inducida y Desigualdad de Cauchy-Schwarz
> 
> Sea $V$ un espacio vectorial con producto interno $\langle \cdot, \cdot \rangle$ sobre $\mathbb{F}$, y sea $\lVert x \rVert = \sqrt{\langle x, x \rangle}$ su norma inducida. Para cualesquiera dos vectores $x, y \in V$ se cumple:
> 
> $$\lvert \langle x, y \rangle \rvert \le \lVert x \rVert \cdot \lVert y \rVert$$
> 
> Además, la igualdad $\lvert \langle x, y \rangle \rvert = \lVert x \rVert \cdot \lVert y \rVert$ se verifica si y solo si los vectores $x$ e $y$ son **linealmente dependientes** (uno es múltiplo escalar del otro).

La desigualdad de Cauchy-Schwarz afirma que el valor absoluto del producto interno entre dos vectores jamás puede superar el producto de sus longitudes individuales; ese techo máximo únicamente se alcanza cuando ambos vectores están completamente alineados sobre la misma recta (son múltiplos escalares entre sí).

Desarrollamos la demostración en un espacio vectorial real $V$ (el caso complejo es análogo ajustando fases conjugadas), distinguiendo dos casos:

1. **Caso degenerado ($y = \mathbf{0}$):** Si $y = \mathbf{0}$, entonces $\langle x, \mathbf{0} \rangle = 0$ y $\lVert \mathbf{0} \rVert = 0$, por lo que ambos lados de la desigualdad valen $0$ y se cumple la igualdad trivialmente.

2. **Caso general ($y \neq \mathbf{0}$):** Consideremos el vector auxiliar $z = x - \lambda y$ para un escalar real arbitrario $\lambda \in \mathbb{R}$. Por el axioma de no negatividad del producto interno, sabemos que $\langle x - \lambda y, x - \lambda y \rangle \ge 0$ para todo $\lambda \in \mathbb{R}$. Desarrollando esta expresión mediante la linealidad y simetría del producto interno:

$$0 \le \langle x - \lambda y, x - \lambda y \rangle = \langle x, x \rangle - 2\lambda \langle x, y \rangle + \lambda^2 \langle y, y \rangle = \lVert x \rVert^2 - 2\lambda \langle x, y \rangle + \lambda^2 \lVert y \rVert^2$$

Dado que $y \neq \mathbf{0}$, se cumple $\lVert y \rVert^2 > 0$. Elegimos el valor particular $\lambda = \frac{\langle x, y \rangle}{\lVert y \rVert^2}$ (que geométricamente corresponde a la proyección ortogonal de $x$ sobre $y$) y lo sustituimos en la desigualdad anterior:

$$0 \le \lVert x \rVert^2 - 2\left(\frac{\langle x, y \rangle}{\lVert y \rVert^2}\right)\langle x, y \rangle + \left(\frac{\langle x, y \rangle}{\lVert y \rVert^2}\right)^2 \lVert y \rVert^2 = \lVert x \rVert^2 - \frac{\langle x, y \rangle^2}{\lVert y \rVert^2}$$

Multiplicando ambos miembros por $\lVert y \rVert^2 > 0$ y reordenando:

$$\langle x, y \rangle^2 \le \lVert x \rVert^2 \lVert y \rVert^2$$

Extrayendo la raíz cuadrada no negativa en ambos lados concluimos que $\lvert \langle x, y \rangle \rvert \le \lVert x \rVert \cdot \lVert y \rVert$. Además, la igualdad ocurre únicamente cuando $\langle x - \lambda y, x - \lambda y \rangle = 0$, es decir, cuando $x - \lambda y = \mathbf{0} \iff x = \lambda y$ (dependencia lineal).

## 3.3. Ángulo Generalizado y Aplicaciones a Similitud de Datos

Gracias a que la desigualdad de Cauchy-Schwarz garantiza que $\frac{\lvert \langle x, y \rangle \rvert}{\lVert x \rVert \cdot \lVert y \rVert} \le 1$ para cualesquiera vectores no nulos, es posible extender de forma rigurosa el concepto geométrico de ángulo entre dos vectores en cualquier espacio abstracto (como polinomios, funciones continuas o imágenes digitales).

> [!QUOTE] **Definición 10:** Coseno del Ángulo Generalizado
> 
> Sea $V$ un espacio vectorial real con producto interno y sean $x, y \in V$ dos vectores no nulos. Se define el **coseno del ángulo** $\theta \in [0, \pi]$ entre $x$ e $y$ como el escalar:
> 
> $$\cos(\theta) = \frac{\langle x, y \rangle}{\lVert x \rVert \cdot \lVert y \rVert} \in [-1, 1]$$

Esta fórmula nos permite calcular el ángulo entre dos objetos sin importar su naturaleza física ni su dimensión: si $\cos(\theta) = 1$ ($\theta = 0$), ambos vectores apuntan exactamente en la misma dirección; si $\cos(\theta) = -1$ ($\theta = \pi$), apuntan en sentidos exactamente opuestos; y si $\cos(\theta) = 0$ ($\theta = \pi/2$), son completamente perpendiculares entre sí.

> [!QUESTION]  ¿Qué aplicaciones reales podría tener la Similitud Coseno?
> 
> Puesto que permite comparar la similitud de vectores mediante el ángulo entre ellos y una imagen digital se puede representar como un vector de intensidades de píxeles (o una matriz tratada como tal), entonces se puede aplicar la Similitud Coseno para evaluar si dos fotos comparten la misma estructura visual ignorando diferencias globales de brillo ($B = cA$) que arruinarían la distancia euclídea tradicional. De igual forma permite comparar los perfiles de usuarios en sistemas de recomendación basándose en gustos proporcionales a pesar de que uno califique sistemáticamente más alto que otro.

# 4. Ortogonalidad, Jerarquía de Espacios y Matrices Ortogonales

Dentro del espectro continuo de ángulos $\theta \in [0, \pi]$ que mide un producto interno, el caso $\theta = \pi/2$ ($\cos(\theta) = 0$) desempeña un papel estructural único. Cuando los vectores de referencia de un espacio son mutuamente perpendiculares, las coordenadas se desacoplan por completo, eliminando dependencias ocultas y evitando la inestabilidad numérica asociada a sistemas con ejes casi paralelos.

## 4.1. Ortogonalidad, Ortonormalidad e Identidades Geométricas

> [!QUOTE] **Definición 11:** Ortogonalidad, Ortonormalidad y Complemento Ortogonal
> 
> Sea $V$ un espacio vectorial con producto interno $\langle \cdot, \cdot \rangle$:
> 
> 1. **Vectores ortogonales:** Dos vectores $x, y \in V$ son **ortogonales** (denotado $x \perp y$) si su producto interno es nulo: $\langle x, y \rangle = 0$.
>    
> 2. **Conjunto ortogonal y conjunto ortonormal:** Un conjunto de vectores $\{v_1, v_2, \dots, v_n\} \subseteq V$ es **ortogonal** si $v_i \perp v_j$ para todo $i \neq j$. Si además cada vector posee norma unitaria ($\lVert v_i \rVert = 1$ para todo $i = 1, \dots, n$), el conjunto se denomina **ortonormal**, lo cual se resume mediante la **delta de Kronecker** $\delta_{ij}$:
> 
> $$\langle v_i, v_j \rangle = \delta_{ij} = \begin{cases} 1 & \text{si } i = j \\ 0 & \text{si } i \neq j \end{cases}$$
> 
> 3. **Complemento ortogonal:** Dado un subconjunto cualquiera $S \subseteq V$, su **complemento ortogonal** es el subespacio vectorial $S^\perp = \{ x \in V : \langle x, y \rangle = 0 \;\forall y \in S \}$.

En espacios con producto interno, la norma inducida $\lVert x \rVert = \sqrt{\langle x, x \rangle}$ obedece dos identidades métricas fundamentales que conectan la longitud de sumas y diferencias de vectores con la perpendicularidad.

> [!QUOTE] **Teorema 4:** Identidad del Paralelogramo y Teorema de Pitágoras Generalizado
> Sea $V$ un espacio vectorial con producto interno y norma inducida $\lVert x \rVert = \sqrt{\langle x, x \rangle}$:
> 1. **Identidad del Paralelogramo:** Para cualesquiera dos vectores $u, v \in V$:
> 
> 
> $$\lVert u + v \rVert^2 + \lVert u - v \rVert^2 = 2\lVert u \rVert^2 + 2\lVert v \rVert^2$$
> 
> 
> 2. **Teorema de Pitágoras Generalizado:** Si $u$ y $v$ son ortogonales ($\langle u, v \rangle = 0$), entonces:
> 
> 
> $$\lVert u + v \rVert^2 = \lVert u \rVert^2 + \lVert v \rVert^2$$
> 
> 

La Identidad del Paralelogramo establece que si dibujamos un paralelogramo cuyos lados son los vectores $u$ y $v$, la suma de los cuadrados de sus dos diagonales ($u + v$ y $u - v$) siempre equivale a la suma de los cuadrados de sus cuatro lados. En el caso particular en que ambas diagonales midan exactamente lo mismo ($\lVert u + v \rVert = \lVert u - v \rVert$), la figura deja de estar inclinada para convertirse en un rectángulo, obligando a que sus lados sean perpendiculares ($u \perp v$) y recuperando el Teorema de Pitágoras clásico.

## 4.2.  Métricos, Normados y con Producto Interno

Una vez construidas por separado las tres herramientas geométricas (la distancia $d$, la norma $\lVert \cdot \rVert$ y el producto interno $\langle \cdot, \cdot \rangle$), podemos integrarlas en una jerarquía estricta de inclusión que gobierna todo el análisis numérico.

> [!QUOTE] **Teorema 5:** Jerarquía de Inclusión entre Espacios Geométricos
> 
> Todo espacio con producto interno $(V, \langle \cdot, \cdot \rangle)$ es un espacio normado bajo la norma inducida $\lVert x \rVert = \sqrt{\langle x, x \rangle}$, y todo espacio normado $(V, \lVert \cdot \rVert)$ es un espacio métrico bajo la métrica inducida $d(x, y) = \lVert x - y \rVert$. Las inclusiones recíprocas son falsas en general, cumpliéndose la cadena estricta:
> 
> $$\text{Espacios con Producto Interno} \subset \text{Espacios Normados} \subset \text{Espacios Métricos}$$

En palabras sencillas, estas tres familias funcionan como círculos concéntricos donde cada nivel añade una capacidad geométrica más fina que la anterior:

- **Espacio Métrico $(V, d)$:** Es el nivel más básico. Solo sabes medir separaciones $d(x, y)$ entre pares de elementos, pero no existen garantías de que la distancia respete proporciones lineales. Por ejemplo, la métrica discreta que asigna $d(x, y) = 1$ si $x \neq y$ y $d(x, x) = 0$ cumple todos los axiomas de distancia, pero al multiplicar un vector no nulo por $\alpha = 5$ su distancia al origen sigue siendo $1$ en lugar de $5$, violando la homogeneidad de toda norma.
  
- **Espacio Normado $(V, \lVert \cdot \rVert)$:** Subimos de nivel. Ahora mides el tamaño $\lVert x \rVert$ respetando escalas y obtienes gratis una distancia ($d(x, y) = \lVert x - y \rVert$). Sin embargo, tener una regla no garantiza que exista un transportador de ángulos consistente: únicamente aquellas normas que satisfacen la Identidad del Paralelogramo provienen de un producto interno. Normas fundamentales como $\lVert \cdot \rVert_1$ y $\lVert \cdot \rVert_\infty$ violan dicha identidad (por ejemplo, en $\mathbb{R}^2$ con $u = (1, 0)^T$ y $v = (0, 1)^T$, bajo la norma $L_1$ se tiene $\lVert u + v \rVert_1^2 + \lVert u - v \rVert_1^2 = 2^2 + 2^2 = 8 \neq 2(1^2) + 2(1^2) = 4$), por lo que definen espacios normados donde no existe una noción geométrica consistente de perpendicularidad.
  
- **Espacio con Producto Interno $(V, \langle \cdot, \cdot \rangle)$:** Es el entorno más rico. Conocer el producto interno te otorga ángulos ($\cos(\theta)$), ortogonalidad ($x \perp y$), longitud ($\lVert x \rVert = \sqrt{\langle x, x \rangle}$) y distancia ($d(x, y) = \sqrt{\langle x - y, x - y \rangle}$). En el cálculo científico, trabajar en un espacio con producto interno (como $\mathbb{R}^n$ con el producto punto o $C[a, b]$ con la integral) permite resolver problemas de aproximación mediante proyecciones ortogonales con solución única y lineal, mientras que en un espacio meramente normado (como $C[a, b]$ con $\lVert \cdot \rVert_\infty$) la mejor aproximación puede no ser única y exigir sistemas no lineales complejos.

## 4.3. Matrices Ortogonales y Unitarias

Cuando apilamos $n$ vectores columna que forman una base ortonormal de $\mathbb{R}^n$ o $\mathbb{C}^n$ dentro de una matriz cuadrada, obtenemos una de las clases de matrices más valiosas de todo el cálculo científico: las matrices ortogonales y unitarias.

> [!QUOTE] **Definición 12:** Matriz Ortogonal y Matriz Unitaria
> 
> 1. **Matriz ortogonal:** Una matriz cuadrada real $Q \in \mathbb{R}^{n \times n}$ es **ortogonal** si sus columnas forman un conjunto ortonormal en $\mathbb{R}^n$, lo que equivale matricialmente a:
> 
> $$Q^T Q = Q Q^T = I_n \iff Q^{-1} = Q^T$$
> 
> 1. **Matriz unitaria:** Una matriz cuadrada compleja $U \in \mathbb{C}^{n \times n}$ es **unitaria** si sus columnas forman un conjunto ortonormal en $\mathbb{C}^n$, lo que equivale matricialmente a:
> 
> $$U^* U = U U^* = I_n \iff U^{-1} = U^*$$

La propiedad $Q^{-1} = Q^T$ transforma la resolución de un sistema lineal ortogonal $Qx = b$ en una operación trivial y exacta: en lugar de ejecutar eliminación gaussiana ($O(n^3)$ operaciones), basta multiplicar por la traspuesta ($x = Q^T b$) en apenas $O(n^2)$ operaciones sin divisiones por pivotes pequeños.

Más importante aún, para medir cuánto puede amplificar una matriz invertible $A$ los errores relativos al resolver un sistema lineal $Ax = b$, se define su número de condición espectral como $\kappa_2(A) = \lVert A \rVert_2 \lVert A^{-1} \rVert_2 \ge 1$ (donde el valor ideal más pequeño posible es $1$). Desde el punto de vista geométrico y numérico, las matrices ortogonales actúan como isometrías rígidas (rotaciones y reflexiones) que jamás distorsionan el espacio ni amplifican perturbaciones.

> [!QUOTE] **Teorema 6:** Invariancia Geométrica y Condicionamiento Óptimo de Matrices Ortogonales
> 
> Sea $Q \in \mathbb{R}^{n \times n}$ una matriz ortogonal ($Q^T Q = I_n$). Entonces se cumplen las cuatro propiedades siguientes (con sus análogas inmediatas para matrices unitarias $U \in \mathbb{C}^{n \times n}$ reemplazando $Q^T$ por $U^*$):
> 
> 1. **Preservación del producto interno:** $\langle Qx, Qy \rangle_2 = \langle x, y \rangle_2$ para todo $x, y \in \mathbb{R}^n$.
>    
> 2. **Preservación de la norma euclídea:** $\lVert Qx \rVert_2 = \lVert x \rVert_2$ para todo $x \in \mathbb{R}^n$.
>    
> 3. **Preservación de ángulos:** Para todo $x, y \neq \mathbf{0}$, $\cos(\theta_{Qx, Qy}) = \cos(\theta_{x, y})$.
>    
> 4. **Norma espectral unitaria y número de condición óptimo:** $\lVert Q \rVert_2 = 1$, $\lVert Q^{-1} \rVert_2 = 1$, y por tanto su número de condición espectral alcanza el mínimo teórico posible:
> 
> $$\kappa_2(Q) = \lVert Q \rVert_2 \lVert Q^{-1} \rVert_2 = 1$$

Desarrollamos paso a paso las cuatro propiedades del Teorema 6 a partir de la identidad definitoria $Q^T Q = I_n$:

1. **Preservación del producto interno:** Sean $x, y \in \mathbb{R}^n$ dos vectores arbitrarios. Evaluamos el producto interno estándar $\langle Qx, Qy \rangle_2$ aplicando la propiedad de traspuesta de un producto $(AB)^T = B^T A^T$ y la asociatividad matricial:

$$\langle Qx, Qy \rangle_2 = (Qx)^T (Qy) = x^T Q^T Q y = x^T (Q^T Q) y = x^T I_n y = x^T y = \langle x, y \rangle_2$$

2. **Preservación de la norma euclídea:** Tomando $y = x$ en la identidad recién demostrada y extrayendo la raíz cuadrada no negativa:

$$\lVert Qx \rVert_2^2 = \langle Qx, Qx \rangle_2 = \langle x, x \rangle_2 = \lVert x \rVert_2^2 \implies \lVert Qx \rVert_2 = \lVert x \rVert_2 \qquad \forall x \in \mathbb{R}^n$$

3. **Preservación de ángulos:** Para cualesquiera $x, y \neq \mathbf{0}$, como $Q$ es invertible ($Q^{-1} = Q^T$), también $Qx \neq \mathbf{0}$ y $Qy \neq \mathbf{0}$. Sustituyendo las dos invariancias anteriores en la fórmula del coseno del ángulo:

$$\cos(\theta_{Qx, Qy}) = \frac{\langle Qx, Qy \rangle_2}{\lVert Qx \rVert_2 \lVert Qy \rVert_2} = \frac{\langle x, y \rangle_2}{\lVert x \rVert_2 \lVert y \rVert_2} = \cos(\theta_{x, y})$$

4. **Norma espectral unitaria y condicionamiento $\kappa_2(Q) = 1$:** Aplicamos la definición de norma matricial inducida por la norma euclídea junto con la preservación $\lVert Qx \rVert_2 = \lVert x \rVert_2$:

$$\lVert Q \rVert_2 = \max_{\lVert x \rVert_2 = 1} \lVert Qx \rVert_2 = \max_{\lVert x \rVert_2 = 1} \lVert x \rVert_2 = 1$$

Además, como $Q^{-1} = Q^T$ y $(Q^T)^T Q^T = Q Q^T = I_n$, la matriz inversa $Q^{-1}$ también es ortogonal, de modo que $\lVert Q^{-1} \rVert_2 = 1$. Multiplicando ambas normas obtenemos el número de condición espectral:

$$\kappa_2(Q) = \lVert Q \rVert_2 \cdot \lVert Q^{-1} \rVert_2 = 1 \times 1 = 1$$

# 5. Ejercicios Prácticos Resueltos

## 5.1. Tríada de Demostraciones Fundamentales de Evaluación

> [!EXAMPLE] **Ejemplo 1:** Tríada de Demostraciones Geométrico-Algebraicas
> 
> Desarrolle formalmente las tres demostraciones fundamentales siguientes:
> 
> - **(a)** Sea $V$ un espacio vectorial con producto interno y sea $\{v_1, v_2, \dots, v_n\} \subseteq V$ un conjunto ortogonal de vectores no nulos ($v_i \neq \mathbf{0}$ para todo $i$, y $\langle v_i, v_j \rangle = 0$ para todo $i \neq j$). Demuestre que $\{v_1, v_2, \dots, v_n\}$ es linealmente independiente.
>   
> - **(b)** Sea $A \in \mathbb{R}^{n \times n}$ una matriz simétrica definida positiva ($A \in \text{SPD}$, es decir, $A = A^T$ y $x^T A x > 0$ para todo $x \neq \mathbf{0}$). Demuestre que la aplicación $\langle x, y \rangle_A = x^T A y$ define un producto interno en $\mathbb{R}^n$, probando previamente la identidad de simetría $x^T A y = y^T A x$.
>   
> - **(c)** En un espacio vectorial real con producto interno $V$ y norma inducida $\lVert x \rVert = \sqrt{\langle x, x \rangle}$, demuestre la **Identidad del Paralelogramo** $\lVert u + v \rVert^2 + \lVert u - v \rVert^2 = 2\lVert u \rVert^2 + 2\lVert v \rVert^2$ y deduzca a partir de ella que $\lVert u + v \rVert = \lVert u - v \rVert \implies u \perp v$.

El propósito de este caso de estudio es dominar las tres demostraciones geométrico-algebraicas recurrentes en las evaluaciones de la cátedra. En el apartado **(a)** explotamos el producto interno como «filtro aislador» de coordenadas para anular todos los sumandos de una combinación lineal excepto uno; en el apartado **(b)** verificamos cómo una matriz simétrica definida positiva distorsiona la métrica euclídea sin violar ninguno de los axiomas de producto interno; y en el apartado **(c)** vinculamos la igualdad de diagonales de un paralelogramo con la ortogonalidad de sus lados.

1. **Demostración de (a): Ortogonalidad de vectores no nulos $\implies$ Independencia lineal:**

Planteamos una combinación lineal arbitraria de los vectores $\{v_1, v_2, \dots, v_n\}$ igualada al vector nulo $\mathbf{0} \in V$:

$$\sum_{i=1}^n \alpha_i v_i = \alpha_1 v_1 + \alpha_2 v_2 + \dots + \alpha_n v_n = \mathbf{0}$$

Fijemos un índice arbitrario $k \in \{1, 2, \dots, n\}$ y tomemos el producto interno de ambos lados de la ecuación contra el vector $v_k$:

$$\left\langle \sum_{i=1}^n \alpha_i v_i,\; v_k \right\rangle = \langle \mathbf{0}, v_k \rangle = 0$$

Aplicando la linealidad del producto interno en su primera componente, extraemos la sumatoria y los escalares $\alpha_i$:

$$\sum_{i=1}^n \alpha_i \langle v_i, v_k \rangle = 0$$

Por la hipótesis de ortogonalidad, $\langle v_i, v_k \rangle = 0$ para todo índice $i \neq k$, de modo que todos los términos de la suma desaparecen excepto el término correspondiente a $i = k$:

$$\alpha_k \langle v_k, v_k \rangle = 0$$

Finalmente, dado que por hipótesis $v_k \neq \mathbf{0}$, el axioma de definitividad del producto interno garantiza que $\langle v_k, v_k \rangle = \lVert v_k \rVert^2 > 0$. Dividiendo por este número estrictamente positivo, concluimos que $\alpha_k = 0$. Como la elección de $k \in \{1, \dots, n\}$ fue arbitraria, resulta $\alpha_1 = \alpha_2 = \dots = \alpha_n = 0$, lo que demuestra que $\{v_1, \dots, v_n\}$ es linealmente independiente.

2. **Demostración de (b): Producto interno ponderado $\langle x, y \rangle_A = x^T A y$ con $A \in \text{SPD}$:**

En primer lugar, probamos la simetría $x^T A y = y^T A x$ para cualesquiera $x, y \in \mathbb{R}^n$. Observamos que el producto $x^T A y$ tiene dimensiones $(1 \times n)(n \times n)(n \times 1) = 1 \times 1$, es decir, es un escalar real, y todo escalar coincide con su propia matriz traspuesta ($c = c^T$). Aplicando la regla de transposición de productos matriciales $(XYZ)^T = Z^T Y^T X^T$ y la simetría de $A$ ($A^T = A$):

$$\langle x, y \rangle_A = x^T A y = (x^T A y)^T = y^T A^T (x^T)^T = y^T A x = \langle y, x \rangle_A$$

A continuación verificamos los tres axiomas de producto interno real:

* **Positividad y definitividad:** Por hipótesis $A \in \text{SPD}$, de modo que $\langle x, x \rangle_A = x^T A x > 0$ para todo $x \neq \mathbf{0}$. Además, si $x = \mathbf{0}$, entonces $\langle \mathbf{0}, \mathbf{0} \rangle_A = \mathbf{0}^T A \mathbf{0} = 0$; recíprocamente, si $x^T A x = 0$, necesariamente $x = \mathbf{0}$ (pues todo $x \neq \mathbf{0}$ cumple $x^T A x > 0$).

* **Linealidad en la primera componente:** Para cualesquiera $x, y, z \in \mathbb{R}^n$ y escalares $\alpha, \beta \in \mathbb{R}$, utilizando la distributividad del producto matricial y la transposición:

$$\langle \alpha x + \beta y, z \rangle_A = (\alpha x + \beta y)^T A z = (\alpha x^T + \beta y^T) A z = \alpha (x^T A z) + \beta (y^T A z) = \alpha \langle x, z \rangle_A + \beta \langle y, z \rangle_A$$

* **Simetría:** Ya demostrada previamente ($\langle x, y \rangle_A = \langle y, x \rangle_A$). Por tanto, $\langle x, y \rangle_A = x^T A y$ es un producto interno válido en $\mathbb{R}^n$, cuya norma inducida asociada es $\lVert x \rVert_A = \sqrt{x^T A x}$.

3. **Demostración de (c): Identidad del Paralelogramo y deducción de ortogonalidad:**

Expandimos el cuadrado de la norma inducida de la suma $u + v$ y de la diferencia $u - v$ empleando la bilinealidad y simetría del producto interno real ($\langle u, v \rangle = \langle v, u \rangle$):

$$\lVert u + v \rVert^2 = \langle u + v, u + v \rangle = \langle u, u \rangle + 2\langle u, v \rangle + \langle v, v \rangle = \lVert u \rVert^2 + 2\langle u, v \rangle + \lVert v \rVert^2$$

$$\lVert u - v \rVert^2 = \langle u - v, u - v \rangle = \langle u, u \rangle - 2\langle u, v \rangle + \langle v, v \rangle = \lVert u \rVert^2 - 2\langle u, v \rangle + \lVert v \rVert^2$$

Sumando ambas identidades miembro a miembro, los términos cruzados $+2\langle u, v \rangle$ y $-2\langle u, v \rangle$ se cancelan exactamente, obteniendo la Identidad del Paralelogramo:

$$\lVert u + v \rVert^2 + \lVert u - v \rVert^2 = 2\lVert u \rVert^2 + 2\lVert v \rVert^2$$

Finalmente, si restamos ambas expansiones en lugar de sumarlas:

$$\lVert u + v \rVert^2 - \lVert u - v \rVert^2 = 4\langle u, v \rangle$$

Al cumplirse la hipótesis $\lVert u + v \rVert = \lVert u - v \rVert$, también se cumple $\lVert u + v \rVert^2 = \lVert u - v \rVert^2$, por lo que el miembro izquierdo es igual a cero:

$$4\langle u, v \rangle = 0 \implies \langle u, v \rangle = 0 \implies u \perp v$$

## 5.2. Cálculo de Normas Matriciales y Caracterización de la Norma de Frobenius

> [!EXAMPLE] **Ejemplo 2:** Evaluación de Normas Matriciales y No Inducibilidad de Frobenius
> 
> Considere la matriz real $A \in \mathbb{R}^{3 \times 3}$ definida por:
> $$A = \begin{pmatrix} 2 & -1 & 3 \\ -4 & 0 & 2 \\ 1 & 5 & -2 \end{pmatrix}$$
> 
> 1. Calcule analíticamente $\lVert A \rVert_1$, $\lVert A \rVert_\infty$ y $\lVert A \rVert_F$, y establezca una cota superior garantizada para la norma espectral $\lVert A \rVert_2$ sin calcular autovalores.
>    
> 2. Demuestre de forma general que para la matriz identidad $I_n \in \mathbb{R}^{n \times n}$ ($n \ge 2$) se cumple $\lVert I_n \rVert_F = \sqrt{n}$ mientras que $\lVert I_n \rVert_2 = 1$, concluyendo por qué la norma de Frobenius no puede ser inducida por ninguna norma vectorial.

El objetivo de este ejercicio es aplicar las fórmulas operativas de las normas matriciales inducidas y de Frobenius sobre una matriz numérica concreta, contrastando la sencillez de su evaluación frente a la norma espectral, y demostrar formalmente la diferencia estructural que separa a la norma de Frobenius de toda la familia de normas subordinadas.

1. **Cálculo de $\lVert A \rVert_1$, $\lVert A \rVert_\infty$, $\lVert A \rVert_F$ y cota para $\lVert A \rVert_2$:**

* **Norma uno ($\lVert A \rVert_1$, máxima suma absoluta por columna):** Sumamos los valores absolutos de las entradas en cada una de las tres columnas de $A$:
* Columna $1$: $\lvert 2 \rvert + \lvert -4 \rvert + \lvert 1 \rvert = 2 + 4 + 1 = 7$.
* Columna $2$: $\lvert -1 \rvert + \lvert 0 \rvert + \lvert 5 \rvert = 1 + 0 + 5 = 6$.
* Columna $3$: $\lvert 3 \rvert + \lvert 2 \rvert + \lvert -2 \rvert = 3 + 2 + 2 = 7$.
* Tomando el máximo: $\lVert A \rVert_1 = \max\{7, 6, 7\} = 7$.


* **Norma infinito ($\lVert A \rVert_\infty$, máxima suma absoluta por fila):** Sumamos los valores absolutos de las entradas en cada una de las tres filas de $A$:
* Fila $1$: $\lvert 2 \rvert + \lvert -1 \rvert + \lvert 3 \rvert = 2 + 1 + 3 = 6$.
* Fila $2$: $\lvert -4 \rvert + \lvert 0 \rvert + \lvert 2 \rvert = 4 + 0 + 2 = 6$.
* Fila $3$: $\lvert 1 \rvert + \lvert 5 \rvert + \lvert -2 \rvert = 1 + 5 + 2 = 8$.
* Tomando el máximo: $\lVert A \rVert_\infty = \max\{6, 6, 8\} = 8$.


* **Norma de Frobenius ($\lVert A \rVert_F$):** Calculamos la raíz cuadrada de la suma de los cuadrados de todas las $9$ entradas de $A$:

$$\lVert A \rVert_F = \sqrt{2^2 + (-1)^2 + 3^2 + (-4)^2 + 0^2 + 2^2 + 1^2 + 5^2 + (-2)^2} = \sqrt{4 + 1 + 9 + 16 + 0 + 4 + 1 + 25 + 4} = \sqrt{64} = 8$$

* **Cota superior para $\lVert A \rVert_2$:** Dado que la norma espectral satisface $\lVert A \rVert_2 \le \lVert A \rVert_F$ y también la desigualdad de Hölder matricial $\lVert A \rVert_2 \le \sqrt{\lVert A \rVert_1 \lVert A \rVert_\infty}$, aseguramos sin calcular autovalores que:

$$\lVert A \rVert_2 \le \sqrt{7 \times 8} = \sqrt{56} \approx 7.483 < 8$$

2. **Demostración de $\lVert I_n \rVert_F = \sqrt{n}$ frente a $\lVert I_n \rVert_2 = 1$:**

Recordemos que la matriz identidad $I_n \in \mathbb{R}^{n \times n}$ tiene entradas $(I_n)_{ij} = \delta_{ij}$ ($1$ en las $n$ posiciones de la diagonal principal y $0$ fuera de ella).

* **Cálculo de $\lVert I_n \rVert_2$:** Para cualquier vector $x \in \mathbb{R}^n$, se cumple $I_n x = x$. Aplicando la definición de norma matricial inducida por la norma euclídea:

$$\lVert I_n \rVert_2 = \max_{\lVert x \rVert_2 = 1} \lVert I_n x \rVert_2 = \max_{\lVert x \rVert_2 = 1} \lVert x \rVert_2 = 1$$

* **Cálculo de $\lVert I_n \rVert_F$:** Aplicando la fórmula de traza $\lVert I_n \rVert_F = \sqrt{\operatorname{tr}(I_n^T I_n)}$ y sabiendo que $I_n^T I_n = I_n$:

$$\lVert I_n \rVert_F = \sqrt{\operatorname{tr}(I_n)} = \sqrt{\sum_{i=1}^n (I_n)_{ii}} = \sqrt{\underbrace{1 + 1 + \dots + 1}_{n \text{ veces}}} = \sqrt{n}$$

* **Conclusión sobre no inducibilidad:** Como toda norma matricial inducida por cualquier norma vectorial $\lVert \cdot \rVert_v$ debe satisfacer obligatoriamente $\lVert I_n \rVert = \max_{\lVert x \rVert_v = 1} \lVert I_n x \rVert_v = 1$, mientras que $\lVert I_n \rVert_F = \sqrt{n} > 1$ para todo $n \ge 2$, queda demostrado por reducción al absurdo que la norma de Frobenius no puede ser inducida por ninguna norma vectorial.

---

> [!RESOURCES] REFERENCIAS
> - **Burden, Hernández L., Faires, J. D.** *Análisis numérico* (10.ª ed.). Cengage Learning.
> - **De Boor, C.** *A Practical Guide to Splines*. Springer-Verlag.
> - **Hildebrand, F. B.** *Introduction to Numerical Analysis*. Dover Publications.
> - **Powell, M. J. D.** *Approximation Theory and Methods*. Cambridge University Press.
> - **Schultz, M. H.** *Spline Analysis*. Prentice-Hall.