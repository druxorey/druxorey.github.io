---
created: 2026-12-03 23:30
title: Autovalores, Autovectores y Matrices Simétricas, Hermitianas y SPD
semester: 5
subject:
  - "[[CALCULO 0-0 Nota Informativa|Cálculo Científico]]"
unit: 2
status: done
---

<h1 id="main-title"  align="center"> Autovalores, Autovectores y Matrices Simétricas, Hermitianas y SPD </h1>

> [!TLDR] SÍNTESIS 
> Los **autovalores** y **autovectores** caracterizan las direcciones invariantes de una transformación lineal, permitiendo **desacoplar sistemas multidimensionales** complejos. Mientras que las **matrices simétricas y hermitianas** garantizan un espectro estrictamente real y bases ortonormales, las **matrices simétricas definidas positivas (SPD)** aseguran una convexidad geométrica fundamental que optimiza la resolución numérica en cálculo científico mediante **factorizaciones de Cholesky**.

Cuando una fuerza actúa sobre una estructura compleja, cada componente del sistema empuja y arrastra a sus vecinos de formas caóticas. Analizar el movimiento completo mirando todas las interacciones resulta abrumador. Sin embargo, todo sistema físico posee ciertos patrones de movimiento en los cuales cada pieza oscila en sincronía con las demás, conservando intacta la forma global de la deformación y cambiando únicamente su amplitud por un factor constante.

Identificar esas direcciones invariantes y sus frecuencias asociadas permite desacoplar sistemas multidimensionales en ecuaciones escalares independientes. No obstante, trasladar esta idea al cálculo científico plantea un obstáculo inmediato: los métodos algebraicos elementales basados en determinantes y raíces de polinomios colapsan numéricamente en cuanto aumenta la dimensión del problema, obligando a construir una teoría espectral apoyada en transformaciones unitarias y propiedades de simetría.

# 1. Autovalores, Autovectores y Polinomio Característico

Una matriz cuadrada $A \in \mathbb{F}^{n \times n}$ actúa como una transformación lineal $T(x) = Ax$ que toma un vector $x \in \mathbb{F}^n$ y, por lo general, modifica tanto su longitud como su orientación en el espacio. Para comprender la dinámica intrínseca de $A$, resulta fundamental aislar aquellos vectores no nulos cuya dirección permanece inalterada tras aplicar la transformación.

> [!QUOTE] **Definición 1:** Autovalor, Autovector y Espectro Matricial
> 
> Sea $A \in \mathbb{F}^{n \times n}$ una matriz cuadrada sobre el cuerpo $\mathbb{F}$. Un escalar $\lambda \in \mathbb{C}$ se denomina **autovalor** (o **valor propio**) de $A$ si existe un vector no nulo $x \in \mathbb{C}^n \setminus \{\mathbf{0}\}$, llamado **autovector** (o **vector propio**) asociado a $\lambda$, tal que:
> 
> $$Ax = \lambda x$$
> 
> El conjunto de todos los autovalores de $A$ constituye el **espectro** de la matriz y se denota mediante $\sigma(A) = \{ \lambda \in \mathbb{C} : \exists\, x \neq \mathbf{0} \text{ con } Ax = \lambda x \}$.

La ecuación $Ax = \lambda x$ identifica las «direcciones privilegiadas» de una matriz: al multiplicar $A$ por uno de sus autovectores $x$, el resultado no gira ni se desvía hacia otra región del espacio, sino que apunta exactamente sobre la misma recta que $x$. El autovalor $\lambda$ actúa como un factor de escala puro: si $\lambda > 1$, la matriz estira el vector; si $0 < \lambda < 1$, lo encoge; si $\lambda < 0$, invierte su sentido; y si $\lambda = 0$, lo colapsa al origen. Conviene notar que, aunque todas las entradas de $A$ sean números reales ($A \in \mathbb{R}^{n \times n}$), sus autovalores y autovectores pueden ser complejos, como ocurre con una matriz de rotación pura en el plano que no deja fija ninguna dirección real.

Para visualizar cómo operan los autovalores y autovectores en fenómenos tangibles, consideremos dos escenarios físicos y geométricos fundamentales:

- **Resonancia sísmica en edificios:** Al modelar un edificio de $n$ pisos como un sistema de masas acopladas por columnas elásticas, la matriz de rigidez $A$ relaciona los desplazamientos laterales de cada nivel con las fuerzas restauradoras. Los autovectores representan los modos normales de vibración (configuraciones en las que todos los pisos oscilan en fase conservando la misma silueta geométrica), mientras que los autovalores determinan los cuadrados de las frecuencias naturales de oscilación. Si la frecuencia de un movimiento sísmico coincide con una de estas frecuencias propias, el edificio entra en resonancia y las amplitudes crecen hasta el colapso estructural.

- **Ejes principales de hiperelipses en Análisis de Componentes Principales (PCA):** Al estudiar una nube multidimensional de mediciones experimentales (por ejemplo, altura, peso y presión arterial de miles de pacientes), la matriz de covarianza $A$ describe la dispersión conjunta de los datos, cuya distribución adopta la geometría de un hiperelipsoide. Los autovectores de $A$ señalan las direcciones ortogonales de los ejes principales de simetría de la elipse (las direcciones de máxima variabilidad de los datos), mientras que los autovalores miden la varianza proyectada a lo largo de cada eje.

## 1.1. Ecuación Característica, Traza y Determinante

Para hallar los pares $(\lambda, x)$ que satisfacen $Ax = \lambda x$ con $x \neq \mathbf{0}$, agrupamos todos los términos en el miembro izquierdo introduciendo la matriz identidad $I_n$:

$$Ax - \lambda I_n x = \mathbf{0} \iff (A - \lambda I_n)x = \mathbf{0}$$

Esta expresión constituye un sistema lineal homogéneo cuya matriz de coeficientes es $A - \lambda I_n$. Dado que exigimos por definición que el autovector $x$ sea distinto del vector nulo ($x \neq \mathbf{0}$), el núcleo $\ker(A - \lambda I_n)$ debe contener vectores no triviales. Por las equivalencias de invertibilidad de matrices cuadradas, esto ocurre si y solo si la matriz $A - \lambda I_n$ es **singular**, condición que se caracteriza mediante la anulación de su determinante.

> [!QUOTE] **Teorema 1:** Polinomio Característico e Invariantes Espectrales
> 
> Sea $A \in \mathbb{C}^{n \times n}$. Un escalar $\lambda \in \mathbb{C}$ es autovalor de $A$ si y solo si es raíz de la **ecuación característica**:
> 
> $$P(\lambda) = \det(A - \lambda I_n) = 0$$
> 
> donde $P(\lambda)$ es un polinomio de grado $n$ denominado **polinomio característico** de $A$, que factoriza sobre $\mathbb{C}$ como:
> 
> $$P(\lambda) = (-1)^n \lambda^n + (-1)^{n-1}\operatorname{tr}(A)\lambda^{n-1} + \dots + \det(A) = (-1)^n \prod_{i=1}^n (\lambda - \lambda_i)$$
> 
> En consecuencia, los autovalores $\lambda_1, \dots, \lambda_n$ (contados con multiplicidad) satisfacen las dos identidades fundamentales:
> 
> $$\operatorname{tr}(A) = \sum_{i=1}^n a_{ii} = \sum_{i=1}^n \lambda_i, \qquad \det(A) = \prod_{i=1}^n \lambda_i$$

El Teorema Fundamental del Álgebra garantiza que todo polinomio de grado $n$ posee exactamente $n$ raíces en el plano complejo $\mathbb{C}$ (contadas con su multiplicidad), por lo que toda matriz cuadrada de orden $n$ tiene exactamente $n$ autovalores complejos. Además, la relación $\det(A) = \prod_{i=1}^n \lambda_i$ proporciona un criterio espectral inmediato de invertibilidad: una matriz cuadrada $A$ es invertible (no singular) si y solo si ninguno de sus autovalores es igual a cero ($0 \notin \sigma(A)$).

## 1.2. Fragilidad Numérica del Polinomio Característico en Dimensión Alta

