---
created: 2026-12-03 11:23
title: Espacios Vectoriales y Transformaciones Lineales
semester: 5
subject:
  - "[[CALCULO 0-0 Nota Informativa|Cálculo Científico]]"
unit: 2
status: done
---

<h1 id="main-title"  align="center"> Espacios Vectoriales y Transformaciones Lineales </h1>

> [!TLDR] SÍNTESIS 
> Los **espacios vectoriales** y las **transformaciones lineales** constituyen el núcleo algebraico del **cálculo científico**, proporcionando el marco abstracto necesario para modelar sistemas de ecuaciones de alta dimensionalidad. Mediante el uso de **matrices**, operaciones por columnas y el análisis del **núcleo** y la **imagen**, esta teoría permite determinar la consistencia y unicidad de soluciones en problemas numéricos complejos de la ingeniería y la física moderna.

Gran parte de los fenómenos físicos y de ingeniería se describen mediante relaciones no lineales difíciles de resolver de forma cerrada. Sin embargo, tal como garantiza el Teorema de Taylor en vecindades locales de un punto $x_0$, cualquier función suficientemente suave puede aproximarse mediante una recta tangente o un polinomio cuyos coeficientes se despejan resolviendo un sistema de ecuaciones lineales. Al discretizar ecuaciones diferenciales o abordar problemas de optimización multidimensional, los algoritmos numéricos reducen el problema continuo original a sistemas lineales $Ax = b$ que en aplicaciones reales alcanzan millones de incógnitas.

Para diseñar métodos computacionales que resuelvan estos sistemas sin fallar ante degeneraciones algebraicas, resulta indispensable dominar la arquitectura interna de los arreglos numéricos, extender el concepto de vector hacia espacios funcionales y establecer criterios precisos sobre cuándo un sistema posee solución única, infinitas soluciones o ninguna.

# 1. Fundamentos Matriciales y Operaciones

## 1.1. Escalares, Vectores y Definición de Matriz

Es importante precisar el tipo de objetos numéricos con los que se trabaja en el álgebra lineal y definir formalmente las estructuras unidimensionales que sirven como bloques constructivos de cualquier matriz.

> [!QUOTE] **Definición 1:** Cuerpo de Escalares ($\mathbb{F}$)
> 
> En todo lo que sigue, $\mathbb{F}$ denotará el **cuerpo de escalares**, que en las aplicaciones científicas corresponde al conjunto de los números reales $\mathbb{R}$ o al conjunto de los números complejos $\mathbb{C}$. Dado un número complejo $z = a + bi \in \mathbb{C}$ (con $a, b \in \mathbb{R}$ e $i^2 = -1$), su **conjugado complejo** se define como $\bar{z} = a - bi$.

En lugar de establecer toda la teoría dos veces (una para los números reales y otra para los números complejos), se utiliza $\mathbb{F}$ (del inglés «Field») como etiqueta genérica. Si trabajamos con mediciones físicas comunes como distancias, masas o temperaturas, $\mathbb{F}$ representa a $\mathbb{R}$; si modelamos ondas, circuitos alternos, procesamiento de señales o fenómenos cuánticos donde aparecen raíces de números negativos, $\mathbb{F}$ representa a $\mathbb{C}$.

Una vez fijado el tipo de escalares, definimos los arreglos unidimensionales más elementales.

> [!QUOTE] **Definición 2:** Vectores Columna y Vectores Fila
> 
> Sea $\mathbb{F}$ un cuerpo de escalares y $n \in \mathbb{N}$:
> 
> 1. Un **vector columna** $x \in \mathbb{F}^n$ es una lista ordenada vertical de $n$ escalares $x_1, x_2, \dots, x_n \in \mathbb{F}$:
> 
> $$x = \begin{pmatrix} x_1 \\ x_2 \\ \vdots \\ x_n \end{pmatrix}$$
> 
> 1. Un **vector fila** $w \in \mathbb{F}^{1 \times n}$ es una lista ordenada horizontal de $n$ escalares $w_1, w_2, \dots, w_n \in \mathbb{F}$:
> 
> $$w = \begin{pmatrix} w_1 & w_2 & \cdots & w_n \end{pmatrix}$$

Mientras que en la física elemental un vector se visualiza únicamente como una «flecha con magnitud y dirección», en cálculo científico un vector es simplemente una lista ordenada de números que podemos sumar entre sí y estirar o encoger multiplicándolos por un escalar. Por convención, cada vez que mencionemos la palabra «vector» sin especificar orientación, nos referiremos siempre a un vector columna.

Al apilar varios vectores columna uno al lado del otro, obtenemos una tabla bidimensional.

> [!QUOTE] **Definición 3:** Matriz y Matriz Diagonal
> 
> El conjunto $\mathbb{F}^{m \times n}$ está formado por todos los arreglos rectangulares $A$ de $m$ filas y $n$ columnas con entradas $a_{ij} \in \mathbb{F}$ ($1 \le i \le m$, $1 \le j \le n$):
> 
> $$A = \begin{pmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mn} \end{pmatrix}$$
> 
> Cuando $m = n$, la matriz se denomina **cuadrada** de orden $n$, y las entradas $a_{11}, a_{22}, \dots, a_{nn}$ constituyen su **diagonal principal**. En particular, una matriz cuadrada $D \in \mathbb{F}^{n \times n}$ es una **matriz diagonal** si todas sus entradas fuera de la diagonal principal son nulas ($d_{ij} = 0$ para todo $i \neq j$), denotándose habitualmente como $D = \operatorname{diag}(d_{11}, d_{22}, \dots, d_{nn})$.

Una matriz es una tabla rectangular de números organizada en filas horizontales y columnas verticales, idéntica a una hoja de cálculo donde el primer subíndice $i$ indica la fila y el segundo subíndice $j$ indica la columna. Cuando la tabla tiene exactamente el mismo número de filas que de columnas, hablamos de una matriz cuadrada, cuya diagonal principal traza una línea desde la esquina superior izquierda hasta la esquina inferior derecha. Una matriz diagonal es una tabla cuadrada donde los únicos números distintos de cero viven sobre esa línea diagonal; su efecto al multiplicar un vector es escalar cada coordenada de forma independiente sin mezclar unas con otras.

## 1.2. Matrices Especiales, Vectores Canónicos

Sobre las matrices y vectores recién definidos distinguimos dos objetos que actúan como piezas de referencia en cualquier dimensión:

> [!QUOTE] **Definición 4:** Matriz Identidad y Vectores Canónicos
> 
> Sea $n \in \mathbb{N}$:
> 
> 1. La **matriz identidad** $I_n \in \mathbb{F}^{n \times n}$ es la matriz diagonal cuyas entradas satisfacen $(I_n)_{ij} = \delta_{ij}$ (delta de Kronecker, igual a $1$ si $i = j$ y $0$ si $i \neq j$):
> 
> $$I_n = \begin{pmatrix} 1 & 0 & \cdots & 0 \\ 0 & 1 & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & 1 \end{pmatrix}$$
> 
> 1. La $j$-ésima columna de $I_n$ se denomina **$j$-ésimo vector canónico** $e_j \in \mathbb{F}^n$, el cual posee un $1$ en la posición $j$ y $0$ en todas las demás coordenadas.

Cada uno de estos dos conceptos cumple una misión muy concreta:

- **La matriz identidad ($I_n$):** Es el equivalente exacto al número $1$ en el mundo de las matrices cuadradas. Está repleta de ceros excepto en su diagonal principal, donde tiene sólo unos. Si multiplicas cualquier matriz por la matriz identidad adecuada, la matriz original queda completamente intacta.

- **Los vectores canónicos ($e_j$):** Son las columnas individuales de la matriz identidad. Constituyen la generalización a $n$ dimensiones de los conocidos vectores unitarios $\hat{\imath}, \hat{\jmath}, \hat{k}$ de la geometría tridimensional. En la práctica funcionan como «selectores» o interruptores: en un panel de $n$ canales, el vector $e_3$ apaga todos los canales excepto el tercero, permitiendo aislar únicamente la tercera columna de una matriz cuando la multiplicamos por $e_3$.

## 1.3. Operadores de Transposición

A continuación formalizamos las dos operaciones estructurales que permiten reflejar una matriz respecto a su diagonal principal.

> [!QUOTE] **Definición 5:** Matriz Traspuesta y Matriz Adjunta Conjugada
> 
> Dada una matriz $A \in \mathbb{F}^{m \times n}$ con entradas $a_{ij}$:
> 
> 1. Su **matriz traspuesta** $A^T \in \mathbb{F}^{n \times m}$ es la matriz obtenida al intercambiar filas por columnas, definida entrada a entrada por $(A^T)_{ij} = a_{ji}$.
> 
> 2. Su **matriz adjunta** (o **traspuesta conjugada**) $A^* = \bar{A}^T \in \mathbb{F}^{n \times m}$ se obtiene al trasponer $A$ y conjugar cada una de sus entradas, definida por $(A^*)_{ij} = \overline{a_{ji}}$.

Trasponer una matriz ($A^T$) consiste en voltear la tabla respecto a su diagonal principal: la primera fila pasa a convertirse en la primera columna, la segunda fila en la segunda columna, y así sucesivamente. Si en nuestra tabla cotidiana de calificaciones ($3$ estudiantes $\times$ $4$ evaluaciones) calculamos $A^T$, simplemente reorganizamos la hoja de cálculo para que ahora las filas representen las $4$ evaluaciones y las columnas representen a los $3$ estudiantes.

Por su parte, calcular la adjunta conjugada ($A^*$) exige realizar dos pasos seguidos: primero traspones la tabla intercambiando filas por columnas, y segundo cambias el signo de la parte imaginaria de cada número complejo ($a + bi$ pasa a ser $a - bi$). Cuando todos los números de la matriz son reales ($\mathbb{F} = \mathbb{R}$), conjugar no altera ningún número, por lo que $A^*$ y $A^T$ son exactamente la misma matriz.

Cuando una matriz cuadrada permanece inalterada bajo estas operaciones de reflexión, adquiere propiedades estructurales fundamentales.

> [!QUOTE] **Definición 6:** Matrices Simétricas y Matrices Hermitianas
> 
> Sea $A \in \mathbb{F}^{n \times n}$ una matriz cuadrada:
> 
> 1. $A$ es **simétrica** si coincide con su propia traspuesta: $A = A^T$ (es decir, $a_{ij} = a_{ji}$ para todo $i, j$).
> 
> 2. $A$ es **hermitiana** si coincide con su propia adjunta conjugada: $A = A^*$ (es decir, $a_{ij} = \overline{a_{ji}}$ para todo $i, j$).

La simetría y la hermiticidad son propiedades de «espejo» exclusivas de matrices cuadradas:

- **Matriz simétrica:** Actúa como un espejo perfecto respecto a su diagonal principal: el número ubicado en la fila $2$, columna $3$ es idéntico al que está en la fila $3$, columna $2$. Un ejemplo cotidiano inmediato es una tabla de distancias por carretera entre varias ciudades: la distancia de Caracas a Valencia es exactamente igual a la distancia de regreso de Valencia a Caracas.