En cursos introductorios de álgebra lineal se calculan los autovalores de matrices $2 \times 2$ o $3 \times 3$ expandiendo explícitamente el determinante $\det(A - \lambda I_n) = 0$ y resolviendo la ecuación polinómica resultante. Sin embargo, en el cálculo científico ($n \ge 5$), intentar calcular autovalores mediante las raíces del polinomio característico constituye un desastre algorítmico por tres razones estructurales:

1. **Complejidad factorial del determinante:** Expandir simbólicamente $\det(A - \lambda I_n)$ mediante desarrollo por cofactores requiere $O(n!)$ operaciones aritméticas, lo que vuelve intratable incluso una matriz de tamaño moderado ($20! \approx 2.43 \times 10^{18}$ operaciones).

2. **Cancelación catastrófica en los coeficientes:** Al calcular los coeficientes intermedios de $P(\lambda)$ mediante determinantes o trazas de potencias de $A$, se suman y restan productos de magnitudes muy dispares, destruyendo cifras significativas por redondeo antes siquiera de comenzar a buscar las raíces.

3. **Hipersensibilidad de las raíces polinómicas:** Incluso si los coeficientes de $P(\lambda)$ se conocieran con la máxima exactitud de máquina, el problema de hallar las raíces de un polinomio de grado alto está severamente mal condicionado. Por otra parte, el Teorema de Abel-Ruffini demuestra que para $n \ge 5$ no existe ninguna fórmula cerrada mediante radicales, por lo que cualquier método de búsqueda de raíces debe ser iterativo.

> [!QUESTION] ¿Por qué una perturbación microscópica en un polinomio destruye sus autovalores?
> 
> James H. Wilkinson demostró esta patología con el célebre polinomio $W_{20}(\lambda) = \prod_{k=1}^{20} (\lambda - k) = \lambda^{20} - 210\lambda^{19} + \dots + 20!$, cuyas raíces exactas son los veinte enteros bien separados $1, 2, \dots, 20$. Al perturbar únicamente el coeficiente de $\lambda^{19}$ en una cantidad diminuta de $-2^{-23} \approx -1.19 \times 10^{-7}$ (equivalente a un error de redondeo en precisión simple), las raíces mayores a $10$ colapsan y se desplazan hacia el plano complejo como pares conjugados con partes imaginarias de hasta $\pm 2.81i$. Por ello, los algoritmos modernos jamás forman el polinomio característico: trabajan directamente sobre la matriz $A$ mediante transformaciones unitarias de similaridad.

# 2. Multiplicidades, Subespacios Propios y Radio Espectral

El Teorema Fundamental del Álgebra asegura que $P(\lambda) = \det(A - \lambda I_n)$ tiene $n$ raíces complejas contadas con multiplicidad. Sin embargo, que un autovalor $\lambda$ aparezca repetido varias veces como raíz de $P(\lambda)$ no garantiza automáticamente que existan tantos autovectores linealmente independientes asociados a él. Para cuantificar esta discrepancia se distinguen dos nociones de multiplicidad.

## 2.1. Subespacio Propio y Multiplicidad Algebraica frente a Geométrica

> [!QUOTE] **Definición 2:** Subespacio Propio y Multiplicidades Algebraica y Geométrica
> 
> Sea $A \in \mathbb{C}^{n \times n}$ y sea $\lambda \in \sigma(A)$ un autovalor de $A$:
> 
> 1. El **subespacio propio** (o **autoespacio**) asociado a $\lambda$ es el núcleo de $A - \lambda I_n$:
> 
> $$E_\lambda = \ker(A - \lambda I_n) = \{ x \in \mathbb{C}^n : (A - \lambda I_n)x = \mathbf{0} \}$$
> 
> 2. La **multiplicidad algebraica** $m_a(\lambda)$ es el orden de multiplicidad de $\lambda$ como raíz del polinomio característico $P(\lambda) = \det(A - \lambda I_n)$.
>    
> 3. La **multiplicidad geométrica** $m_g(\lambda)$ es la dimensión del subespacio propio asociado:
> 
> $$m_g(\lambda) = \dim(E_\lambda) = \dim(\ker(A - \lambda I_n)) = \operatorname{nul}(A - \lambda I_n) = n - \operatorname{rango}(A - \lambda I_n)$$

> [!QUOTE] **Teorema 2:** Jerarquía entre Multiplicidad Geométrica y Algebraica
> 
> Para todo autovalor $\lambda \in \sigma(A)$ de una matriz cuadrada $A \in \mathbb{C}^{n \times n}$, la multiplicidad geométrica es al menos $1$ y nunca puede superar a la multiplicidad algebraica:
> $$1 \le m_g(\lambda) \le m_a(\lambda) \le n$$

La multiplicidad algebraica $m_a(\lambda)$ cuenta cuántas «copias» del número $\lambda$ aparecen al factorizar el polinomio característico, mientras que la multiplicidad geométrica $m_g(\lambda)$ mide cuántas direcciones independientes distintas (un eje, un plano, un hiperplano) permanecen invariantes con ese factor de escala $\lambda$. Todo autovalor posee por definición al menos un autovector no nulo, lo que asegura $m_g(\lambda) \ge 1$, pero el número de direcciones independientes jamás excede el número de raíces repetidas.

Consideremos como ejemplo concreto dos matrices $2 \times 2$ con idéntico polinomio característico $P(\lambda) = (\lambda - 2)^2$:

- Para la matriz escalar $A_1 = \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix}$, tenemos $m_a(2) = 2$ y $A_1 - 2I_2 = O$, por lo que $\operatorname{rango}(A_1 - 2I_2) = 0$ y $m_g(2) = 2 - 0 = 2$: todo el plano $\mathbb{R}^2$ es un subespacio propio.

- Para la matriz $A_2 = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$, también se cumple $m_a(2) = 2$, pero $A_2 - 2I_2 = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ tiene rango $1$, arrojando $m_g(2) = 2 - 1 = 1 < m_a(2)$: únicamente el eje horizontal generado por $(1, 0)^T$ sobrevive como dirección propia, perdiéndose una dimensión geométrica.

## 2.2. Radio Espectral y Cota Superior con Normas Matriciales

Cuando se aplican potencias sucesivas de una matriz ($A, A^2, A^3, \dots$) para modelar la evolución discreta de un sistema dinámico o para resolver sistemas lineales mediante métodos iterativos, el comportamiento asintótico de $A^k$ queda gobernado por el autovalor de mayor magnitud absoluta.

> [!QUOTE] **Definición 3:** Radio Espectral ($\rho(A)$)
> 
> Sea $A \in \mathbb{C}^{n \times n}$ una matriz cuadrada con espectro $\sigma(A) = \{\lambda_1, \lambda_2, \dots, \lambda_n\}$. El **radio espectral** de $A$ se define como el máximo de los módulos de sus autovalores:
> 
> $$\rho(A) = \max_{\lambda \in \sigma(A)} \lvert \lambda \rvert = \max_{1 \le i \le n} \lvert \lambda_i \rvert$$

Geométricamente, si representamos todos los autovalores de $A$ como puntos en el plano complejo $\mathbb{C}$, el radio espectral $\rho(A)$ es el radio del menor círculo cerrado centrado en el origen que encierra por completo el espectro $\sigma(A)$. Un resultado fundamental del análisis matricial establece que $\lim_{k \to \infty} A^k = O$ si y solo si $\rho(A) < 1$. Dado que calcular autovalores es costoso, resulta muy valioso poder acotar $\rho(A)$ desde arriba utilizando cualquier norma matricial fácil de calcular (como $\lVert A \rVert_1$, $\lVert A \rVert_\infty$ o $\lVert A \rVert_F$).

> [!QUOTE] **Teorema 3:** Cota Universal del Radio Espectral por Normas Matriciales
> 
> Para toda matriz cuadrada $A \in \mathbb{C}^{n \times n}$ y toda norma matricial inducida (o submultiplicativa) $\lVert \cdot \rVert$, el radio espectral está acotado superiormente por dicha norma:
> $$\rho(A) \le \lVert A \rVert$$

Desarrollamos paso a paso la demostración para toda norma matricial $\lVert \cdot \rVert$ inducida por una norma vectorial $\lVert \cdot \rVert_v$:

1. **Planteamiento de la ecuación propia:** Sea $\lambda \in \sigma(A)$ un autovalor arbitrario de $A$, y sea $x \in \mathbb{C}^n \setminus \{\mathbf{0}\}$ un autovector asociado tal que:

$$Ax = \lambda x$$

2. **Aplicación de la norma vectorial y compatibilidad:** Tomamos la norma vectorial $\lVert \cdot \rVert_v$ en ambos miembros de la igualdad y aplicamos tanto la homogeneidad absoluta de la norma ($\lVert \lambda x \rVert_v = \lvert \lambda \rvert \lVert x \rVert_v$) como la propiedad de compatibilidad de toda norma matricial inducida ($\lVert Ax \rVert_v \le \lVert A \rVert \lVert x \rVert_v$):

$$\lvert \lambda \rvert \lVert x \rVert_v = \lVert \lambda x \rVert_v = \lVert Ax \rVert_v \le \lVert A \rVert \lVert x \rVert_v$$

3. **Simplificación mediante la no nulidad del autovector:** Como por definición $x \neq \mathbf{0}$, el axioma de definitividad de la norma garantiza que $\lVert x \rVert_v > 0$. Dividiendo ambos lados de la desigualdad por el número real estrictamente positivo $\lVert x \rVert_v$:

$$\lvert \lambda \rvert \le \lVert A \rVert$$

4. **Paso al máximo sobre todo el espectro:** Dado que la elección de $\lambda \in \sigma(A)$ fue arbitraria, la desigualdad $\lvert \lambda \rvert \le \lVert A \rVert$ se cumple simultáneamente para todos los autovalores de $A$ y, en particular, para aquel de mayor módulo:

$$\rho(A) = \max_{\lambda \in \sigma(A)} \lvert \lambda \rvert \le \lVert A \rVert$$

Si $\lVert \cdot \rVert$ es una norma matricial submultiplicativa no inducida, como la norma de Frobenius $\lVert \cdot \rVert_F$, la misma cota se prueba formando la matriz no nula $X = \begin{pmatrix} x & \mathbf{0} & \cdots & \mathbf{0} \end{pmatrix} \in \mathbb{C}^{n \times n}$; entonces $AX = \lambda X$, de donde $\lvert \lambda \rvert \lVert X \rVert = \lVert AX \rVert \le \lVert A \rVert \lVert X \rVert$, y dividiendo por $\lVert X \rVert > 0$ se obtiene igualmente $\rho(A) \le \lVert A \rVert$.

# 3. Similaridad, Diagonalización y Teorema de Schur

Dado que calcular autovalores a partir del polinomio característico resulta numéricamente inviable, la estrategia del cálculo científico consiste en transformar la matriz original $A$ mediante un cambio de coordenadas que preserve intactos sus autovalores mientras convierte la matriz en una estructura sencilla (diagonal o triangular superior) donde los autovalores queden expuestos directamente sobre la diagonal principal.

## 3.1. Transformaciones de Similaridad e Invariancia Espectral

> [!QUOTE] **Definición 4:** Matrices Similares y Transformación de Similaridad
> 
> Dos matrices cuadradas $A, B \in \mathbb{C}^{n \times n}$ son **similares** (denotado $A \sim B$) si existe una matriz no singular (invertible) $X \in \mathbb{C}^{n \times n}$ tal que:
> $$A = X B X^{-1} \iff B = X^{-1} A X$$
> 
> La operación $B \mapsto X B X^{-1}$ se denomina **transformación de similaridad**.

Dos matrices similares representan exactamente la misma transformación lineal observada desde dos sistemas de referencia (bases) diferentes. Si una flecha física apunta hacia el norte, sus coordenadas numéricas cambiarán si rotamos o inclinamos los ejes del mapa mediante la matriz de cambio de base $X$, pero las propiedades intrínsecas de la transformación (como sus factores de estiramiento, su traza y su determinante) permanecen absolutamente inalteradas.

> [!QUOTE] **Teorema 4:** Invariancia del Polinomio Característico y del Espectro bajo Similaridad
> 
> Si $A, B \in \mathbb{C}^{n \times n}$ son matrices similares ($A = X B X^{-1}$ con $X$ invertible), entonces $A$ y $B$ comparten exactamente el mismo polinomio característico y los mismos autovalores (con idénticas multiplicidades algebraicas y geométricas):
> 
> $$\det(A - \lambda I_n) = \det(B - \lambda I_n) \implies \sigma(A) = \sigma(B)$$

Probamos paso a paso que toda transformación de similaridad conserva el polinomio característico:

1. **Sustitución de la relación de similaridad:** Partimos de la definición del polinomio característico de $A$, sustituimos $A = X B X^{-1}$ y reescribimos la matriz identidad mediante el producto $I_n = X I_n X^{-1}$:

$$P_A(\lambda) = \det(A - \lambda I_n) = \det(X B X^{-1} - \lambda X I_n X^{-1})$$

2. **Factorización matricial:** Extraemos $X$ por la izquierda y $X^{-1}$ por la derecha utilizando la distributividad del producto de matrices:

$$P_A(\lambda) = \det\big(X (B - \lambda I_n) X^{-1}\big)$$

3. **Propiedad multiplicativa del determinante:** Aplicamos la identidad $\det(M_1 M_2 M_3) = \det(M_1)\det(M_2)\det(M_3)$ junto con $\det(X^{-1}) = (\det(X))^{-1}$ (válida porque $X$ es invertible y $\det(X) \neq 0$):

$$P_A(\lambda) = \det(X) \det(B - \lambda I_n) \det(X^{-1}) = \det(X)\det(X)^{-1} \det(B - \lambda I_n) = \det(B - \lambda I_n) = P_B(\lambda)$$

Como ambos polinomios son idénticos para todo $\lambda \in \mathbb{C}$, sus raíces coinciden exactamente ($\sigma(A) = \sigma(B)$). Además, si $v \neq \mathbf{0}$ es un autovector de $B$ ($Bv = \lambda v$), el vector $u = Xv \neq \mathbf{0}$ satisface $Au = X B X^{-1} (Xv) = X B v = \lambda (Xv) = \lambda u$, actuando $X$ como puente biyectivo entre los subespacios propios de ambas matrices.

## 3.2. Matrices Diagonalizables frente a Matrices Defectivas

El escenario ideal de una transformación de similaridad consiste en encontrar una matriz invertible $X = \begin{pmatrix} x_1 & x_2 & \cdots & x_n \end{pmatrix}$ tal que $X^{-1} A X = D = \operatorname{diag}(\lambda_1, \lambda_2, \dots, \lambda_n)$. Multiplicando por $X$ a la izquierda, la condición $AX = XD$ se traduce columna a columna en:

$$A \begin{pmatrix} x_1 & x_2 & \cdots & x_n \end{pmatrix} = \begin{pmatrix} \lambda_1 x_1 & \lambda_2 x_2 & \cdots & \lambda_n x_n \end{pmatrix} \iff Ax_i = \lambda_i x_i \quad \forall i = 1, \dots, n$$

> [!QUOTE] **Definición 5:** Matriz Diagonalizable (No Defectiva) y Matriz Defectiva
> 
> Una matriz cuadrada $A \in \mathbb{C}^{n \times n}$ es **diagonalizable** (o **no defectiva**) si es similar a una matriz diagonal $D$, lo cual ocurre si y solo si posee $n$ autovectores linealmente independientes que forman una base de $\mathbb{C}^n$ (equivalentemente, $m_g(\lambda) = m_a(\lambda)$ para todo $\lambda \in \sigma(A)$).
> 
> Si existe al menos un autovalor $\lambda \in \sigma(A)$ cuya multiplicidad geométrica es estrictamente menor que su multiplicidad algebraica ($m_g(\lambda) < m_a(\lambda)$), la matriz carece de una base completa de autovectores, no es diagonalizable y se denomina **defectiva**.