- **Matriz hermitiana:** Es exactamente la misma idea de espejo, pero adaptada a matrices con números complejos. Al reflejarla respecto a la diagonal y cambiar el signo de las partes imaginarias, recuperamos la matriz original (lo que además obliga a que los elementos de su diagonal principal sean siempre números reales puros). Si todas las entradas son reales, ser hermitiana y ser simétrica significa exactamente lo mismo. Como regla práctica de estudio, cada vez que una definición o demostración pase de $\mathbb{R}$ a $\mathbb{C}$, basta reemplazar $A^T$ por $A^*$ y «simétrica» por «hermitiana».

## 1.3. Suma de Matrices y Multiplicación por Columnas

Es importante recordar que la suma de matrices $A + B$ solo está definida cuando ambas matrices tienen exactamente el mismo tamaño ($m \times n$), y consiste en sumar casilla por casilla: $(A + B)_{ij} = a_{ij} + b_{ij}$. Por ejemplo:

$$\begin{pmatrix} 2 & 3 \\ 1 & 4 \end{pmatrix} + \begin{pmatrix} 5 & -1 \\ 0 & 2 \end{pmatrix} = \begin{pmatrix} 2+5 & 3+(-1) \\ 1+0 & 4+2 \end{pmatrix} = \begin{pmatrix} 7 & 2 \\ 1 & 6 \end{pmatrix}$$

Para el producto matricial, en cambio, particionamos la matriz $A \in \mathbb{F}^{m \times n}$ en sus $n$ vectores columna $a_1, a_2, \dots, a_n \in \mathbb{F}^m$, evitando sumatorias escalares dispersas.

> [!QUOTE] **Definición 7:** Interpretación por Columnas de los Productos Matriciales
> 
> Sea $A = \begin{pmatrix} a_1 & a_2 & \cdots & a_n \end{pmatrix} \in \mathbb{F}^{m \times n}$ una matriz particionada por sus columnas $a_j \in \mathbb{F}^m$:
> 
> 1. **Producto matriz-vector ($y = Ax$):** Para todo vector columna $x = (x_1, x_2, \dots, x_n)^T \in \mathbb{F}^n$, el vector resultante $y \in \mathbb{F}^m$ es una **combinación lineal de las columnas de $A$** ponderadas por las componentes de $x$:
> 
> $$Ax = \begin{pmatrix} a_1 & a_2 & \cdots & a_n \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \\ \vdots \\ x_n \end{pmatrix} = \sum_{j=1}^n x_j a_j = x_1 a_1 + x_2 a_2 + \cdots + x_n a_n$$
> 
> 1. **Producto matriz-matriz ($C = AB$):** Dada $B = \begin{pmatrix} b_1 & b_2 & \cdots & b_p \end{pmatrix} \in \mathbb{F}^{n \times p}$, la $k$-ésima columna $c_k \in \mathbb{F}^m$ del producto $C \in \mathbb{F}^{m \times p}$ se obtiene aplicando $A$ directamente sobre la $k$-ésima columna de $B$:
> 
> $$AB = A \begin{pmatrix} b_1 & b_2 & \cdots & b_p \end{pmatrix} = \begin{pmatrix} Ab_1 & Ab_2 & \cdots & Ab_p \end{pmatrix}$$

Multiplicar una matriz $A$ por un vector $x$ consite en mezclar las columnas de $A$ usando los números $x_1, \dots, x_n$ como recetas de dosificación. De igual modo, multiplicar $A$ por otra matriz $B$ (siempre que el número de columnas de $A$ coincida con el número de filas de $B$) equivale a aplicar simultáneamente esa misma operación de mezcla sobre cada columna individual de $B$. 

Como caso límite de interés, el producto de un vector columna $u \in \mathbb{F}^m$ por un vector fila $v^T \in \mathbb{F}^{1 \times n}$ produce el producto externo $uv^T \in \mathbb{F}^{m \times n}$, una matriz cuyas columnas son todas múltiplos de $u$ y cuyas filas son todas múltiplos de $v^T$. Para ilustrar la multiplicación matriz-vector por columnas, consideremos la matriz $A \in \mathbb{R}^{3 \times 3}$ y el vector $x = (2, 1, 3)^T$:

$$Ax = \begin{pmatrix} 2 & 4 & 0 \\ 3 & 1 & 0 \\ 5 & 2 & 1 \end{pmatrix} \begin{pmatrix} 2 \\ 1 \\ 3 \end{pmatrix} = 2 \begin{pmatrix} 2 \\ 3 \\ 5 \end{pmatrix} + 1 \begin{pmatrix} 4 \\ 1 \\ 2 \end{pmatrix} + 3 \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix} = \begin{pmatrix} 4 + 4 + 0 \\ 6 + 1 + 0 \\ 10 + 2 + 3 \end{pmatrix} = \begin{pmatrix} 8 \\ 7 \\ 15 \end{pmatrix}$$

Esta misma visión por columnas explica inmediatamente qué ocurre al multiplicar una matriz cualquiera, por ejemplo $A = \begin{pmatrix} 5 & 8 & -2 \\ 1 & 0 & 4 \\ 7 & 3 & 9 \end{pmatrix}$, por un vector canónico o por la matriz identidad:

- **Extracción de una columna ($Ae_j$):** Al multiplicar $A$ por el segundo vector canónico $e_2 = (0, 1, 0)^T$, los pesos de la combinación lineal son $0$ para la primera columna, $1$ para la segunda y $0$ para la tercera:

$$Ae_2 = \begin{pmatrix} 5 & 8 & -2 \\ 1 & 0 & 4 \\ 7 & 3 & 9 \end{pmatrix} \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix} = 0 \begin{pmatrix} 5 \\ 1 \\ 7 \end{pmatrix} + 1 \begin{pmatrix} 8 \\ 0 \\ 3 \end{pmatrix} + 0 \begin{pmatrix} -2 \\ 4 \\ 9 \end{pmatrix} = \begin{pmatrix} 8 \\ 0 \\ 3 \end{pmatrix}$$

El resultado extrae exactamente la segunda columna de $A$.

- **Invariancia bajo la identidad ($AI_3 = A$):** Como las columnas de $I_3$ son precisamente los tres vectores canónicos $\begin{pmatrix} e_1 & e_2 & e_3 \end{pmatrix}$, el producto matricial reconstruye intacta cada columna de $A$:

$$AI_3 = \begin{pmatrix} 5 & 8 & -2 \\ 1 & 0 & 4 \\ 7 & 3 & 9 \end{pmatrix} \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix} = \begin{pmatrix} Ae_1 & Ae_2 & Ae_3 \end{pmatrix} = \begin{pmatrix} 5 & 8 & -2 \\ 1 & 0 & 4 \\ 7 & 3 & 9 \end{pmatrix} = A$$

# 2. Espacios Vectoriales y Subespacios

Si restringiéramos el concepto de vector únicamente a las listas de números en $\mathbb{R}^n$, dejaríamos fuera muchos objetos importantes del cálculo científico. Por ello es necesario abstraerse de las reglas algebraicas que gobiernan la suma y el escalamiento dentro de la estructura de espacio vectorial.

## 2.1. Axiomas y Ejemplos Más Allá de $\mathbb{R}^n$

> [!QUOTE] **Definición 8:** Espacio Vectorial sobre un Cuerpo $\mathbb{F}$
> 
> Un **espacio vectorial** (o espacio lineal) es una cuaterna $(V, \mathbb{F}, +, \cdot)$ formada por un cuerpo de escalares $\mathbb{F}$ ($\mathbb{R}$ o $\mathbb{C}$), un conjunto no vacío $V$ cuyos elementos se denominan **vectores**, una operación de **adición vectorial** $+ : V \times V \to V$ y una operación de **multiplicación por escalar** $\cdot : \mathbb{F} \times V \to V$ que satisfacen los ocho axiomas siguientes para todo $u, v, w \in V$ y todo $\alpha, \beta \in \mathbb{F}$:
> 
> 1. **Conmutatividad de la suma:** $u + v = v + u$.
> 
> 2. **Asociatividad de la suma:** $u + (v + w) = (u + v) + w$.
> 
> 3. **Existencia de vector nulo:** Existe un único vector $\mathbf{0} \in V$ tal que $v + \mathbf{0} = v$ para todo $v \in V$.
> 
> 4. **Existencia de opuesto aditivo:** Para cada $v \in V$ existe un único vector $-v \in V$ tal que $v + (-v) = \mathbf{0}$.
> 
> 5. **Neutro multiplicativo escalar:** $1 \cdot v = v$ para todo $v \in V$.
> 
> 6. **Asociatividad mixta:** $(\alpha \beta) v = \alpha (\beta v)$.
> 
> 7. **Distributividad respecto a la suma vectorial:** $\alpha (u + v) = \alpha u + \alpha v$.
> 
> 8. **Distributividad respecto a la suma escalar:** $(\alpha + \beta) v = \alpha v + \beta v$.

Un espacio vectorial es cualquier colección de objetos que pueden sumarse entre sí y multiplicarse por números sin salirse del conjunto, respetando las mismas reglas aritméticas básicas de los números reales. Cuando los objetos de un conjunto cumplen estas ocho propiedades, cualquier teorema demostrado para vectores abstractos se aplica automáticamente a todos ellos sin importar su naturaleza física.

En el análisis numérico trabajamos habitualmente con cuatro familias fundamentales de espacios vectoriales:

- **Espacios de tuplas $\mathbb{F}^n$ ($\mathbb{R}^n$ y $\mathbb{C}^n$):** Vectores columna de $n$ componentes con suma y producto escalar componente a componente.

- **Espacios de matrices $\mathbb{F}^{m \times n}$:** Matrices de dimensiones fijas $m \times n$ con suma entrada a entrada; por ejemplo, una cuadrícula de temperaturas medidas en una placa metálica es una matriz a la que se le aplica toda la teoría lineal.

- **Espacios de polinomios $\mathbb{P}_n$:** Conjunto de todos los polinomios $p(x) = c_0 + c_1 x + \dots + c_n x^n$ con coeficientes $c_i \in \mathbb{F}$ de **grado menor o igual a $n$** (incluyendo el polinomio nulo).

- **Espacios de funciones continuas $C[a, b]$:** Conjunto de todas las funciones continuas $f: [a, b] \to \mathbb{F}$ con las operaciones puntuales $(f + g)(x) = f(x) + g(x)$ y $(\alpha f)(x) = \alpha f(x)$; en física e ingeniería, las ondas sonoras o señales eléctricas continuas viven en este espacio.

## 2.2. Subespacios Vectoriales

Dentro de un espacio vectorial grande $V$, con frecuencia interesa estudiar subconjuntos más pequeños $S \subseteq V$ que conserven por sí mismos la estructura de espacio vectorial.

> [!QUOTE] **Teorema 1:** Subespacio Vectorial y Criterio Práctico
> 
> Un subconjunto $S \subseteq V$ de un espacio vectorial $V$ sobre $\mathbb{F}$ es un **subespacio vectorial** (denotado $S \le V$) si $S$ es un espacio vectorial con las mismas operaciones de adición y multiplicación por escalar definidas en $V$.
> 
> Un subconjunto $S \subseteq V$ es un subespacio vectorial si y solo si cumple las tres condiciones siguientes:
> 
> 1. **No vacío:** $S \neq \emptyset$ (en la práctica, el vector nulo pertenece al subconjunto: $\mathbf{0} \in S$).
> 
> 2. **Cerradura bajo la suma vectorial:** $\forall x, y \in S \implies x + y \in S$.
>    
> 3. **Cerradura bajo la multiplicación por escalar:** $\forall x \in S,\; \forall \alpha \in \mathbb{F} \implies \alpha x \in S$.