Como condición suficiente, si una matriz $A \in \mathbb{C}^{n \times n}$ posee $n$ autovalores distintos ($\lambda_i \neq \lambda_j$ para todo $i \neq j$), sus respectivos autovectores son necesariamente linealmente independientes y $A$ es diagonalizable. Cuando $A$ es defectiva, lo más cerca que puede llevarse mediante similaridad general $A = X J X^{-1}$ es a la Forma Canónica de Jordan $J$, una matriz diagonal por bloques con unos en la superdiagonal. Desde el punto de vista numérico, la forma de Jordan es altamente inestable: una perturbación infinitesimal de orden $\epsilon_{\text{mach}}$ en las entradas de una matriz defectiva destruye la estructura de bloques de Jordan y hace variar drásticamente la matriz de transformación $X$.

## 3.3. El Teorema de Descomposición de Schur y su Rol Algorítmico

Incluso cuando una matriz $A$ es diagonalizable ($A = X D X^{-1}$), la matriz de autovectores $X$ puede estar severamente mal condicionada ($\kappa_2(X) = \lVert X \rVert_2 \lVert X^{-1} \rVert_2 \gg 1$), amplificando los errores de redondeo durante el cálculo. Para evitar tanto la inestabilidad de matrices mal condicionadas como el fracaso ante matrices defectivas, el cálculo científico renuncia a exigir que la matriz resultante sea diagonal y exige en su lugar que la transformación de similaridad sea **unitaria** ($U^* U = I_n$, donde $\kappa_2(U) = 1$).

> [!QUOTE] **Teorema 5:** Teorema de Triangulación Unitaria de Schur
> 
> Para toda matriz cuadrada $A \in \mathbb{C}^{n \times n}$, existe una matriz **unitaria** $U \in \mathbb{C}^{n \times n}$ ($U^* U = U U^* = I_n$) y una matriz **triangular superior** $T \in \mathbb{C}^{n \times n}$ tales que:
> $$A = U T U^* \iff U^* A U = T$$
> 
> Los elementos de la diagonal principal de $T$ son exactamente los autovalores $\lambda_1, \lambda_2, \dots, \lambda_n$ de $A$, repetidos según su multiplicidad algebraica. Además, si $A \in \mathbb{R}^{n \times n}$ tiene todos sus autovalores reales, tanto $U$ como $T$ pueden elegirse estrictamente reales ($U^T U = I_n$).

El Teorema de Schur afirma que toda matriz cuadrada, sin excepción alguna (sea defectiva o no), puede transformarse en una matriz triangular superior mediante una rotación/reflexión rígida que jamás amplifica errores de redondeo. Al quedar $T$ en forma triangular superior, su determinante $\det(T - \lambda I_n) = \prod_{i=1}^n (t_{ii} - \lambda)$ revela inmediatamente todos los autovalores sobre su diagonal principal.

Este teorema constituye el fundamento teórico de los algoritmos modernos de cálculo de autovalores (como el algoritmo QR implementado en bibliotecas científicas estándar):

1. **Reducción a forma de Hessenberg:** En una primera etapa finita de $O(n^3)$ operaciones, se aplican reflectores unitarios de Householder para llevar $A$ a una matriz unitariamente similar $H = Q_0^* A Q_0$ en forma superior de Hessenberg (una matriz casi triangular superior que solo conserva elementos no nulos hasta la primera subdiagonal).

2. **Iteración QR con desplazamientos (*shifts*):** En una segunda etapa iterativa, se generan sucesivas factorizaciones $H_k - \mu_k I = Q_k R_k$ y se actualizan $H_{k+1} = R_k Q_k + \mu_k I = Q_k^* H_k Q_k$. Esta sucesión de similaridades unitarias anula rápidamente los elementos de la subdiagonal, convergiendo de forma numéricamente estable hacia la forma triangular de Schur $T$.

# 4. Matrices Normales, Hermitianas y Simétricas

El Teorema de Schur garantiza llevar cualquier matriz $A$ a una forma triangular superior $T = U^* A U$ mediante una transformación unitaria $U$. Surge entonces una pregunta estructural clave: ¿qué condición algebraica debe satisfacer $A$ para que la matriz triangular superior $T$ de Schur resulte ser estrictamente diagonal ($T = D$), combinando la simplicidad de una matriz diagonal con la estabilidad óptima de una base ortonormal?

## 4.1. Matrices Normales y Caracterización de Diagonalización Unitaria

> [!QUOTE] **Definición 6:** Matrices Normales, Hermitianas y Simétricas
> 
> Sea $A \in \mathbb{C}^{n \times n}$ una matriz cuadrada:
> 1. $A$ es **normal** si conmuta con su matriz adjunta conjugada:
> 
> $$A^* A = A A^*$$
> 
> 1. $A$ es **hermitiana** (o **autoadjunta**) si coincide con su adjunta conjugada: $A^* = A$.
> 2. $A \in \mathbb{R}^{n \times n}$ es **real simétrica** si coincide con su traspuesta: $A^T = A$.
> 3. $A$ es **antihermitiana** si $A^* = -A$ (y **antisimétrica** si $A^T = -A$ en $\mathbb{R}$).

Toda matriz hermitiana ($A^* = A$), real simétrica ($A^T = A$), antihermitiana ($A^* = -A$) o unitaria ($A^* A = I_n = A A^*$) satisface automáticamente $A^* A = A A^*$ y pertenece por tanto a la familia de matrices normales. Adicionalmente, cualquier matriz cuadrada real $A \in \mathbb{R}^{n \times n}$ admite una descomposición aditiva única en una parte simétrica y una parte antisimétrica:

$$A = \underbrace{\frac{1}{2}(A + A^T)}_{S \text{ (simétrica)}} + \underbrace{\frac{1}{2}(A - A^T)}_{K \text{ (antisimétrica)}}$$

(De manera análoga, sobre $\mathbb{C}^{n \times n}$ se escribe $A = H + E$ con $H = \frac{1}{2}(A + A^*)$ hermitiana y $E = \frac{1}{2}(A - A^*)$ antihermitiana).

> [!QUOTE] **Teorema 6:** Teorema Espectral para Matrices Normales
> 
> Una matriz cuadrada $A \in \mathbb{C}^{n \times n}$ es **normal** ($A^* A = A A^*$) si y solo si es **unitariamente diagonalizable**, es decir, existe una matriz unitaria $U \in \mathbb{C}^{n \times n}$ ($U^* U = I_n$) y una matriz diagonal $D \in \mathbb{C}^{n \times n}$ tales que:
> 
> $$A = U D U^*$$
> 
> Equivalentemente, $A$ es normal si y solo si $\mathbb{C}^n$ posee una base ortonormal completa formada por autovectores de $A$.

## 4.2. Teorema Espectral para Matrices Hermitianas y Reales Simétricas

Cuando restringimos las matrices normales al subconjunto de matrices hermitianas ($A^* = A$) o reales simétricas ($A^T = A$), se suma una propiedad física y geométrica decisiva: todos sus autovalores abandonan el plano complejo para ubicarse íntegramente sobre la recta real $\mathbb{R}$.

> [!QUOTE] **Teorema 7:** Teorema Espectral para Matrices Hermitianas y Reales Simétricas
> 
> Sea $A \in \mathbb{C}^{n \times n}$ una matriz hermitiana ($A^* = A$):
> 
> 1. Todos los autovalores de $A$ son **estrictamente reales**: $\lambda_i \in \mathbb{R}$ para todo $i = 1, \dots, n$.
> 2. Los autovectores asociados a autovalores distintos ($\lambda_1 \neq \lambda_2$) son **mutuamente ortogonales**: $\langle x_1, x_2 \rangle = x_2^* x_1 = 0$.
> 3. Existe una matriz unitaria $U \in \mathbb{C}^{n \times n}$ y una matriz diagonal real $D \in \mathbb{R}^{n \times n}$ tales que $A = U D U^*$. En particular, si $A \in \mathbb{R}^{n \times n}$ es **real simétrica** ($A^T = A$), existe una matriz **ortogonal real** $Q \in \mathbb{R}^{n \times n}$ ($Q^T Q = I_n$) y una matriz diagonal real $D = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$ tales que:
> 
> $$A = Q D Q^T = \sum_{i=1}^n \lambda_i q_i q_i^T$$

Esta última expresión recibe el nombre de descomposición espectral de $A$: revela que toda transformación lineal simétrica equivale geométricamente a rotar el espacio hacia una base ortonormal de ejes principales ($Q^T$), estirar cada eje de forma independiente mediante números reales ($\lambda_i$), y rotar de vuelta hacia las coordenadas originales ($Q$).

### 4.2.1. Demostración de Espectro Real y Ortogonalidad de Autovectores

Desarrollamos paso a paso las dos propiedades fundamentales de toda matriz hermitiana $A = A^*$ (y en particular de toda matriz real simétrica $A = A^T$):

1. **Demostración de que todo autovalor $\lambda$ de $A = A^*$ es real ($\lambda \in \mathbb{R}$):**

Sea $\lambda \in \mathbb{C}$ un autovalor de $A$ con autovector asociado $x \in \mathbb{C}^n \setminus \{\mathbf{0}\}$, de modo que $Ax = \lambda x$. Multiplicamos ambos miembros por la izquierda por el vector fila conjugado $x^*$:

$$x^* A x = x^* (\lambda x) = \lambda (x^* x) = \lambda \lVert x \rVert_2^2$$

Tomamos ahora la adjunta conjugada ($^*$) en ambos lados de la igualdad $x^* A x = \lambda \lVert x \rVert_2^2$. Aplicando la regla $(XYZ)^* = Z^* Y^* X^*$ en el miembro izquierdo y recordando que $\lVert x \rVert_2^2 \in \mathbb{R}$ en el derecho:

$$(x^* A x)^* = x^* A^* (x^*)^* = x^* A^* x, \qquad \big(\lambda \lVert x \rVert_2^2\big)^* = \bar{\lambda} \lVert x \rVert_2^2$$

Como por hipótesis $A^* = A$, se cumple $x^* A^* x = x^* A x = \lambda \lVert x \rVert_2^2$. Igualando ambas expresiones y agrupando:

$$\lambda \lVert x \rVert_2^2 = \bar{\lambda} \lVert x \rVert_2^2 \implies (\lambda - \bar{\lambda})\lVert x \rVert_2^2 = 0$$

Dado que $x \neq \mathbf{0}$, se tiene $\lVert x \rVert_2^2 > 0$, lo que obliga a que $\lambda - \bar{\lambda} = 0 \implies \lambda = \bar{\lambda}$, demostrando que $\lambda \in \mathbb{R}$.

2. **Demostración de que autovectores asociados a autovalores distintos son ortogonales:**

Sean $x_1, x_2 \in \mathbb{C}^n \setminus \{\mathbf{0}\}$ autovectores de $A = A^*$ asociados a dos autovalores distintos $\lambda_1 \neq \lambda_2$, es decir, $Ax_1 = \lambda_1 x_1$ y $Ax_2 = \lambda_2 x_2$ (con $\lambda_1, \lambda_2 \in \mathbb{R}$ por el paso anterior). Evaluamos el producto $\lambda_1 \langle x_1, x_2 \rangle = \lambda_1 (x_2^* x_1)$:

$$\lambda_1 (x_2^* x_1) = x_2^* (\lambda_1 x_1) = x_2^* (A x_1) = (x_2^* A) x_1$$

Por otra parte, aplicando la adjunta conjugada a la relación $Ax_2 = \lambda_2 x_2$ y usando $A^* = A$ junto con $\overline{\lambda_2} = \lambda_2$:

$$(A x_2)^* = (\lambda_2 x_2)^* \implies x_2^* A^* = \overline{\lambda_2} x_2^* \implies x_2^* A = \lambda_2 x_2^*$$

Sustituyendo $x_2^* A = \lambda_2 x_2^*$ en la cadena de igualdades inicial:

$$\lambda_1 (x_2^* x_1) = (\lambda_2 x_2^*) x_1 = \lambda_2 (x_2^* x_1) \implies (\lambda_1 - \lambda_2)\langle x_1, x_2 \rangle = 0$$

Como por hipótesis $\lambda_1 \neq \lambda_2$, el escalar $\lambda_1 - \lambda_2 \neq 0$, lo que fuerza a que $\langle x_1, x_2 \rangle = x_2^* x_1 = 0$, es decir, $x_1 \perp x_2$.

### 4.2.2. Deducción de la Diagonalización Ortogonal $A = U D U^T$ a partir del Teorema de Schur

A partir del Teorema de Schur (Teorema 5), deducimos de forma directa por qué toda matriz real simétrica $A \in \mathbb{R}^{n \times n}$ ($A^T = A$) admite una diagonalización ortogonal real:

1. **Aplicación del Teorema de Schur real:** 

Como $A \in \mathbb{R}^{n \times n}$ es real y todos sus autovalores son reales ($\lambda_i \in \mathbb{R}$), el Teorema de Schur garantiza que existe una matriz ortogonal real $U \in \mathbb{R}^{n \times n}$ ($U^T U = U U^T = I_n$) y una matriz triangular superior real $T \in \mathbb{R}^{n \times n}$ tales que:

$$A = U T U^T \iff T = U^T A U$$

2. **Verificación de la simetría de $T$:** 

Calculamos la traspuesta de $T = U^T A U$ aplicando $(XYZ)^T = Z^T Y^T X^T$ y la hipótesis $A^T = A$:

$$T^T = (U^T A U)^T = U^T A^T (U^T)^T = U^T A U = T$$

3. **Colapso de triangular superior simétrica a matriz diagonal:**

La identidad $T^T = T$ establece que $T$ es simétrica ($t_{ji} = t_{ij}$ para todo $i, j$). Al ser simultáneamente triangular superior ($t_{ij} = 0$ para todo $i > j$) y simétrica, también deben anularse todas sus entradas estrictamente por encima de la diagonal ($t_{ij} = t_{ji} = 0$ para todo $i < j$). En consecuencia, $T = D = \operatorname{diag}(\lambda_1, \lambda_2, \dots, \lambda_n)$ es una matriz diagonal real, obteniéndose:

$$A = U D U^T$$

## 4.3. Cociente de Rayleigh y Caracterización Variacional de Courant-Fischer

En aplicaciones prácticas, con frecuencia se dispone de una aproximación $x \neq \mathbf{0}$ a un autovector de una matriz simétrica o hermitiana $A$ y se desea estimar el autovalor correspondiente $\mu$ minimizando el error residual $\lVert Ax - \mu x \rVert_2^2$. Igualando a cero la derivada respecto a $\mu$ se obtiene la expresión óptima conocida como Cociente de Rayleigh.

> [!QUOTE] **Definición 7:** Cociente de Rayleigh
> 
> Sea $A \in \mathbb{C}^{n \times n}$ una matriz hermitiana ($A^* = A$, o real simétrica $A^T = A$). Para todo vector no nulo $x \in \mathbb{C}^n \setminus \{\mathbf{0}\}$, el **Cociente de Rayleigh** se define como el escalar real:
> $$\sigma(x) = \frac{\langle x, Ax \rangle}{\langle x, x \rangle} = \frac{x^* A x}{x^* x} \in \mathbb{R}$$
> 
> *(En el caso real con producto punto estándar, $\sigma(x) = \frac{x^T A x}{x^T x}$).*

Si $x$ es un autovector exacto ($Ax = \lambda x$), el cociente devuelve exactamente su autovalor: $\sigma(x) = \frac{x^*(\lambda x)}{x^* x} = \lambda$. Más aún, sustituyendo la descomposición espectral $A = U D U^*$ y realizando el cambio de coordenadas ortonormal $y = U^* x$ (que preserva la norma $\lVert y \rVert_2 = \lVert x \rVert_2$), el Cociente de Rayleigh adopta la forma de un promedio ponderado de los autovalores:

$$\sigma(x) = \frac{\sum_{i=1}^n \lambda_i \lvert y_i \rvert^2}{\sum_{i=1}^n \lvert y_i \rvert^2} \implies \lambda_{\min}(A) \le \sigma(x) \le \lambda_{\max}(A) \qquad \forall x \neq \mathbf{0}$$