Como los elementos de $S$ ya viven dentro de $V$, heredan automáticamente la conmutatividad, la asociatividad y las leyes distributivas de $V$. Por ello, para demostrar que $S$ es un subespacio no hace falta comprobar los ocho axiomas originales, sino únicamente que el conjunto no está vacío (comprobando que contiene al origen $\mathbf{0}$) y que es «cerrado», es decir, que al sumar dos elementos de $S$ o multiplicarlos por cualquier número nunca nos salimos de $S$.

Las condiciones de cerradura bajo la suma y bajo producto por escalar pueden agruparse en una sola condición equivalente llamada cerradura lineal:

$$\forall x, y \in S,\; \forall \alpha \in \mathbb{F} \implies x + \alpha y \in S$$

Esta única expresión engloba ambas reglas simultáneamente: al fijar $\alpha = 1$ recuperamos la cerradura bajo la suma ($x + y \in S$), y al fijar $x = \mathbf{0}$ recuperamos la cerradura bajo producto escalar ($\alpha y \in S$).

## 2.3. Demostraciones de Subespacios y Contraejemplos

### 2.3.1. Matrices simétricas en $\mathbb{R}^{n \times n}$

Consideremos como espacio total $V = \mathbb{R}^{n \times n}$ (todas las matrices cuadradas reales de tamaño $n \times n$) y definamos el subconjunto $S = \{A \in \mathbb{R}^{n \times n} : A = A^T\}$ donde $S$ es el conjunto de todas las matrices simétricas de orden $n$, es decir, aquellas matrices cuadradas que no cambian cuando las trasponemos. Queremos verificar si sumar o escalar matrices simétricas siempre produce otra matriz simétrica, para ello verificamos las siguientes propiedades:

- **No vacío:** Tomemos la matriz nula $O \in \mathbb{R}^{n \times n}$ (llena de ceros). Al intercambiar sus filas por columnas sigue siendo la matriz llena de ceros ($O^T = O$). Esto quiere decir que la matriz nula cumple la regla de simetría, por lo que $O \in S$ y el conjunto $S$  es un conjunto no vacío ($S \neq \emptyset$).

- **Cerradura lineal:** Tomemos dos matrices cualesquiera $A, B \in S$ (esto quiere decir que ambas son simétricas, por lo que sabemos por hipótesis que $A^T = A$ y $B^T = B$) y un número real cualquiera $\alpha \in \mathbb{R}$. Queremos comprobar si la nueva matriz $A + \alpha B$ también es simétrica, es decir, si su traspuesta es igual a ella misma. Aplicando la propiedad de linealidad de la transposición:

$$(A + \alpha B)^T = A^T + \alpha B^T = A + \alpha B$$

Esto quiere decir que al trasponer la combinación $A + \alpha B$ recuperamos exactamente la misma matriz original. Por lo tanto, $A + \alpha B \in S$, lo que demuestra que las matrices simétricas forman un subespacio vectorial de $\mathbb{R}^{n \times n}$.

### 2.3.2. Polinomios de grado menor o igual a $n$ ($\mathbb{P}_n$) en $C[a, b]$

Sea $V = C[a, b]$ el espacio de todas las funciones continuas en el intervalo $[a, b]$, y sea el conjunto $S = \mathbb{P}_n = \{p : \deg(p) \le n\}$, que representa el conjunto de todos los polinomios cuyo grado es a lo sumo $n$ (incluyendo constantes y polinomios de grado menor) verificamos:

* **No vacío:** El polinomio nulo $p_0(x) \equiv 0$ es una función continua y pertenece por convenio a $\mathbb{P}_n$. Esto quiere decir que el vector cero del espacio vive dentro de $S$, por lo que $S \neq \emptyset$.

* **Cerradura lineal:** Sean dos polinomios cualesquiera $p(x) = \sum_{k=0}^n c_k x^k$ y $q(x) = \sum_{k=0}^n d_k x^k$ que pertenezcan a $\mathbb{P}_n$, junto con un escalar $\alpha \in \mathbb{R}$. Al formar la combinación $(p + \alpha q)(x) = \sum_{k=0}^n (c_k + \alpha d_k) x^k$, observamos que la mayor potencia de $x$ que puede aparecer sigue siendo $x^n$ (incluso si los coeficientes de $x^n$ se cancelan entre sí, el grado disminuye y sigue siendo menor o igual a $n$). Esto quiere decir que la combinación nunca supera el grado $n$, por lo que $p + \alpha q \in \mathbb{P}_n$ y queda demostrado que $\mathbb{P}_n$ es un subespacio de $C[a, b]$.

### 2.3.3. Intersección de dos subespacios ($S_1 \cap S_2$)

Supongamos que $S_1 \le V$ y $S_2 \le V$ son dos subespacios vectoriales de un mismo espacio $V$. Su intersección $S_1 \cap S_2$ representa el conjunto de todos los vectores que cumplen simultáneamente las condiciones de $S_1$ y las condiciones de $S_2$.

- **No vacío:** Como tanto $S_1$ como $S_2$ son subespacios, el vector nulo $\mathbf{0}$ pertenece obligatoriamente a $S_1$ y también pertenece a $S_2$. Esto quiere decir que $\mathbf{0}$ está en ambos conjuntos a la vez ($\mathbf{0} \in S_1 \cap S_2$), asegurando que la intersección nunca es vacía.

- **Cerradura lineal:** Tomemos dos vectores $x, y \in S_1 \cap S_2$ y un escalar $\alpha \in \mathbb{F}$. Que $x$ e $y$ estén en la intersección quiere decir que ambos pertenecen a $S_1$ y ambos pertenecen a $S_2$. Como $S_1$ es subespacio, la combinación $x + \alpha y$ permanece dentro de $S_1$; del mismo modo, como $S_2$ es subespacio, $x + \alpha y$ también permanece dentro de $S_2$. Al pertenecer a los dos conjuntos simultáneamente, concluimos que $x + \alpha y \in S_1 \cap S_2$, demostrando que la intersección de subespacios siempre es un subespacio.

### 2.3.4. Polinomios de grado exactamente $n$

Consideremos el conjunto $W_n = \{p : \deg(p) = n\}$, formado exclusivamente por los polinomios cuyo grado es exactamente igual a $n$. Este conjunto no es un subespacio vectorial por dos razones: primero, el polinomio nulo no tiene grado $n$ (así que el origen no pertenece al conjunto); segundo, falla la cerradura bajo la suma.

Para verlo con un ejemplo numérico concreto para $n = 2$ (polinomios cuadráticos), consideremos los polinomios $p(x) = x^2 + 3x$ y $q(x) = -x^2 + 5$. Ambos pertenecen a $W_2$ porque ambos tienen grado exactamente igual a $2$. Sin embargo, al sumarlos:

$$(p + q)(x) = (x^2 + 3x) + (-x^2 + 5) = 3x + 5$$

El término cuadrático se cancela y el polinomio resultante tiene grado $1 \neq 2$, saliéndose por completo del conjunto $W_2$.

### 2.3.5. Unión de dos subespacios ($S_1 \cup S_2$)

A diferencia de la intersección, la unión de dos subespacios vectoriales no es en general un subespacio vectorial. Para comprobarlo en el plano $V = \mathbb{R}^2$, tomemos el eje horizontal $S_1 = \{(x, 0)^T : x \in \mathbb{R}\}$ y el eje vertical $S_2 = \{(0, y)^T : y \in \mathbb{R}\}$. Ambos ejes pasan por el origen y son subespacios de $\mathbb{R}^2$.

Consideremos el vector $u = (1, 0)^T$ (que está en $S_1$, por lo tanto pertenece a la unión $S_1 \cup S_2$) y el vector $v = (0, 1)^T$ (que está en $S_2$, por lo tanto también pertenece a la unión $S_1 \cup S_2$). Sin embargo, al sumarlos:

$$u + v = \begin{pmatrix} 1 \\ 0 \end{pmatrix} + \begin{pmatrix} 0 \\ 1 \end{pmatrix} = \begin{pmatrix} 1 \\ 1 \end{pmatrix}$$

El vector resultante $(1, 1)^T$ no tiene ninguna coordenada igual a cero, así que no pertenece ni al eje horizontal ni al eje vertical ($u + v \notin S_1 \cup S_2$), violando la cerradura bajo la suma.

# 3. Combinaciones Lineales, Independencia Lineal, Bases y Dimensión

Disponer de un espacio vectorial $V$ con infinitos elementos plantea un problema operativo inmediato: es imposible almacenar o manipular explícitamente cada vector por separado. Necesitamos encontrar un conjunto finito de «bloques constructivos» elementales a partir de los cuales pueda ensamblarse cualquier vector del espacio sin redundancias ni ambigüedades.

## 3.1. Espacio Generado e Independencia Lineal

> [!QUOTE] **Definición 9:** Combinación Lineal, Espacio Generado e Independencia Lineal
> Sea $V$ un espacio vectorial sobre $\mathbb{F}$ y sea $S = \{v_1, v_2, \dots, v_k\} \subseteq V$ un conjunto finito de vectores:
> 
> 1. **Combinación lineal y Espacio generado:** Todo vector de la forma $v = \sum_{i=1}^k \alpha_i v_i$ con escalares $\alpha_i \in \mathbb{F}$ es una **combinación lineal** de los elementos de $S$. El conjunto de todas las combinaciones lineales posibles se denomina **espacio generado** (o expandido) por $S$:
> 
> $$\operatorname{span}(S) = \operatorname{exp}(S) = \left\{ v \in V : v = \sum_{i=1}^k \alpha_i v_i,\; \alpha_i \in \mathbb{F} \right\}$$
> 
> 1. **Independencia lineal:** El conjunto $S = \{v_1, v_2, \dots, v_k\}$ es **linealmente independiente (LI)** si la única combinación lineal que produce el vector nulo es la combinación trivial con todos los coeficientes iguales a cero:
> 
> $$\sum_{i=1}^k \alpha_i v_i = \mathbf{0} \implies \alpha_1 = \alpha_2 = \dots = \alpha_k = 0$$
> 
> Si existe al menos un escalar $\alpha_i \neq 0$ tal que $\sum_{i=1}^k \alpha_i v_i = \mathbf{0}$, el conjunto se denomina **linealmente dependiente (LD)**.

El espacio generado $\operatorname{span}(S)$ es el catálogo completo de todo lo que podemos fabricar mezclando los vectores de $S$ en distintas proporciones ( $\operatorname{span}(S)$ siempre constituye un subespacio vectorial de $V$, pues sumar dos mezclas sigue siendo una mezcla de los mismos ingredientes y fijar todos los pesos en cero entrega $\mathbf{0}$). Por su parte, la independencia lineal mide la ausencia de redundancia, esto quiere decir que ningún vector de la lista puede fabricarse combinando los demás. Si algún vector fuera redundante, podríamos restarlo de la combinación que lo produce y obtener el vector nulo usando pesos distintos de cero.

Para visualizar ambos conceptos es util usar una cocina como analogía: imagine que se desea preparar masas de arepa y se dispone del conjunto de ingredientes $S = \{v_{\text{agua}}, v_{\text{sal}}, v_{\text{harina}}\}$. Combinar linealmente $\alpha_1 v_{\text{agua}} + \alpha_2 v_{\text{sal}} + \alpha_3 v_{\text{harina}}$ equivale a mezclar cantidades proporcionales de cada ingrediente (el amasado es lineal, a diferencia de asar la arepa en el budare, que es un proceso físico no lineal):

- El espacio generado $\operatorname{span}(S)$ contiene todas las mezclas posibles: masa tradicional para arepa, masa más aguada para bollitos, masa desabrida (fijando $\alpha_2 = 0$), e incluso agua pura ($\alpha_2 = \alpha_3 = 0$) o sal sola ($\alpha_1 = \alpha_3 = 0$). Sin embargo, una «arepa oriental dulce» cae fuera de $\operatorname{span}(S)$ porque el azúcar no pertenece a la despensa $S$.

- Si ahora se añade a la mesa un cuarto recipiente con agua salada ($v_{\text{agua salada}}$), el espacio generado no crece en absoluto, porque el agua salada ya podía fabricarse mezclando agua y sal ($v_{\text{agua salada}} = \beta_1 v_{\text{agua}} + \beta_2 v_{\text{sal}}$). El nuevo conjunto de elementos se vuelve linealmente dependiente, pues $1 \cdot v_{\text{agua salada}} - \beta_1 v_{\text{agua}} - \beta_2 v_{\text{sal}} = \mathbf{0}$.

## 3.2. Verificación de Independencia y Dependencia Lineal

Analicemos paso a paso dos casos matemáticos concretos para dominar el procedimiento de verificación:

### 3.2.1. Un Conjunto Linealmente Dependiente en $\mathbb{R}^2$

Consideremos el conjunto $S_1 = \left\{ \begin{pmatrix} 1 \\ 0 \end{pmatrix}, \begin{pmatrix} 0 \\ 1 \end{pmatrix}, \begin{pmatrix} 2 \\ 2 \end{pmatrix} \right\} \subseteq \mathbb{R}^2$. Para determinar si es LI o LD, planteamos la ecuación vectorial de combinación lineal igualada al vector nulo:

$$\alpha_1 \begin{pmatrix} 1 \\ 0 \end{pmatrix} + \alpha_2 \begin{pmatrix} 0 \\ 1 \end{pmatrix} + \alpha_3 \begin{pmatrix} 2 \\ 2 \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \end{pmatrix}$$

Al operar componente a componente, obtenemos un sistema de dos ecuaciones lineales con tres incógnitas:

$$\begin{cases} \alpha_1 + 2\alpha_3 = 0 \implies \alpha_1 = -2\alpha_3 \\ \alpha_2 + 2\alpha_3 = 0 \implies \alpha_2 = -2\alpha_3 \end{cases}$$

Aquí $\alpha_3$ actúa como variable libre y puede tomar cualquier valor distinto de cero. Si elegimos, por ejemplo, $\alpha_3 = -1$, obtenemos $\alpha_1 = 2$ y $\alpha_2 = 2$. Comprobamos la combinación:

$$2 \begin{pmatrix} 1 \\ 0 \end{pmatrix} + 2 \begin{pmatrix} 0 \\ 1 \end{pmatrix} - 1 \begin{pmatrix} 2 \\ 2 \end{pmatrix} = \begin{pmatrix} 2 + 0 - 2 \\ 0 + 2 - 2 \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \end{pmatrix}$$

Como encontramos escalares no nulos ($\alpha_1 = 2, \alpha_2 = 2, \alpha_3 = -1$) que producen el vector nulo, concluimos que $S_1$ es linealmente dependiente (el tercer vector es redundante porque es combinación de los dos primeros).

### 3.2.2. Un Conjunto Linealmente Independiente en $\mathbb{P}_2$

Consideremos ahora los tres monomios básicos $S_2 = \{1, x, x^2\}$ dentro del espacio de polinomios cuadráticos $\mathbb{P}_2$. Planteamos la combinación lineal igualada al polinomio nulo (el polinomio que vale cero para todo número real $x \in \mathbb{R}$):

$$a_0 \cdot 1 + a_1 x + a_2 x^2 = 0 \qquad \forall x \in \mathbb{R}$$

Para demostrar que la única solución es $a_0 = a_1 = a_2 = 0$, evaluamos la identidad en tres valores particulares de $x$:

1. Evaluando en $x = 0$: $a_0 + a_1(0) + a_2(0)^2 = 0 \implies a_0 = 0$.
2. Evaluando en $x = 1$ (ya sabiendo que $a_0 = 0$): $a_1(1) + a_2(1)^2 = 0 \implies a_1 + a_2 = 0$.
3. Evaluando en $x = -1$: $a_1(-1) + a_2(-1)^2 = 0 \implies -a_1 + a_2 = 0$.

Sumando las dos últimas ecuaciones obtenemos $2a_2 = 0 \implies a_2 = 0$, y sustituyendo de vuelta resulta $a_1 = 0$. Como la única forma de obtener el polinomio nulo es eligiendo $a_0 = a_1 = a_2 = 0$, concluimos que $\{1, x, x^2\}$ es linealmente independiente.

## 3.3. Bases, Unicidad de Coordenadas y Dimensión

Cuando un conjunto de vectores logra cubrir todo el espacio sin contener ni un solo elemento redundante, alcanza el equilibrio óptimo de representación. Separamos formalmente la definición de base y dimensión del teorema que garantiza la unicidad de las coordenadas.

> [!QUOTE] **Definición 10:** Base y Dimensión de un Espacio Vectorial
> 
> Sea $V$ un espacio vectorial sobre $\mathbb{F}$:
> 
> 1. **Base:** Un conjunto finito $B = \{v_1, v_2, \dots, v_n\} \subseteq V$ es una **base** de $V$ si cumple simultáneamente dos condiciones: $B$ es linealmente independiente y genera todo el espacio ($\operatorname{span}(B) = V$).
> 
> 2. **Dimensión:** Todas las bases de un espacio vectorial finitamente generado poseen exactamente el mismo número de elementos $n$, llamado **dimensión** de $V$ y denotado $\dim(V) = n$ (por convenio, $\dim(\{\mathbf{0}\}) = 0$). Si no existe ningún conjunto finito que genere $V$, se dice que $V$ tiene **dimensión infinita** ($\dim(V) = \infty$).

> [!QUOTE] **Teorema 2:** Unicidad de las Coordenadas en una Base
> Si $B = \{v_1, v_2, \dots, v_n\}$ es una base de un espacio vectorial $V$ sobre $\mathbb{F}$, entonces cada vector $v \in V$ se escribe de **manera única** como combinación lineal de los elementos de $B$:
> 
> $$v = \sum_{i=1}^n \alpha_i v_i$$
> 
> Los escalares únicos $(\alpha_1, \alpha_2, \dots, \alpha_n)^T \in \mathbb{F}^n$ se denominan **coordenadas** del vector $v$ respecto a la base $B$.

Una base es el «kit mínimo e indispensable» de bloques básicos necesarios para construir absolutamente cualquier elemento de $V$ sin que sobre ni falte ninguna pieza. Para visualizarlo, imagine que desea llegar a cualquier punto de un mapa plano ($\mathbb{R}^2$):

- Si solo dispone de movimiento horizontal (Este-Oeste), quedará atrapado en una línea recta y jamás podrá subir ni bajar: le falta un bloque (no genera todo el espacio).

- Si dispone de movimiento horizontal, movimiento vertical y además un desplazamiento diagonal (Noreste), el movimiento diagonal sobra porque ya podía lograrlo combinando pasos horizontales y verticales: le sobra un bloque (es redundante o linealmente dependiente).

- El conjunto formado únicamente por $\{\text{horizontal}, \text{vertical}\}$ tiene lo justo y necesario: es una base, y como posee $2$ elementos, la dimensión del plano es $2$.

Un mismo espacio vectorial no tiene una única base; cualquier par de direcciones que no apunten sobre la misma línea sirve como base del plano. Por ejemplo:

- **Base canónica de $\mathbb{R}^2$:** El conjunto $B_1 = \left\{ \begin{pmatrix} 1 \\ 0 \end{pmatrix}, \begin{pmatrix} 0 \\ 1 \end{pmatrix} \right\}$ es independiente y genera cualquier vector $\begin{pmatrix} 5 \\ -3 \end{pmatrix}$ mediante los pesos únicos $(5, -3)$:

$$5 \begin{pmatrix} 1 \\ 0 \end{pmatrix} + (-3) \begin{pmatrix} 0 \\ 1 \end{pmatrix} = \begin{pmatrix} 5 \\ -3 \end{pmatrix}$$

- **Una base «inclinada» en $\mathbb{R}^2$:** El conjunto $B_2 = \left\{ \begin{pmatrix} 1 \\ 1 \end{pmatrix}, \begin{pmatrix} 1 \\ -1 \end{pmatrix} \right\}$ también es una base de $\mathbb{R}^2$. Para fabricar el mismo vector $\begin{pmatrix} 5 \\ -3 \end{pmatrix}$ con esta base, resolvemos $\alpha \begin{pmatrix} 1 \\ 1 \end{pmatrix} + \beta \begin{pmatrix} 1 \\ -1 \end{pmatrix} = \begin{pmatrix} 5 \\ -3 \end{pmatrix}$, obteniendo el sistema $\alpha + \beta = 5$ y $\alpha - \beta = -3$, cuya única solución es $\alpha = 1$ y $\beta = 4$:

$$1 \begin{pmatrix} 1 \\ 1 \end{pmatrix} + 4 \begin{pmatrix} 1 \\ -1 \end{pmatrix} = \begin{pmatrix} 1 \\ 1 \end{pmatrix} + \begin{pmatrix} 4 \\ -4 \end{pmatrix} = \begin{pmatrix} 5 \\ -3 \end{pmatrix}$$

Los números $(1, 4)$ son las coordenadas únicas de ese vector en la base $B_2$.

- **Conjuntos que fallan como base:** En $\mathbb{R}^3$, el conjunto $\left\{ \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}, \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix} \right\}$ es linealmente independiente pero no es base porque cualquier combinación suya deja la tercera coordenada en $0$, haciendo imposible fabricar vectores con altura como $\begin{pmatrix} 1 \\ 1 \\ 5 \end{pmatrix}$.

- **Base canónica de polinomios $\mathbb{P}_n$:** En $\mathbb{P}_2$, el conjunto $B = \{1, x, x^2\}$ es una base de $3$ elementos (cualquier polinomio $7 - 4x + 3x^2$ tiene coordenadas únicas $(7, -4, 3)$), por lo que $\dim(\mathbb{P}_2) = 3$. En general, $\dim(\mathbb{P}_n) = n + 1$.

El contraste entre dimensión finita e infinita gobierna la simulación computacional: mientras $\mathbb{R}^n$ y $\mathbb{P}_n$ tienen dimensión finita, el espacio de funciones continuas $C[a, b]$ posee dimensión infinita porque ningún conjunto finito de funciones puede generar todas las curvas continuas posibles. Cuando aproximamos una función continua $f \in C[a, b]$ mediante un polinomio $p \in \mathbb{P}_n$, estamos discretizando el problema: proyectamos un objeto de un espacio continuo de dimensión infinita sobre un subespacio de dimensión finita $n + 1$ manipulable por un computador.

## 3.4. Demostración de la Unicidad de Coordenadas

Para demostrar el Teorema 2 por reducción al absurdo, suponemos que un mismo vector $v \in V$ admite dos descomposiciones aparentemente distintas en la base $B = \{v_1, v_2, \dots, v_n\}$:

$$v = \sum_{i=1}^n \alpha_i v_i \qquad \text{y} \qquad v = \sum_{i=1}^n \beta_i v_i$$

El objetivo es probar que los coeficientes $\alpha_i$ y los coeficientes $\beta_i$ tienen que ser idénticos uno por uno. Para ello, restamos ambas igualdades miembro a miembro y agrupamos los términos semejantes usando la distributividad del espacio vectorial:

$$\mathbf{0} = v - v = \sum_{i=1}^n \alpha_i v_i - \sum_{i=1}^n \beta_i v_i = \sum_{i=1}^n (\alpha_i - \beta_i) v_i$$

Ahora observamos esta última ecuación: tenemos una combinación lineal de los vectores $v_1, \dots, v_n$ que da como resultado el vector nulo $\mathbf{0}$. Como $B$ es una base, sabemos por definición que sus vectores son linealmente independientes, lo cual obliga a que todos los escalares que acompañan a los vectores en una suma nula sean iguales a cero:

$$\alpha_i - \beta_i = 0 \implies \alpha_i = \beta_i \quad \forall i = 1, 2, \dots, n$$

Esto demuestra que no pueden existir dos representaciones distintas: las coordenadas de cualquier vector en una base son absolutamente únicas.

# 4. Transformaciones Lineales, Núcleo e Imagen

Una vez establecidos los espacios vectoriales donde viven los datos, necesitamos estudiar las funciones que transforman vectores de un espacio de partida $V$ en vectores de un espacio de llegada $W$ preservando intacta la estructura de combinaciones lineales.

## 4.1. Definición de Transformación Lineal y Representación Matricial

> [!QUOTE] **Definición 11:** Transformación Lineal
> 
> Sean $V$ y $W$ dos espacios vectoriales sobre un mismo cuerpo $\mathbb{F}$. Una aplicación $T : V \to W$ es una **transformación lineal** (u operador lineal) si preserva las combinaciones lineales, es decir, si satisface:
> 
> $$\forall x, y \in V,\; \forall \alpha \in \mathbb{F}: \quad T(x + \alpha y) = T(x) + \alpha T(y)$$
> 
> equivalentemente expresado mediante las dos propiedades separadas $T(x + y) = T(x) + T(y)$ (**aditividad**) y $T(\alpha x) = \alpha T(x)$ (**homogeneidad**).

Una transformación lineal es una máquina de procesamiento en la que da exactamente lo mismo mezclar y escalar las entradas antes de pasarlas por la máquina que pasar cada entrada por separado y mezclar luego los resultados. En espacios de dimensión finita ($\mathbb{F}^n \to \mathbb{F}^m$), toda transformación lineal se representa mediante la multiplicación por una matriz $A \in \mathbb{F}^{m \times n}$ en la forma $T(x) = Ax$. En espacios funcionales de dimensión infinita, ejemplos clásicos de transformaciones lineales son el operador de derivación $D(f) = f'$ y el operador de integración $(Tf)(x) = \int_0^x f(t)\,dt$.

## 4.2. Imagen, Núcleo y Caracterización de Inyectividad

Al aplicar una transformación $T : V \to W$ sobre todos los vectores de $V$, distinguimos dos subconjuntos críticos: 

- El conjunto de salidas que efectivamente logramos alcanzar en $W$.
- El conjunto de entradas de $V$ que la transformación aniquila enviándolas al cero de $W$.

Separamos la definición formal de estos dos conjuntos del teorema que recoge sus propiedades estructurales.

> [!QUOTE] **Definición 12:** Imagen (Alcance) y Núcleo (Kernel)
> 
> Sea $T : V \to W$ una transformación lineal entre espacios vectoriales sobre $\mathbb{F}$:
> 
> 1. **Imagen o alcance ($\operatorname{Im}(T)$ o $R(T)$):** Es el subconjunto de vectores del espacio de llegada $W$ que son resultado de aplicar $T$ a al menos un vector de $V$:
> 
> $$\operatorname{Im}(T) = \{ y \in W : \exists\, x \in V \text{ tal que } y = T(x) \}$$
> 
> Para la transformación matricial $T(x) = Ax$ ($A \in \mathbb{F}^{m \times n}$), la imagen $R(A)$ coincide con el **espacio columna** de $A$: $R(A) = \operatorname{span}\{a_1, a_2, \dots, a_n\} \le \mathbb{F}^m$.
> 
> 1. **Núcleo o kernel ($\ker(T)$ o $N(T)$):** Es el subconjunto de vectores del espacio de partida $V$ que la transformación envía al vector nulo de $W$:
> 
> $$\ker(T) = \{ x \in V : T(x) = \mathbf{0}_W \}$$
> 
> Para una matriz $A \in \mathbb{F}^{m \times n}$, el núcleo $N(A) = \{ x \in \mathbb{F}^n : Ax = \mathbf{0} \}$ es el conjunto solución del sistema homogéneo asociado.

> [!QUOTE] **Teorema 3:** Propiedades Estructurales y Caracterización de Inyectividad
> 
> Sea $T : V \to W$ una transformación lineal entre espacios vectoriales sobre $\mathbb{F}$. Entonces se cumple que:
> 
> 1. $T(\mathbf{0}_V) = \mathbf{0}_W$.
> 
> 2. $\operatorname{Im}(T)$ es un subespacio vectorial de $W$ ($\operatorname{Im}(T) \le W$).
> 
> 3. $\ker(T)$ es un subespacio vectorial de $V$ ($\ker(T) \le V$).
> 
> 4. $T$ es **inyectiva** (uno a uno) si y solo si su núcleo contiene únicamente al vector nulo:
> 
> $$T \text{ es inyectiva} \iff \ker(T) = \{\mathbf{0}_V\}$$

Imagina que $T : V \to W$ es una máquina procesadora que recibe un vector $x$ de entrada y entrega un vector transformado $y = T(x)$ de salida. Para evaluar qué tan bien trabaja esta máquina, nos hacemos dos preguntas opuestas:

- **¿Qué puede fabricar la máquina? $\to$ La Imagen ($\operatorname{Im}(T)$):** Si introducimos absolutamente todos los vectores posibles de $V$ en la máquina y guardamos todas las salidas obtenidas en $W$, esa colección completa de resultados es la imagen (también llamada alcance o rango). A veces la máquina logra cubrir todo el espacio $W$, y otras veces solo logra producir una parte (por ejemplo, una prensa que aplasta objetos tridimensionales sobre una mesa plana tiene como imagen únicamente ese plano). En matrices, como $Ax$ es una combinación lineal de las columnas de $A$, la imagen es todo lo que puede construirse mezclando sus columnas.

- **¿Qué destruye o aniquila la máquina? $\to$ El Núcleo o Kernel ($\ker(T)$):** Toda máquina lineal convierte el vector cero de entrada en el vector cero de salida. Sin embargo, muchas máquinas también toman vectores distintos de cero y los aplastan hasta convertirlos en cero. La lista completa de todas las entradas de $V$ que terminan convertidas en $\mathbf{0}_W$ es el núcleo.

- **¿Qué significa que sea inyectiva ($\ker(T) = \{\mathbf{0}_V\}$)?** Significa que la máquina no pierde información ni tiene «puntos ciegos». Si dos entradas diferentes $x \neq y$ produjeran exactamente la misma salida $T(x) = T(y)$, entonces al restarlas obtendríamos un vector no nulo $x - y \neq \mathbf{0}_V$ que la máquina aniquila ($T(x - y) = \mathbf{0}_W$), entrando en el núcleo. Por lo tanto, exigir que el núcleo solo contenga al vector cero garantiza que ninguna entrada distinta colapse sobre otra y que podamos reconstruir la entrada a partir de la salida sin ambigüedad.

Veamos tres ejemplos prácticos paso a paso para aterrizar estos conceptos:

### 4.2.1. Proyección que aplasta el espacio 3D contra el suelo

Consideremos $T : \mathbb{R}^3 \to \mathbb{R}^3$ definida por $T(x_1, x_2, x_3)^T = (x_1, x_2, 0)^T$, que borra la tercera coordenada (la altura). Sin importar qué números introduzcamos, la salida siempre tiene un $0$ en la tercera fila, por lo que jamás produciremos un vector como $(2, 5, 9)^T$: la imagen es únicamente el plano horizontal $xy$ ($\{(x_1, x_2, 0)^T : x_1, x_2 \in \mathbb{R}\}$). Por otro lado, ¿qué vectores producen la salida $(0, 0, 0)^T$? Aquellos donde $x_1 = 0$ y $x_2 = 0$, mientras que $x_3$ puede valer cualquier número real porque la máquina igual lo borra: el núcleo es todo el eje vertical $z$ ($\{(0, 0, x_3)^T : x_3 \in \mathbb{R}\}$). Como el núcleo tiene infinitos vectores distintos de cero, $T$ no es inyectiva.

### 4.2.2. Una matriz numérica concreta

Sea $T(x) = Ax$ con $A = \begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix}$. La segunda columna $\binom{2}{4}$ es exactamente el doble de la primera $\binom{1}{2}$, así que no aporta una dirección nueva: la imagen es la recta

$$\operatorname{Im}(A) = \left\{ t \begin{pmatrix} 1 \\ 2 \end{pmatrix} : t \in \mathbb{R} \right\}$$

Para hallar el núcleo, resolvemos $Ax = \mathbf{0}$, lo que da $x_1 + 2x_2 = 0 \implies x_1 = -2x_2$; fijando $t = x_2$, el núcleo es la recta:

$$\ker(A) = \left\{ t \begin{pmatrix} -2 \\ 1 \end{pmatrix} : t \in \mathbb{R} \right\}$$

### 4.2.3. El operador Derivada en polinomios

En el espacio $\mathbb{P}_2$ de polinomios $p(x) = a + bx + cx^2$, sea $D(p) = p'(x) = b + 2cx$. El núcleo de la derivada son todos los polinomios cuya derivada es cero ($b + 2cx = 0$), es decir, todos los polinomios constantes $p(x) = a$. La imagen es el conjunto de todos los polinomios de grado $\le 1$ ($\mathbb{P}_1$), pues al derivar una cuadrática siempre obtenemos una recta.

## 4.3. Demostraciones de Imagen, Núcleo e Inyectividad

Desarrollamos las demostraciones completas para el Teorema 3:

### 4.3.1. Demostración de que $T(\mathbf{0}_V) = \mathbf{0}_W$

Tomemos cualquier vector $x \in V$. Por el axioma del opuesto aditivo en $V$, escribimos $\mathbf{0}_V = x + (-1)x$. Aplicando $T$ y utilizando su linealidad:

$$T(\mathbf{0}_V) = T(x + (-1)x) = T(x) + (-1)T(x) = T(x) - T(x) = \mathbf{0}_W$$

### 4.3.2. Demostración de que $\operatorname{Im}(T)$ es un subespacio de $W$

- **No vacío:** Por el resultado anterior, $\mathbf{0}_W = T(\mathbf{0}_V)$ con $\mathbf{0}_V \in V$, luego $\mathbf{0}_W \in \operatorname{Im}(T)$ y $\operatorname{Im}(T) \neq \emptyset$.

- **Cerradura lineal:** Sean $y_1, y_2 \in \operatorname{Im}(T)$ y $\alpha \in \mathbb{F}$. Por definición de imagen, existen vectores $x_1, x_2 \in V$ tales que $y_1 = T(x_1)$ e $y_2 = T(x_2)$. Usando la linealidad de $T$:

$$y_1 + \alpha y_2 = T(x_1) + \alpha T(x_2) = T(x_1 + \alpha x_2)$$

Como $x_1 + \alpha x_2$ pertenece al espacio vectorial $V$, su imagen $T(x_1 + \alpha x_2)$ pertenece a $\operatorname{Im}(T)$, demostrando que $\operatorname{Im}(T) \le W$.

### 4.3.3. Demostración de que $\ker(T)$ es un subespacio de $V$

- **No vacío:** Dado que $T(\mathbf{0}_V) = \mathbf{0}_W$, se cumple $\mathbf{0}_V \in \ker(T)$, luego $\ker(T) \neq \emptyset$.

- **Cerradura lineal:** Sean $x_1, x_2 \in \ker(T)$ (lo que significa $T(x_1) = \mathbf{0}_W$ y $T(x_2) = \mathbf{0}_W$) y sea $\alpha \in \mathbb{F}$. Evaluamos $T(x_1 + \alpha x_2)$:

$$T(x_1 + \alpha x_2) = T(x_1) + \alpha T(x_2) = \mathbf{0}_W + \alpha \mathbf{0}_W = \mathbf{0}_W$$

Por tanto, $x_1 + \alpha x_2 \in \ker(T)$, demostrando que $\ker(T) \le V$.

### 4.3.4. Caracterización de inyectividad ($T$ inyectiva $\iff \ker(T) = \{\mathbf{0}_V\}$)

- **($\implies$) Si $T$ es inyectiva, entonces $\ker(T) = \{\mathbf{0}_V\}$:** Sabemos que $\mathbf{0}_V \in \ker(T)$. Sea $x \in \ker(T)$ cualquier vector del núcleo; entonces $T(x) = \mathbf{0}_W = T(\mathbf{0}_V)$. Al ser $T$ inyectiva, iguales salidas obligan a iguales entradas, por lo que $x = \mathbf{0}_V$.

- **($\Longleftarrow$) Si $\ker(T) = \{\mathbf{0}_V\}$, entonces $T$ es inyectiva:** Supongamos que $T(x) = T(y)$ para dos vectores $x, y \in V$. Restando y aplicando la linealidad de $T$:

$$T(x) - T(y) = \mathbf{0}_W \implies T(x - y) = \mathbf{0}_W \implies x - y \in \ker(T)$$

Como por hipótesis $\ker(T) = \{\mathbf{0}_V\}$, necesariamente $x - y = \mathbf{0}_V$, es decir, $x = y$, probando que $T$ es inyectiva.

## 4.4. Teorema de la Dimensión (Rango–Nulidad) y Rango de la Traspuesta

Dado que tanto $\operatorname{Im}(T)$ como $\ker(T)$ son subespacios vectoriales, ambos poseen una dimensión bien definida que recibe un nombre propio. Separamos las definiciones de estos números del teorema que los vincula.

> [!QUOTE] **Definición 13:** Rango y Nulidad
> 
> Sea $T : V \to W$ una transformación lineal con $\dim(V) = n < \infty$:
> 
> 1. El **rango** de $T$ es la dimensión de su imagen: $\operatorname{rango}(T) = \dim(\operatorname{Im}(T))$. Para una matriz $A \in \mathbb{F}^{m \times n}$, $\operatorname{rango}(A)$ es el número máximo de columnas linealmente independientes de $A$.
> 
> 2. La **nulidad** de $T$ es la dimensión de su núcleo: $\operatorname{nul}(T) = \dim(\ker(T))$. Para una matriz $A \in \mathbb{F}^{m \times n}$, $\operatorname{nul}(A)$ coincide con el número de variables libres del sistema homogéneo $Ax = \mathbf{0}$.

> [!QUOTE] **Teorema 4:** Teorema de la Dimensión (Rango–Nulidad) e Invariancia por Transposición
> 
> Sea $T : V \to W$ una transformación lineal donde el espacio de partida $V$ tiene dimensión finita $n = \dim(V)$:
> 
> 3. **Teorema de Rango–Nulidad:** La suma del rango y la nulidad iguala exactamente la dimensión del espacio de partida:
> 
> $$\operatorname{rango}(T) + \operatorname{nul}(T) = \dim(V) = n$$
> 
> En términos de una matriz $A \in \mathbb{F}^{m \times n}$ (con $n$ columnas), la identidad adopta la forma:
> 
> $$\operatorname{rango}(A) + \operatorname{nul}(A) = n$$
> 
> 3. **Invariancia del rango bajo transposición:** Para toda matriz $A \in \mathbb{F}^{m \times n}$, el número máximo de columnas linealmente independientes coincide siempre con el número máximo de filas linealmente independientes:
> 
> $$\operatorname{rango}(A) = \operatorname{rango}(A^T) \le \min(m, n)$$

Mientras que la imagen y el núcleo son conjuntos (subespacios de vectores), el rango y la nulidad son números enteros que miden el «tamaño» o número de dimensiones de cada conjunto:

- El **rango** mide cuántas dimensiones independientes de información logran sobrevivir tras pasar por la transformación.

- La **nulidad** mide cuántas dimensiones independientes son aplastadas hacia el cero.

Para entender por qué siempre suman exactamente $n$, imagine una fábrica que recibe $n$ ingredientes distintos (las $n$ dimensiones de entrada). Al procesarlos, cada ingrediente tiene solo dos destinos posibles: o bien se transforma en un producto útil que sale al mercado (rango), o bien se convierte en desperdicio que va a la basura (nulidad). No existe un tercer destino. Por tanto, las dimensiones que salen más las dimensiones que se pierden deben sumar exactamente el total de dimensiones con las que empezamos ($n$).

En la práctica computacional, cuando aplicamos eliminación gaussiana sobre una matriz $A \in \mathbb{F}^{m \times n}$ para llevarla a forma escalonada: el número de pivotes no nulos entrega directamente $\operatorname{rango}(A)$, y las $n - \operatorname{rango}(A)$ columnas sin pivote corresponden a las variables libres de $Ax = \mathbf{0}$, cuya cantidad es $\operatorname{nul}(A)$.

Veamos dos ejemplos prácticos paso a paso:

1. **Matriz rectangular $3 \times 4$:** Consideremos la matriz $A \in \mathbb{R}^{3 \times 4}$ (tiene $m = 3$ filas y $n = 4$ columnas, por lo que transforma vectores de $\mathbb{R}^4$ en $\mathbb{R}^3$):

$$A = \begin{pmatrix} 1 & 2 & 0 & 3 \\ 0 & 0 & 1 & 4 \\ 0 & 0 & 0 & 0 \end{pmatrix}$$

Observamos sus columnas: la columna $1$ tiene pivote en la fila $1$ y la columna $3$ tiene pivote en la fila $2$, mientras que la columna $2$ es el doble de la primera ($c_2 = 2c_1$) y la columna $4$ es combinación de ambas ($c_4 = 3c_1 + 4c_3$). Solo hay $2$ columnas independientes, así que $\operatorname{rango}(A) = 2$. Al resolver $Ax = \mathbf{0}$, obtenemos $x_1 = -2x_2 - 3x_4$ y $x_3 = -4x_4$, quedando $2$ variables libres ($x_2$ y $x_4$), por lo que $\operatorname{nul}(A) = 2$. Verificamos el teorema: $\operatorname{rango}(A) + \operatorname{nul}(A) = 2 + 2 = 4 = n$.

2. **Operador derivada en $\mathbb{P}_3$:** Sea $D : \mathbb{P}_3 \to \mathbb{P}_2$ dada por $D(a + bx + cx^2 + dx^3) = b + 2cx + 3dx^2$. El espacio de partida $\mathbb{P}_3$ tiene dimensión $4$ (base $\{1, x, x^2, x^3\}$). El núcleo son las constantes (base $\{1\}$, luego $\operatorname{nul}(D) = 1$) y la imagen son los polinomios cuadráticos $\mathbb{P}_2$ (base $\{1, x, x^2\}$, luego $\operatorname{rango}(D) = 3$). Se cumple $3 + 1 = 4 = \dim(\mathbb{P}_3)$.

# 5. Existencia y Unicidad de Soluciones de $Ax = b$

Toda la teoría anterior converge en el problema central del álgebra lineal computacional: dada una matriz $A \in \mathbb{F}^{m \times n}$ y un vector de datos $b \in \mathbb{F}^m$, determinar si existe al menos un vector $x \in \mathbb{F}^n$ tal que $Ax = b$ (existencia o consistencia) y, en caso afirmativo, precisar si dicha solución es única o si existen infinitas soluciones.

## 5.1. Criterio de Consistencia y Estructura Afín del Conjunto Solución

Recordando que $Ax = \sum_{j=1}^n x_j a_j$ representa una combinación lineal de las columnas de $A$, la ecuación $Ax = b$ tiene solución si y solo si el vector $b$ pertenece al espacio generado por las columnas de $A$, es decir, $b \in \operatorname{Im}(A)$. Para verificar esta pertenencia sin resolver el sistema completo, se construye la matriz ampliada $[A \mid b] \in \mathbb{F}^{m \times (n+1)}$ adosando el vector $b$ como columna adicional a la derecha de $A$.

> [!QUOTE] **Teorema 5:** Existencia, Unicidad y Estructura Afín de las Soluciones de $Ax = b$
> 
> Sea $A \in \mathbb{F}^{m \times n}$ y sea $b \in \mathbb{F}^m$:
> 
> 1. **Criterio de Rouché–Frobenius (Consistencia):** El sistema $Ax = b$ es **consistente** (posee al menos una solución $x_p \in \mathbb{F}^n$) si y solo si:
> 
> $$b \in \operatorname{Im}(A) \iff \operatorname{rango}([A \mid b]) = \operatorname{rango}(A)$$
> 
> 1. **Estructura general del conjunto solución ($\mathcal{S}$):** Si el sistema es consistente y $x_p$ es una **solución particular** ($Ax_p = b$), entonces el conjunto completo de soluciones es la **traslación afín** del núcleo de $A$ mediante $x_p$:
> 
> $$\mathcal{S} = x_p + \ker(A) = \{ x_p + z : z \in \ker(A) \}$$
> 
> 1. **Unicidad vs. Multiplicidad:** Suponiendo consistencia, la solución $x_p$ es **única** si y solo si $\ker(A) = \{\mathbf{0}\}$ (es decir, $\operatorname{nul}(A) = 0 \iff \operatorname{rango}(A) = n$, columnas de $A$ linealmente independientes). Si $\operatorname{rango}(A) < n$ (sobre $\mathbb{R}$ o $\mathbb{C}$), el sistema posee **infinitas soluciones** que forman una variedad afín de dimensión $k = \operatorname{nul}(A) = n - \operatorname{rango}(A) \ge 1$.

Al añadir la columna $b$ a la matriz $A$, el rango solo puede mantenerse igual o aumentar en una unidad. Si $b$ ya vivía dentro del espacio generado por las columnas de $A$, añadirlo aporta un ingrediente redundante y el rango no cambia ($\operatorname{rango}([A \mid b]) = \operatorname{rango}(A)$), garantizando que existe una receta $x_p$ para fabricar $b$. Si $b$ vivía fuera del alcance de $A$, añadirlo introduce una dirección nueva, el rango sube en $1$ y el sistema es imposible (inconsistente).