De esta identidad se deduce inmediatamente que los autovalores extremos coinciden con el mínimo y el máximo globales del Cociente de Rayleigh ($\lambda_{\min}(A) = \min_{x \neq \mathbf{0}} \sigma(x)$ y $\lambda_{\max}(A) = \max_{x \neq \mathbf{0}} \sigma(x)$). El Teorema de Courant-Fischer generaliza esta propiedad variacional a todos los autovalores intermedios sin necesidad de conocer previamente los autovectores.

> [!QUOTE] **Teorema 8:** Teorema Min-Max de Courant-Fischer
> 
> Sea $A \in \mathbb{C}^{n \times n}$ una matriz hermitiana cuyos autovalores reales están ordenados de forma no decreciente $\lambda_1 \le \lambda_2 \le \dots \le \lambda_n$. Para cada índice $k \in \{1, 2, \dots, n\}$, el $k$-ésimo autovalor admite las dos caracterizaciones variacionales exactas:
> 
> $$\lambda_k = \min_{\substack{S \subseteq \mathbb{C}^n \\ \dim(S) = k}} \max_{\substack{x \in S \\ x \neq \mathbf{0}}} \frac{\langle x, Ax \rangle}{\langle x, x \rangle} = \max_{\substack{T \subseteq \mathbb{C}^n \\ \dim(T) = n - k + 1}} \min_{\substack{x \in T \\ x \neq \mathbf{0}}} \frac{\langle x, Ax \rangle}{\langle x, x \rangle}$$

Courant-Fischer permite acotar cualquier autovalor interno explorando subespacios de prueba $S$ de dimensión $k$: en cualquier subespacio $S$ de dimensión $k$, el mayor estiramiento posible $\max_{x \in S \setminus \{\mathbf{0}\}} \sigma(x)$ siempre será mayor o igual que $\lambda_k$, alcanzándose la igualdad exacta cuando $S$ es el subespacio generado por los primeros $k$ autovectores. Este resultado es esencial para analizar cómo cambian los autovalores bajo perturbaciones de rango bajo y para demostrar el entrelazamiento espectral de submatrices principales.

# 5. Matrices Simétricas Definidas Positivas (SPD) y Semidefinidas Positivas (PSD)

Dentro de las matrices reales simétricas existe una subclase de importancia capital en toda la ciencia computacional: las Matrices Simétricas Definidas Positivas (SPD). En el análisis numérico de sistemas lineales, poseer una matriz SPD permite reemplazar la eliminación gaussiana convencional con pivoteo por la factorización de Cholesky ($A = L L^T$), reduciendo a la mitad tanto el número de operaciones aritméticas como el consumo de memoria y garantizando estabilidad numérica absoluta sin necesidad de intercambiar filas.

## 5.1. Definición de Matrices SPD y PSD y Propiedades Fundamentales

> [!QUOTE] **Definición 8:** Matrices Simétricas Definidas Positivas (SPD) y Semidefinidas Positivas (PSD)
> 
> Sea $A \in \mathbb{R}^{n \times n}$ una matriz real simétrica ($A = A^T$):
> 
> 1. $A$ es **Simétrica Definida Positiva (SPD)** (denotado $A \succ 0$) si la forma cuadrática $x^T A x$ es estrictamente positiva para todo vector no nulo:
> 
> $$x^T A x > 0 \qquad \forall x \in \mathbb{R}^n \setminus \{\mathbf{0}\}$$
> 
> 1. $A$ es **Simétrica Semidefinida Positiva (PSD)** (denotado $A \succeq 0$) si la forma cuadrática $x^T A x$ es no negativa para todo vector:
> 
> $$x^T A x \ge 0 \qquad \forall x \in \mathbb{R}^n$$
> 
> *(Sobre $\mathbb{C}^{n \times n}$, una matriz hermitiana $A = A^*$ se denomina definida positiva si $x^* A x > 0$ para todo $x \neq \mathbf{0}$).*

Una matriz SPD actúa como una «función de energía» estrictamente positiva: cualquier desplazamiento no nulo $x$ desde el origen genera una energía cuadrática $x^T A x > 0$, anulándose únicamente en el estado de reposo $x = \mathbf{0}$. Como consecuencia directa, si evaluamos $x^T A x$ sobre cada vector canónico $e_i$ ($i = 1, \dots, n$), obtenemos que todos los elementos de la diagonal principal de una matriz SPD son estrictamente positivos: $a_{ii} = e_i^T A e_i > 0$.

> [!QUOTE] **Teorema 9:** Invertibilidad y Positividad del Espectro de Matrices SPD
> 
> Toda matriz $A \in \text{SPD}$ es **invertible** (no singular) y todos sus autovalores son **estrictamente positivos** ($\lambda_i > 0$ para todo $i = 1, \dots, n$). En consecuencia, su traza y su determinante son estrictamente positivos ($\operatorname{tr}(A) > 0$ y $\det(A) > 0$), y su inversa $A^{-1}$ también es SPD.

Desarrollamos paso a paso ambas demostraciones a partir de la definición $A = A^T$ y $x^T A x > 0$ ($\forall x \neq \mathbf{0}$):

1. **Demostración de invertibilidad por reducción al absurdo:**

Supongamos por reducción al absurdo que $A \in \text{SPD}$ **no** es invertible (es decir, $A$ es singular). Por el teorema de equivalencias de matrices cuadradas singulares, su núcleo es no trivial ($\ker(A) \neq \{\mathbf{0}\}$), lo que implica que existe al menos un vector no nulo $x_0 \in \mathbb{R}^n \setminus \{\mathbf{0}\}$ tal que:

$$A x_0 = \mathbf{0}$$

Multiplicando ambos lados de esta ecuación por la izquierda por el vector fila $x_0^T$:

$$x_0^T A x_0 = x_0^T \mathbf{0} = 0$$

Sin embargo, este resultado contradice directamente la hipótesis de que $A \in \text{SPD}$, la cual exige que $x^T A x > 0$ para todo $x \neq \mathbf{0}$ (incluido $x_0$). Por tanto, la suposición de singularidad es falsa y concluimos que $A$ es invertible.

2. **Demostración de positividad estricta de todos los autovalores ($\lambda_i > 0$):**

Sea $\lambda$ cualquier autovalor de $A$ (sabemos que $\lambda \in \mathbb{R}$ por ser $A$ real simétrica) y sea $v \in \mathbb{R}^n \setminus \{\mathbf{0}\}$ un autovector asociado tal que $Av = \lambda v$. Evaluamos la forma cuadrática $v^T A v$:

$$v^T A v = v^T (\lambda v) = \lambda (v^T v) = \lambda \lVert v \rVert_2^2$$

Dado que $v \neq \mathbf{0}$, se cumple simultáneamente que $v^T A v > 0$ (por ser $A \in \text{SPD}$) y $\lVert v \rVert_2^2 > 0$. Despejando $\lambda$:

$$\lambda = \frac{v^T A v}{\lVert v \rVert_2^2} > 0$$

Como el razonamiento es válido para cualquier autovalor $\lambda \in \sigma(A)$, queda demostrado que todos los autovalores de $A$ son estrictamente positivos ($\lambda_i > 0$). Aplicando el mismo argumento bajo la hipótesis $v^T A v \ge 0$, se demuestra que toda matriz PSD tiene autovalores no negativos $\lambda_i \ge 0$.

## 5.2. Caracterizaciones Equivalentes y Criterio de Sylvester

Verificar directamente $x^T A x > 0$ para los infinitos vectores de $\mathbb{R}^n \setminus \{\mathbf{0}\}$ es imposible en la práctica. El siguiente teorema recopila cinco criterios algebraicos, espectrales y factoriales completamente equivalentes para identificar una matriz SPD.