Por su parte, el núcleo $\ker(A)$ actúa como el conjunto de «movimientos invisibles» $z$ que puedes sumar a tu respuesta particular $x_p$ sin alterar el resultado final, porque $A(x_p + z) = Ax_p + Az = b + \mathbf{0} = b$. Si $\operatorname{nul}(A) = 0$, el único vector invisible es el cero y la solución es única; si $\operatorname{nul}(A) > 0$, tienes variables libres que permiten sumar cualquier múltiplo de los vectores del núcleo y generar infinitas soluciones.

Para demostrar la estructura afín $\mathcal{S} = x_p + \ker(A)$ probamos la igualdad de conjuntos por doble inclusión suponiendo que existe una solución particular $x_p$ tal que $Ax_p = b$:

- **($\supseteq$) Todo vector de la forma $x = x_p + z$ con $z \in \ker(A)$ es solución:** Aplicando $A$ sobre $x$ y usando linealidad junto con la definición de núcleo ($Az = \mathbf{0}$):

$$Ax = A(x_p + z) = Ax_p + Az = b + \mathbf{0} = b$$

Luego $x \in \mathcal{S}$.

- **($\subseteq$) Toda solución $x \in \mathcal{S}$ tiene la forma $x_p + z$ con $z \in \ker(A)$:** Si $Ax = b$ y sabemos que $Ax_p = b$, restamos ambas ecuaciones:

$$Ax - Ax_p = b - b \implies A(x - x_p) = \mathbf{0}$$

Esto implica que el vector diferencia $z = x - x_p$ pertenece a $\ker(A)$. Despejando $x$, resulta $x = x_p + z$ con $z \in \ker(A)$.

Geométricamente, $\ker(A)$ es un subespacio lineal que pasa por el origen, y sumar $x_p$ simplemente lo traslada paralelamente en $\mathbb{F}^n$ para que pase por $x_p$. Por ello, sobre $\mathbb{R}$ o $\mathbb{C}$, un sistema lineal jamás puede tener exactamente dos o tres soluciones: o tiene $0$, o tiene $1$, o tiene infinitas.

| Régimen del Sistema $Ax = b$ ($A \in \mathbb{F}^{m\times n}$) | Condición de Consistencia (Existencia) | Condición de Unicidad ($\operatorname{nul}(A) = n - \operatorname{rango}(A)$) | Estructura Geométrica del Conjunto Solución |
| --- | --- | --- | --- |
| **Inconsistente** | $\operatorname{rango}([A \mid b]) > \operatorname{rango}(A)$ | No aplica ($b \notin \operatorname{Im}(A)$). | Conjunto vacío $\emptyset$ (no existe $x_p$). |
| **Determinado (Solución única)** | $\operatorname{rango}([A \mid b]) = \operatorname{rango}(A)$ | $\operatorname{rango}(A) = n \implies \operatorname{nul}(A) = 0$. | Punto único $\{x_p\}$ ($\ker(A) = \{\mathbf{0}\}$). |
| **Indeterminado (Infinitas soluciones)** | $\operatorname{rango}([A \mid b]) = \operatorname{rango}(A)$ | $\operatorname{rango}(A) < n \implies \operatorname{nul}(A) = k \ge 1$. | Variedad afín $x_p + \ker(A)$ de dimensión $k$. |

## 5.2. Análisis de Sistemas Rectangulares y Refutación de Heurísticas Falsas

El Teorema de Rango–Nulidad funciona como un filtro implacable al analizar sistemas donde el número de ecuaciones $m$ difiere del número de incógnitas $n$:

- **Matrices «anchas» ($m < n$, más incógnitas que ecuaciones):** Como $\operatorname{rango}(A) = \operatorname{rango}(A^T) \le m < n$, se cumple que $\operatorname{nul}(A) = n - \operatorname{rango}(A) \ge n - m > 0$. Siempre sobra al menos una variable libre, por lo que es matemáticamente imposible tener solución única. Sin embargo, es falso afirmar que siempre existan infinitas soluciones: si las ecuaciones se contradicen, el sistema es inconsistente y tiene cero soluciones.

- **Matrices «altas» ($m > n$, más ecuaciones que incógnitas):** Aquí el rango está acotado por el número de columnas ($\operatorname{rango}(A) \le n$). Si las $n$ columnas son linealmente independientes ($\operatorname{rango}(A) = n$, rango completo por columnas), entonces $\operatorname{nul}(A) = 0$: lo más habitual en problemas sobredeterminados con datos reales es que el sistema no tenga solución exacta, pero si llega a ser consistente, su solución es **única**.

A continuación refutamos mediante tres contraejemplos directos de clase las afirmaciones erróneas habituales sobre sistemas rectangulares:

1. **Sistema con $m < n$ sin ninguna solución:**

$$\begin{pmatrix} 1 & 2 & 3 \\ 0 & 0 & 0 \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \\ x_3 \end{pmatrix} = \begin{pmatrix} 6 \\ 1 \end{pmatrix}$$

Aunque hay más incógnitas que ecuaciones ($n = 3 > m = 2$), $\operatorname{rango}(A) = 1$ mientras que $\operatorname{rango}([A \mid b]) = 2$ (la segunda fila exige $0 = 1$), por lo que el conjunto solución es $\emptyset$.

2. **Sistema con $m > n$ con solución única:**

$$\begin{pmatrix} 1 & 0 \\ 0 & 1 \\ 0 & 0 \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \end{pmatrix} = \begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix}$$

La tercera ecuación ($0 = 0$) es redundante. Como $\operatorname{rango}([A \mid b]) = \operatorname{rango}(A) = 2 = n$, el sistema es consistente con $\operatorname{nul}(A) = 0$ y posee la solución única $x_p = (1, 1)^T$.

3. **Sistema con $m > n$ con infinitas soluciones:**

$$\begin{pmatrix} 1 & 2 \\ 2 & 4 \\ 4 & 8 \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \end{pmatrix} = \begin{pmatrix} 3 \\ 6 \\ 12 \end{pmatrix}$$

Las filas segunda y tercera son múltiplos exactos de la primera. Tanto $\operatorname{rango}(A)$ como $\operatorname{rango}([A \mid b])$ valen $1 < n = 2$, arrojando $\operatorname{nul}(A) = 1$ y una recta afín de infinitas soluciones: $x = (3, 0)^T + \alpha (-2, 1)^T$ ($\alpha \in \mathbb{R}$).

## 5.3. Matrices Cuadradas No Singulares e Invertibilidad

Cuando la matriz del sistema es cuadrada ($m = n$), el Teorema de Rango–Nulidad impone un comportamiento de «todo o nada» que vincula la invertibilidad con el rango y el núcleo. Separamos la definición formal del teorema de equivalencias.

> [!QUOTE] **Definición 14:** Matriz No Singular e Inversa Matricial
> 
> Sea $A \in \mathbb{F}^{n \times n}$ una matriz cuadrada:
> 
> 1. $A$ es **no singular** si sus $n$ columnas son linealmente independientes ($\operatorname{rango}(A) = n$); en caso contrario, se denomina **singular**.
> 
> 2. $A$ es **invertible** si existe una matriz $A^{-1} \in \mathbb{F}^{n \times n}$ (llamada **inversa** de $A$) tal que:
> 
> $$A A^{-1} = A^{-1} A = I_n$$

> [!QUOTE] **Teorema 6:** Equivalencias de Invertibilidad en Matrices Cuadradas
> 
> Para toda matriz cuadrada $A \in \mathbb{F}^{n \times n}$, las siguientes proposiciones son equivalentes:
> 
> 3. **(a)** $A$ es invertible (no singular).
> 
> 4. **(b)** $\ker(A) = \{\mathbf{0}\}$ (es decir, $\operatorname{nul}(A) = 0$, o el sistema homogéneo $Ax = \mathbf{0}$ tiene únicamente la solución trivial $x = \mathbf{0}$).
> 
> 5. **(c)** $\operatorname{rango}(A) = \operatorname{rango}(A^T) = n$ (sus filas y columnas son linealmente independientes y forman una base de $\mathbb{F}^n$).
> 
> 6. **(d)** La transformación lineal $T(x) = Ax$ es biyectiva, por lo que para todo $b \in \mathbb{F}^n$ el sistema $Ax = b$ tiene **solución única** ($x = A^{-1}b$).

En una matriz cuadrada basta verificar una sola de estas cuatro propiedades buenas para que todas las demás ocurran automáticamente: si el núcleo es trivial, las columnas cubren todo $\mathbb{F}^n$ y cualquier sistema $Ax = b$ tiene una única solución. Por el contrario, si $\operatorname{nul}(A) > 0$, la matriz es singular y el sistema $Ax = b$ tendrá cero soluciones (si $b \notin \operatorname{Im}(A)$) o infinitas soluciones (si $b \in \operatorname{Im}(A)$).

Adicionalmente, si $A, B \in \mathbb{F}^{n \times n}$ son invertibles, se cumplen las identidades $(AB)^{-1} = B^{-1} A^{-1}$ y $(A^{-1})^T = (A^T)^{-1}$. Desde el punto de vista constructivo, la columna $x_i$ de la matriz inversa $X = A^{-1} = \begin{pmatrix} x_1 & x_2 & \cdots & x_n \end{pmatrix}$ satisface $AX = I_n$, lo que equivale a resolver $n$ sistemas lineales $A x_i = e_i$ ($i = 1, \dots, n$). En el cálculo numérico, sin embargo, formar explícitamente $A^{-1}$ resulta costoso y propenso a errores de redondeo; para resolver $Ax = b$ con un único vector $b$, siempre se factoriza $A$ (por ejemplo mediante $PA = LU$ o $A = QR$) y se resuelve directamente sin invertir la matriz.

# 6. Ejercicios Prácticos  Resueltos

## 6.1. Demostración Circular de Equivalencias de Matrices No Singulares

> [!EXAMPLE] **Ejemplo 1:** Equivalencias de Invertibilidad y Construcción Explícita de $A^{-1}$
> 
> Sea $A \in \mathbb{R}^{n \times n}$ una matriz cuadrada. Demuestre mediante una cadena circular de implicaciones $(a) \implies (b) \implies (c) \implies (d) \implies (a)$ que las siguientes afirmaciones son equivalentes:
> 
> - **(a)** $A$ es invertible (existe $A^{-1} \in \mathbb{R}^{n \times n}$ tal que $A A^{-1} = A^{-1} A = I_n$).
> 
> - **(b)** El núcleo de $A$ es trivial: $\ker(A) = \{\mathbf{0}\}$.
> 
> - **(c)** El rango de $A$ es completo: $\operatorname{rango}(A) = n$ (las columnas de $A$ forman una base de $\mathbb{R}^n$).
> 
> - **(d)** La transformación lineal $T: \mathbb{R}^n \to \mathbb{R}^n$ definida por $T(x) = Ax$ es biyectiva (para todo $b \in \mathbb{R}^n$, existe un único $x \in \mathbb{R}^n$ tal que $Ax = b$).
> 
> Incluya en el paso $(d) \implies (a)$ la construcción explícita de la matriz inversa $A^{-1}$ a partir de los vectores canónicos $e_i$.

El propósito de este ejercicio es dominar la técnica de demostración circular empleada en las evaluaciones de la cátedra para probar equivalencias múltiples sin duplicar esfuerzo lógico. Al encadenar cuatro implicaciones cerradas en ciclo, cada proposición queda conectada con todas las demás, integrando además la construcción matricial de la inversa por columnas.