> [!QUOTE] **Teorema 10:** Caracterizaciones Equivalentes de Matrices SPD
> 
> Para una matriz real simétrica $A \in \mathbb{R}^{n \times n}$ ($A = A^T$), las siguientes proposiciones son equivalentes:
> 
> 1. **Positividad cuadrática:** $x^T A x > 0$ para todo $x \in \mathbb{R}^n \setminus \{\mathbf{0}\}$.
>    
> 2. **Espectro positivo:** Todos los autovalores de $A$ satisfacen $\lambda_i(A) > 0$ para $i = 1, \dots, n$.
>    
> 3. **Criterio de Sylvester (Menores principales líderes positivos):** Todas las submatrices principales líderes $A_k = A(1:k, 1:k)$ ($k = 1, \dots, n$, formadas por las primeras $k$ filas y $k$ columnas de $A$) tienen determinante estrictamente positivo:
> 
> $$\det(A_k) > 0 \qquad \forall k = 1, 2, \dots, n$$
> 
> 1. **Factorización de Cholesky:** Existe una única matriz triangular inferior $L \in \mathbb{R}^{n \times n}$ con elementos diagonales estrictamente positivos ($l_{ii} > 0$) tal que $A = L L^T$.
>    
> 2. **Matriz de Gram de rango completo:** Existe una matriz $B \in \mathbb{R}^{m \times n}$ ($m \ge n$) con columnas linealmente independientes ($\operatorname{rango}(B) = n$) tal que $A = B^T B$.

## 5.3. Geometría de Formas Cuadráticas, Taylor Multivariable y Optimización Convexa

La omnipresencia de las matrices SPD en la física, la estadística y los algoritmos de optimización numérica obedece a la geometría de las superficies cuadráticas en $\mathbb{R}^n$. Consideremos la función cuadrática general $f : \mathbb{R}^n \to \mathbb{R}$ definida por:

$$f(x) = \frac{1}{2} x^T A x - b^T x + c$$

donde $A \in \mathbb{R}^{n \times n}$ es simétrica, $b \in \mathbb{R}^n$ y $c \in \mathbb{R}$. Derivando respecto al vector $x$, su gradiente es $\nabla f(x) = Ax - b$ y su matriz Hessiana (matriz de segundas derivadas parciales) es $\nabla^2 f(x) = A$.

El signo de los autovalores de $A$ determina por completo la topografía de la superficie $z = f(x)$ y la naturaleza del punto estacionario $x^*$ donde $\nabla f(x^*) = \mathbf{0} \iff Ax^* = b$:

- **Régimen SPD ($\lambda_i > 0$ para todo $i$):** La función $f(x)$ es estrictamente convexa y su gráfica describe un paraboloide elíptico (un “cuenco” que curva hacia arriba en absolutamente todas las direcciones). Sus curvas de nivel $f(x) = k$ son hiperelipsoides concéntricos cuyos ejes principales apuntan en las direcciones de los autovectores $q_i$ de $A$ y cuyos semiejes son proporcionales a $1/\sqrt{\lambda_i}$. En este caso, resolver el sistema lineal $Ax = b$ equivale exactamente a hallar el **único mínimo global estricto** de $f(x)$, principio sobre el cual se construyen métodos iterativos fundamentales como el Método del Gradiente Conjugado.

- **Régimen Indefinido ($\lambda_i$ con signos opuestos):** La superficie describe un paraboloide hiperbólico (una “silla de montar” que sube a lo largo de los autovectores con $\lambda_i > 0$ y desciende a lo largo de aquellos con $\lambda_j < 0$), por lo que $x^*$ es un punto de silla inestable.

- **Régimen PSD singular ($\lambda_i \ge 0$ con algún $\lambda_j = 0$):** La superficie forma un canal o cilindro parabólico convexo con una recta o plano infinito de mínimos no únicos.

Esta misma geometría gobierna la aproximación cuadrática local de Taylor de cualquier función no lineal suficientemente suave $g : \mathbb{R}^n \to \mathbb{R}$ ($g \in C^2$) alrededor de un punto $x_0$:

$$g(x_0 + p) = g(x_0) + \nabla g(x_0)^T p + \frac{1}{2} p^T \nabla^2 g(x_0) p + O(\lVert p \rVert_2^3)$$

Cuando $x_0$ es un punto crítico ($\nabla g(x_0) = \mathbf{0}$) y la matriz Hessiana $H = \nabla^2 g(x_0)$ es **Simétrica Definida Positiva (SPD)**, el modelo cuadrático local es un paraboloide estrictamente convexo alrededor de $x_0$, lo que garantiza matemáticamente que $x_0$ es un **mínimo local estricto** (criterio fundamental de convergencia del método de Newton multivariable en optimización).

## 5.4. Síntesis de Clases Matriciales

La siguiente tabla sintetiza la jerarquía progresiva de propiedades espectrales y formas canónicas garantizadas a medida que se imponen restricciones algebraicas más fuertes sobre una matriz cuadrada:

| Clase de Matriz ($A \in \mathbb{C}^{n\times n}$ o $\mathbb{R}^{n\times n}$) | Condición Definitoria | Naturaleza de Autovalores ($\lambda_i$) | Estructura de Autovectores | Forma Canónica Garantizada |
| --- | --- | --- | --- | --- |
| **Cuadrada General** | Ninguna restricción | Complejos arbitrarios ($\lambda_i \in \mathbb{C}$) | Pueden no formar base (defectiva) | Triangulación unitaria de Schur: $A = U T U^*$ |
| **Normal** | $A^* A = A A^*$ | Complejos ($\lambda_i \in \mathbb{C}$) | Base ortonormal completa en $\mathbb{C}^n$ | Diagonalización unitaria: $A = U D U^*$ |
| **Hermitiana / Simétrica** | $A^* = A$ (o $A^T = A$ en $\mathbb{R}$) | Estrictamente reales ($\lambda_i \in \mathbb{R}$) | Base ortonormal (ortogonales si $\lambda_i \neq \lambda_j$) | Diagonalización unitaria/ortogonal real: $A = U D U^*$ |
| **Simétrica Definida Positiva (SPD)** | $A^T = A \;\land\; x^T A x > 0 \;\forall x \neq \mathbf{0}$ | Reales y estrictamente positivos ($\lambda_i > 0$) | Base ortonormal en $\mathbb{R}^n$ | $A = Q D Q^T$ ($D \succ 0$) y Cholesky $A = L L^T$ |

# 6. Ejercicios Prácticos Resueltos

## 6.1. Demostración Integral de Propiedades Espectrales en Matrices Simétricas y SPD

> [!EXAMPLE] **Ejemplo 1:** Propiedades Espectrales de Matrices Simétricas y Definidas Positivas
> 
> Sea $A \in \mathbb{R}^{n \times n}$ una matriz real simétrica ($A = A^T$) y definida positiva ($x^T A x > 0$ para todo $x \in \mathbb{R}^n \setminus \{\mathbf{0}\}$). Demuestre paso a paso que:
> 
> 1. $A$ es invertible (no singular).
> 2. Todos los autovalores $\lambda_1, \lambda_2, \dots, \lambda_n$ de $A$ son reales y estrictamente positivos ($\lambda_i > 0$).
> 3. Si $x_1$ y $x_2$ son autovectores de $A$ asociados a autovalores distintos $\lambda_1 \neq \lambda_2$, entonces $x_1$ y $x_2$ son ortogonales ($x_1^T x_2 = 0$).

El propósito de este ejercicio es articular en una secuencia deductiva unificada las tres propiedades fundamentales que justifican el uso de matrices SPD en sistemas lineales y problemas de autovalores. En el primer paso empleamos una prueba por reducción al absurdo sobre el núcleo de $A$; en el segundo explotamos la forma cuadrática sobre cada autovector para acotar el espectro; y en el tercero utilizamos la simetría de $A$ respecto al producto punto estándar para demostrar la perpendicularidad de los modos propios.

1. **Demostración de la invertibilidad de $A$:**

Supongamos por reducción al absurdo que $A$ es singular (no invertible). Por el teorema de equivalencias de invertibilidad en matrices cuadradas, existe al menos un vector no nulo $x_0 \in \ker(A)$ ($x_0 \neq \mathbf{0}$) tal que $A x_0 = \mathbf{0}$. Multiplicando ambos lados por la izquierda por $x_0^T$:

$$x_0^T A x_0 = x_0^T \mathbf{0} = 0$$

Esto contradice la hipótesis de definición positiva, que exige $x^T A x > 0$ para todo vector no nulo $x \neq \mathbf{0}$. Por lo tanto, $\ker(A) = \{\mathbf{0}\}$ y $A$ es **invertible**.

2. **Demostración de realidad y positividad estricta de los autovalores ($\lambda_i > 0$):**

En primer lugar, como $A \in \mathbb{R}^{n \times n}$ es simétrica ($A^* = A^T = A$), para cualquier par propio $(\lambda, v)$ con $v \in \mathbb{C}^n \setminus \{\mathbf{0}\}$ se cumple:

$$\lambda \lVert v \rVert_2^2 = v^* (\lambda v) = v^* A v = (v^* A v)^* = \bar{\lambda} \lVert v \rVert_2^2 \implies (\lambda - \bar{\lambda})\lVert v \rVert_2^2 = 0$$

Al ser $\lVert v \rVert_2^2 > 0$, resulta $\lambda = \bar{\lambda}$, luego todo autovalor $\lambda$ es real ($\lambda \in \mathbb{R}$) y admite un autovector real $v \in \mathbb{R}^n \setminus \{\mathbf{0}\}$. Evaluando ahora la forma cuadrática $v^T A v$ en dicho autovector:

$$v^T A v = v^T (\lambda v) = \lambda (v^T v) = \lambda \lVert v \rVert_2^2$$

Dado que $A \in \text{SPD}$ y $v \neq \mathbf{0}$, sabemos que $v^T A v > 0$ y $\lVert v \rVert_2^2 > 0$. Despejando $\lambda$:

$$\lambda = \frac{v^T A v}{\lVert v \rVert_2^2} > 0$$

Concluimos que todos los autovalores de $A$ son estrictamente positivos ($\lambda_i > 0$).

3. **Demostración de la ortogonalidad de autovectores para $\lambda_1 \neq \lambda_2$:**

Sean $x_1, x_2 \in \mathbb{R}^n \setminus \{\mathbf{0}\}$ tales que $Ax_1 = \lambda_1 x_1$ y $Ax_2 = \lambda_2 x_2$ con $\lambda_1 \neq \lambda_2$. Utilizando la propiedad de transposición de un producto matricial $(Ax_2)^T = x_2^T A^T$ y la simetría $A^T = A$:

$$\lambda_1 (x_2^T x_1) = x_2^T (\lambda_1 x_1) = x_2^T (A x_1) = (x_2^T A^T) x_1 = (A x_2)^T x_1 = (\lambda_2 x_2)^T x_1 = \lambda_2 (x_2^T x_1)$$

Agrupando ambos términos en un mismo lado de la igualdad:

$$(\lambda_1 - \lambda_2)(x_2^T x_1) = 0$$

Como por hipótesis $\lambda_1 \neq \lambda_2$, el factor $\lambda_1 - \lambda_2$ es distinto de cero, lo que obliga a que $x_2^T x_1 = x_1^T x_2 = 0$. Así, $x_1$ y $x_2$ son **ortogonales**.

## 6.2. Análisis Espectral de Matrices de Gram $A^T A$ 

> [!EXAMPLE] **Ejemplo 2:** Caracterización de Matrices de Gram $A^T A$
> 
> Sea $A \in \mathbb{R}^{m \times n}$ una matriz rectangular real arbitraria ($m \ge n$). Considere la matriz cuadrada $G = A^T A \in \mathbb{R}^{n \times n}$ (denominada **matriz de Gram** de las columnas de $A$):
> 
> 1. Demuestre que $G = A^T A$ es siempre simétrica y semidefinida positiva ($G \in \text{PSD}$).
> 2. Pruebe mediante doble implicación que $G = A^T A$ es estrictamente definida positiva ($G \in \text{SPD}$) si y solo si las $n$ columnas de $A$ son linealmente independientes ($\operatorname{rango}(A) = n$).

El objetivo de este caso de estudio es conectar el concepto de independencia lineal por columnas y núcleo matricial con la generación natural de matrices SPD en problemas reales. La matriz $A^T A$ constituye la pieza central de las ecuaciones normales de mínimos cuadrados ($A^T A x = A^T b$) y de la descomposición en valores singulares (SVD), pues transforma cualquier matriz rectangular $A$ en una matriz cuadrada simétrica cuyos autovalores coinciden con los cuadrados de los valores singulares de $A$.

1. **Demostración de simetría de $G = A^T A$:**

Calculamos la matriz traspuesta de $G$ aplicando la regla $(XY)^T = Y^T X^T$ y la involución $(A^T)^T = A$:

$$G^T = (A^T A)^T = A^T (A^T)^T = A^T A = G$$

Por consiguiente, $G = A^T A$ es siempre una matriz simétrica de orden $n \times n$.

2. **Demostración de semidefinitividad positiva ($G \in \text{PSD}$):**

Tomemos un vector columna arbitrario $x \in \mathbb{R}^n$ y evaluemos la forma cuadrática $x^T G x$. Empleando la asociatividad matricial y la identidad $(Ax)^T = x^T A^T$:

$$x^T G x = x^T (A^T A) x = (x^T A^T)(Ax) = (Ax)^T (Ax) = \lVert Ax \rVert_2^2$$

Dado que la norma euclídea al cuadrado de cualquier vector $y = Ax \in \mathbb{R}^m$ satisface $\lVert y \rVert_2^2 = \sum_{i=1}^m y_i^2 \ge 0$, se verifica que:

$$x^T (A^T A) x = \lVert Ax \rVert_2^2 \ge 0 \qquad \forall x \in \mathbb{R}^n$$

Esto demuestra que $A^T A$ es siempre semidefinida positiva ($A^T A \in \text{PSD}$), sin importar el rango de $A$.

3. **Prueba de equivalencia $A^T A \in \text{SPD} \iff \text{columnas de } A \text{ linealmente independientes}$:**

* **($\Longleftarrow$) Si las columnas de $A$ son linealmente independientes, entonces $A^T A \in \text{SPD}$:** Si las $n$ columnas de $A$ son linealmente independientes, el núcleo de $A$ es trivial ($\ker(A) = \{\mathbf{0}\}$). Para todo vector no nulo $x \in \mathbb{R}^n \setminus \{\mathbf{0}\}$, se cumple $Ax \neq \mathbf{0}$, por lo que su norma euclídea es estrictamente positiva ($\lVert Ax \rVert_2 > 0$). Sustituyendo en la identidad cuadrática anterior:

$$x^T (A^T A) x = \lVert Ax \rVert_2^2 > 0 \qquad \forall x \in \mathbb{R}^n \setminus \{\mathbf{0}\}$$

Como ya probamos que $A^T A$ es simétrica, concluimos que $A^T A \in \text{SPD}$.

* **($\implies$) Si $A^T A \in \text{SPD}$, entonces las columnas de $A$ son linealmente independientes:** Supongamos que $A^T A \in \text{SPD}$ y sea $x \in \ker(A)$ un vector cualquiera tal que $Ax = \mathbf{0}$. Evaluando la forma cuadrática en $x$:

$$x^T (A^T A) x = \lVert Ax \rVert_2^2 = \lVert \mathbf{0} \rVert_2^2 = 0$$

Dado que $A^T A \in \text{SPD}$, el único vector de $\mathbb{R}^n$ en el que la forma cuadrática se anula es el vector nulo, lo que obliga a $x = \mathbf{0}$. En consecuencia, $\ker(A) = \{\mathbf{0}\}$, lo cual equivale por definición a que las columnas de $A$ son linealmente independientes ($\operatorname{rango}(A) = n$).

---

> [!RESOURCES] REFERENCIAS
> - **Burden, Hernández L., Faires, J. D.** *Análisis numérico* (10.ª ed.). Cengage Learning.
> - **De Boor, C.** *A Practical Guide to Splines*. Springer-Verlag.
> - **Hildebrand, F. B.** *Introduction to Numerical Analysis*. Dover Publications.
> - **Powell, M. J. D.** *Approximation Theory and Methods*. Cambridge University Press.
> - **Schultz, M. H.** *Spline Analysis*. Prentice-Hall.