1. **Implicación $(a) \implies (b)$ ($A$ invertible $\implies \ker(A) = \{\mathbf{0}\}$):**

Sabemos que $\mathbf{0} \in \ker(A)$ porque $A\mathbf{0} = \mathbf{0}$. Tomemos cualquier vector $x \in \ker(A)$, lo que significa por definición que $Ax = \mathbf{0}$. Como por hipótesis $(a)$ existe $A^{-1}$, multiplicamos ambos lados por la izquierda por $A^{-1}$:

$$A^{-1}(Ax) = A^{-1}\mathbf{0} \implies (A^{-1}A)x = \mathbf{0} \implies I_n x = \mathbf{0} \implies x = \mathbf{0}$$

En consecuencia, el único elemento en el núcleo es el vector nulo, por lo que $\ker(A) = \{\mathbf{0}\}$.

2. **Implicación $(b) \implies (c)$ ($\ker(A) = \{\mathbf{0}\} \implies \operatorname{rango}(A) = n$):**

Dado que $\ker(A) = \{\mathbf{0}\}$, la dimensión del núcleo es $\operatorname{nul}(A) = \dim(\ker(A)) = 0$. Aplicamos el Teorema de Rango–Nulidad a la transformación $T: \mathbb{R}^n \to \mathbb{R}^n$ dada por $T(x) = Ax$ (donde $\dim(\mathbb{R}^n) = n$):

$$\operatorname{rango}(A) + \operatorname{nul}(A) = n \implies \operatorname{rango}(A) + 0 = n \implies \operatorname{rango}(A) = n$$

Como $\operatorname{rango}(A) = \dim(\operatorname{Im}(A)) = n$ y $\operatorname{Im}(A) \le \mathbb{R}^n$, se concluye que $\operatorname{Im}(A) = \mathbb{R}^n$ y las $n$ columnas de $A$ forman una base de $\mathbb{R}^n$.

3. **Implicación $(c) \implies (d)$ ($\operatorname{rango}(A) = n \implies T(x) = Ax$ biyectiva):**

Verificamos simultáneamente la sobreyectividad y la inyectividad de $T$:

- **Sobreyectividad:** Como $\operatorname{rango}(A) = \dim(\operatorname{Im}(T)) = n = \dim(\mathbb{R}^n)$, el subespacio imagen coincide con todo el espacio de llegada: $\operatorname{Im}(T) = \mathbb{R}^n$. Por tanto, para todo $b \in \mathbb{R}^n$ existe al menos un $x \in \mathbb{R}^n$ con $Ax = b$.

- **Inyectividad:** Por el Teorema de Rango–Nulidad, $\operatorname{nul}(A) = n - \operatorname{rango}(A) = n - n = 0$, lo que implica $\ker(T) = \{\mathbf{0}\}$. Si $T(x) = T(y)$, entonces $T(x - y) = \mathbf{0} \implies x - y \in \ker(T) \implies x - y = \mathbf{0} \implies x = y$.

Al ser inyectiva y sobreyectiva, $T$ es biyectiva y todo sistema $Ax = b$ tiene solución única.

4. **Implicación $(d) \implies (a)$ ($T(x) = Ax$ biyectiva $\implies A$ invertible):**

Consideremos los $n$ vectores de la base canónica $e_1, e_2, \dots, e_n \in \mathbb{R}^n$. Por la hipótesis $(d)$, para cada índice $i \in \{1, \dots, n\}$ existe un único vector columna $x_i \in \mathbb{R}^n$ tal que:

$$Ax_i = e_i$$

Construimos la matriz cuadrada $X \in \mathbb{R}^{n \times n}$ colocando estos vectores solución como columnas: $X = \begin{pmatrix} x_1 & x_2 & \cdots & x_n \end{pmatrix}$. Empleando la multiplicación matriz-matriz por columnas:

$$AX = A \begin{pmatrix} x_1 & x_2 & \cdots & x_n \end{pmatrix} = \begin{pmatrix} Ax_1 & Ax_2 & \cdots & Ax_n \end{pmatrix} = \begin{pmatrix} e_1 & e_2 & \cdots & e_n \end{pmatrix} = I_n$$

Resta verificar que $XA = I_n$. Para cualquier vector $v \in \mathbb{R}^n$, multiplicamos $A(XAv)$ usando la asociatividad matricial y la identidad $AX = I_n$:

$$A(XAv) = (AX)(Av) = I_n (Av) = Av$$

Como por hipótesis $(d)$ la aplicación $z \mapsto Az$ es inyectiva, la igualdad $A(XAv) = Av$ obliga a que $XAv = v$ para todo $v \in \mathbb{R}^n$. En particular, tomando $v = e_j$ para cada $j = 1, \dots, n$, se obtiene $(XA)e_j = e_j$, por lo que $XA = I_n$. Concluimos que $X = A^{-1}$ y $A$ es invertible.

## 6.2. Diagnóstico de Sistemas Rectangulares y Verificación de Subespacios y Linealidad

> [!EXAMPLE] **Ejemplo 2:** Clasificación de Sistemas Rectangulares y Operador Conmutador
> 
> 1. Analice la existencia, unicidad y dimensión geométrica del conjunto solución de los siguientes dos sistemas lineales rectangulares:
> 
> - **Sistema I ($m < n$):** $\begin{pmatrix} 1 & -1 & 2 \\ 2 & -2 & 4 \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \\ x_3 \end{pmatrix} = \begin{pmatrix} 3 \\ 6 \end{pmatrix}$.
> 
> - **Sistema II ($m > n$):** $\begin{pmatrix} 1 & 2 \\ 3 & 5 \\ 2 & 3 \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \end{pmatrix} = \begin{pmatrix} 1 \\ 4 \\ 1 \end{pmatrix}$.
> 
> 2. Sea $V = \mathbb{R}^{n \times n}$ y sea $A \in \mathbb{R}^{n \times n}$ una matriz fija. Demuestre que el operador conmutador $T : \mathbb{R}^{n \times n} \to \mathbb{R}^{n \times n}$ definido por $T(X) = AX - XA$ es una transformación lineal, y caracterice su núcleo $\ker(T)$.

Este caso de estudio integra el análisis de rango en sistemas rectangulares mediante reducción gaussiana con la verificación formal de linealidad sobre espacios abstractos de matrices. En la primera parte comparamos los pivotes de la matriz de coeficientes con los de la matriz ampliada; en la segunda aplicamos directamente la definición de transformación lineal sobre elementos matriciales.

1. **Diagnóstico del Sistema I ($2 \times 3$, régimen $m < n$):**

Formamos la matriz ampliada $[A \mid b]$ y aplicamos la operación elemental de fila $F_2 \leftarrow F_2 - 2F_1$:

$$[A \mid b] = \left(\begin{array}{ccc|c} 1 & -1 & 2 & 3 \\ 2 & -2 & 4 & 6 \end{array}\right) \sim \left(\begin{array}{ccc|c} 1 & -1 & 2 & 3 \\ 0 & 0 & 0 & 0 \end{array}\right)$$


- **Existencia:** Observamos $1$ pivote en $A$ y $1$ pivote en $[A \mid b]$, luego $\operatorname{rango}([A \mid b]) = \operatorname{rango}(A) = 1$. El sistema es consistente.

* **Unicidad y dimensión:** Como $n = 3$ columnas, el Teorema de Rango–Nulidad arroja $\operatorname{nul}(A) = 3 - 1 = 2$. El sistema es indeterminado con infinitas soluciones que forman un plano afín de dimensión $2$ en $\mathbb{R}^3$. Fijando $x_2 = s$ y $x_3 = t$ como parámetros libres, $x_1 = 3 + s - 2t$, por lo que la solución general es:

$$x = \begin{pmatrix} 3 \\ 0 \\ 0 \end{pmatrix} + s \begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix} + t \begin{pmatrix} -2 \\ 0 \\ 1 \end{pmatrix}, \qquad s, t \in \mathbb{R}$$

2. **Diagnóstico del Sistema II ($3 \times 2$, régimen $m > n$):**

Reducimos la matriz ampliada $[A \mid b]$ mediante $F_2 \leftarrow F_2 - 3F_1$ y $F_3 \leftarrow F_3 - 2F_1$, seguido de $F_3 \leftarrow F_3 - F_2$:

$$[A \mid b] = \left(\begin{array}{cc|c} 1 & 2 & 1 \\ 3 & 5 & 4 \\ 2 & 3 & 1 \end{array}\right) \sim \left(\begin{array}{cc|c} 1 & 2 & 1 \\ 0 & -1 & 1 \\ 0 & -1 & -1 \end{array}\right) \sim \left(\begin{array}{cc|c} 1 & 2 & 1 \\ 0 & -1 & 1 \\ 0 & 0 & -2 \end{array}\right)$$

* **Existencia:** La matriz de coeficientes $A$ tiene $2$ pivotes ($\operatorname{rango}(A) = 2$), pero la matriz ampliada $[A \mid b]$ presenta un tercer pivote en la última fila ($\operatorname{rango}([A \mid b]) = 3$, exigiendo $0 = -2$). Dado que $\operatorname{rango}([A \mid b]) > \operatorname{rango}(A)$, el sistema es inconsistente y su conjunto solución es $\emptyset$ (dimensión no aplicable).

3. **Verificación de linealidad de $T(X) = AX - XA$ y caracterización de $\ker(T)$:**

Sean $X, Y \in \mathbb{R}^{n \times n}$ dos matrices cualesquiera y sea $\alpha \in \mathbb{R}$ un escalar. Evaluamos $T(X + \alpha Y)$ aplicando la distributividad del producto matricial respecto a la suma y la asociatividad con escalares:

$$\begin{aligned}
T(X + \alpha Y) &= A(X + \alpha Y) - (X + \alpha Y)A \\
&= (AX + \alpha AY) - (XA + \alpha YA) \\
&= (AX - XA) + \alpha (AY - YA) \\
&= T(X) + \alpha T(Y)
\end{aligned}$$

Como se cumple $T(X + \alpha Y) = T(X) + \alpha T(Y)$ para todo $X, Y \in \mathbb{R}^{n \times n}$ y todo $\alpha \in \mathbb{R}$, el operador $T$ es una transformación lineal. Finalmente, su núcleo está constituido por todas las matrices cuadradas que anulan al operador:

$$\ker(T) = \{ X \in \mathbb{R}^{n \times n} : AX - XA = O \} = \{ X \in \mathbb{R}^{n \times n} : AX = XA \}$$
Es decir, $\ker(T)$ es el subespacio vectorial de todas las matrices de orden $n$ que conmutan con la matriz fija $A$ (que siempre incluye al menos a la matriz nula $O$, a la identidad $I_n$ y a todas las potencias de $A$).

---

> [!RESOURCES] REFERENCIAS
> - **Burden, Hernández L., Faires, J. D.** *Análisis numérico* (10.ª ed.). Cengage Learning.
> - **De Boor, C.** *A Practical Guide to Splines*. Springer-Verlag.
> - **Hildebrand, F. B.** *Introduction to Numerical Analysis*. Dover Publications.
> - **Powell, M. J. D.** *Approximation Theory and Methods*. Cambridge University Press.
> - **Schultz, M. H.** *Spline Analysis*. Prentice-Hall.