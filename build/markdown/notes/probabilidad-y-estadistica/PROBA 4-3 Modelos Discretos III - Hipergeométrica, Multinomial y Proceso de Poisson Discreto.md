---
created: 2026-05-12T03:01:00
title: Modelos Discretos III - Hipergeométrica, Multinomial y Proceso de Poisson Discreto
semester: 4
subject:
  - "[[PROBA 0-0 Nota Informativa|Probabilidad y Estadística]]"
unit: 4
status: done
---

<h1 id="main-title"  align="center"> Hipergeométrica, Multinomial y Proceso de Poisson Discreto </h1>

> [!TLDR] SÍNTESIS 
> La **distribución Hipergeométrica**, la **distribución Multinomial** y el **proceso de Poisson** extienden la teoría de probabilidad hacia escenarios donde las condiciones de independencia o dicotomía estricta dejan de cumplirse. Estos modelos matemáticos permiten analizar con precisión el muestreo sin reemplazo en poblaciones finitas, la clasificación simultánea en múltiples categorías mutuamente excluyentes y el conteo de eventos raros que ocurren a una tasa promedio constante.

Muchas situaciones cotidianas rompen las condiciones ideales bajo las cuales opera la [[PROBA 4-1 Modelos Discretos I - Distribuciones Uniforme Discreta, Bernoulli y Binomial#3. Distribución Binomial|distribución Binomial]]. En un control de calidad industrial, inspeccionar varias piezas extraídas de una caja cerrada no se realiza devolviendo cada pieza al lote antes de sacar la siguiente: cada extracción modifica la proporción interna de unidades defectuosas disponibles. De manera similar, clasificar productos en tres o más niveles de calidad o contar cuántas llamadas llegan a una central telefónica durante una hora exige herramientas que superan el marco de una cantidad fija de ensayos binarios independientes.

El primer obstáculo surge precisamente al extraer una muestra de un universo cerrado sin reposición. Si se aplicara directamente la fórmula binomial suponiendo que la probabilidad de éxito permanece inalterada tras cada selección, se cometería un error sistemático porque el tamaño de la población y la cantidad de elementos favorables disminuyen con cada extracción. Para modelar con exactitud esta dependencia entre selecciones sucesivas es necesario formular la distribución Hipergeométrica.

# 1. Distribución Hipergeométrica

Cuando se extrae una muestra de tamaño fijo $n$ de una población finita de tamaño $N$ sin reemplazo, los ensayos dejan de ser estadísticamente independientes. Si la población contiene inicialmente $M$ elementos considerados como «éxitos» y $N - M$ elementos considerados como «fracasos», en la primera extracción la probabilidad de obtener un éxito es $\frac{M}{N}$; sin embargo, en la segunda extracción dicha probabilidad pasa a ser $\frac{M - 1}{N - 1}$ si el primer elemento fue un éxito, o $\frac{M}{N - 1}$ si fue un fracaso.

## 1.1. Muestreo sin Reemplazo en Poblaciones Finitas

> [!QUOTE] **Definición Formal 1:** Distribución Hipergeométrica
> 
> Sea $X$ una [[PROBA 3-1 Variables Aleatorias#1. Variable Aleatoria|variable aleatoria discreta]] que contabiliza el número de éxitos obtenidos al extraer una muestra aleatoria de tamaño $n$ **sin reemplazo** de una población finita de tamaño $N$ que contiene $M$ éxitos y $N - M$ fracasos. Se dice que $X$ sigue una **distribución Hipergeométrica** con parámetros $N$, $M$ y $n$, denotada como $X \sim \mathrm{Hipergeométrica}(N; M; n)$.
> 
> - **Parámetros y recorrido:** $N \in \mathbb{N}$, $M \in \{0, 1, \dots, N\}$ y $n \in \{1, 2, \dots, N\}$, con recorrido entero acotado:
> 
> $$\mathbb{R}_X = \big\{\max(0, n - (N - M)), \dots, \min(n, M)\big\}$$
> 
> - **Función de Masa de Probabilidad (FDP):**
> 
> $$p(x) = \mathbb{P}(X = x) = \begin{cases} \dfrac{\dbinom{M}{x}\dbinom{N - M}{n - x}}{\dbinom{N}{n}} & \text{si } x \in \mathbb{R}_X \\ 0 & \text{en otro caso} \end{cases}$$
> 
> - **Función de Distribución Acumulada (FDA):**
> 
> $$F(x) = \mathbb{P}(X \le x) = \begin{cases} 0 & \text{si } x < \max(0, n - (N - M)) \\ \displaystyle\sum_{t=\max(0, n - (N - M))}^{\lfloor x \rfloor} \dfrac{\dbinom{M}{t}\dbinom{N - M}{n - t}}{\dbinom{N}{n}} & \text{si } \max(0, n - (N - M)) \le x < \min(n, M) \\ 1 & \text{si } x \ge \min(n, M) \end{cases}$$

Una variable hipergeométrica funciona exactamente como extraer de golpe un puñado de $n$ metras de una bolsa que contiene $M$ metras rojas y $N - M$ metras azules. Como las $n$ metras se toman sin devolver ninguna a la bolsa, la cantidad de metras rojas que terminan en la mano no puede superar ni el tamaño del puñado $n$ ni el total de metras rojas que había en la bolsa $M$, lo que fija el límite superior del recorrido en $\min(n, M)$. De igual forma, si tomamos más metras que el total de metras azules disponibles ($n > N - M$), es inevitable atrapar al menos $n - (N - M)$ metras rojas, estableciendo el límite inferior $\max(0, n - (N - M))$. Cuando $n \le M$ y $n \le N - M$, el recorrido se simplifica al conjunto habitual $\{0, 1, \dots, n\}$.

## 1.2. Deducción de la FDP

Para construir la [[PROBA 3-1 Variables Aleatorias#2. Función de Densidad de Probabilidad|función de masa de probabilidad]] $p(x)$ sin necesidad de multiplicar probabilidades condicionales a lo largo de múltiples ramas de un árbol, basta observar que seleccionar $n$ elementos sin reemplazo de una población de $N$ objetos distinguibles equivale a elegir un subconjunto desordenado de tamaño $n$ donde todos los subconjuntos posibles tienen exactamente la misma probabilidad.

Aplicamos el [[PROBA 2-1 Espacios de Probabilidad y los Axiomas de Kolmogorov#3. Enfoques Metodológicos de Asignación Probabilística|modelo clásico de Laplace]], definiendo la probabilidad como el cociente entre el número de muestras favorables y el número total de muestras posibles:

1. **Dimensión del espacio muestral ($\lVert \Omega \rVert$):** El número total de maneras distintas de seleccionar una muestra sin orden de $n$ elementos a partir de los $N$ disponibles en la población viene dado por el [[PROBA 1-2 Permutaciones, Variaciones y Combinatoria Avanzada#2. Selecciones sin Orden y Estructura de los Coeficientes Binomiales|coeficiente binomial]]:

$$\lVert \Omega \rVert = \binom{N}{n}$$

2. **Conteo de configuraciones favorables ($\lVert E_x \rVert$):** Para que la muestra contenga exactamente $x$ éxitos, debemos escoger $x$ elementos del grupo de $M$ éxitos disponibles (lo cual puede hacerse de $\binom{M}{x}$ formas) y, simultáneamente, escoger los $n - x$ elementos restantes del grupo de $N - M$ fracasos (lo cual puede hacerse de $\binom{N - M}{n - x}$ formas). Por el principio multiplicativo, el total de muestras favorables es:

$$\lVert E_x \rVert = \binom{M}{x}\binom{N - M}{n - x}$$

3. **Cociente de Laplace:** Dividiendo los casos favorables entre el total de casos equiprobables se obtiene directamente la FDP hipergeométrica:

$$p(x) = \frac{\lVert E_x \rVert}{\lVert \Omega \rVert} = \frac{\dbinom{M}{x}\dbinom{N - M}{n - x}}{\dbinom{N}{n}}$$

> [!QUESTION] Identidad de Vandermonde y Normalización de la FDP
> 
> La suma de las probabilidades hipergeométricas sobre todo el recorrido $\mathbb{R}_X$ es igual a la unidad gracias a la **identidad combinatoria de Vandermonde**:
> 
> $$\sum_{x \in \mathbb{R}_X} \binom{M}{x}\binom{N - M}{n - x} = \binom{N}{n}$$
> 
> Esta identidad refleja que particionar una población de tamaño $N$ en dos subgrupos de tamaños $M$ y $N - M$ y contar todas las formas de elegir $n$ elementos repartidos entre ambos subgrupos reconstruye el total exacto de subconjuntos $\binom{N}{n}$.

## 1.3. Deducción de la Esperanza Matemática

Para determinar el valor esperado de $X \sim \mathrm{Hipergeométrica}(N; M; n)$ sin manipular factoriales combinatorios complejos, representamos la variable total como la suma de $n$ variables indicadoras binarias asociadas a cada posición de extracción:

$$X = \sum_{i=1}^{n} X_i, \quad \text{donde } X_i = \begin{cases} 1 & \text{si el } i\text{-ésimo elemento extraído es un éxito} \\ 0 & \text{si el } i\text{-ésimo elemento extraído es un fracaso} \end{cases}$$

Aunque las variables $X_1, X_2, \dots, X_n$ **no son independientes**, la simetría del muestreo aleatorio garantiza que, antes de observar ningún resultado, cualquier posición $i$ de la muestra tiene exactamente la misma probabilidad marginal de recibir uno de los $M$ éxitos de la población:

$$\mathbb{P}(X_i = 1) = \frac{M}{N} \implies \mathbb{E}[X_i] = 1 \cdot \frac{M}{N} + 0 \cdot \left(1 - \frac{M}{N}\right) = \frac{M}{N} \quad \forall i \in \{1, \dots, n\}$$

Aplicamos ahora la propiedad de [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#1. Esperanza Matemática|linealidad de la esperanza]] (la cual se cumple siempre para cualquier suma de variables aleatorias, sin importar si son dependientes o independientes):

$$\mathbb{E}[X] = \mathbb{E}\left[\sum_{i=1}^{n} X_i\right] = \sum_{i=1}^{n} \mathbb{E}[X_i] = \sum_{i=1}^{n} \frac{M}{N} = n\left(\frac{M}{N}\right)$$

En consecuencia, el número promedio esperado de éxitos en una muestra sin reemplazo coincide exactamente con el de una distribución Binomial de parámetro $p = \frac{M}{N}$.

## 1.4. Deducción de la Varianza

A diferencia de la esperanza, la [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#3. Medidas de Dispersión y Escalamiento|varianza]] sí se ve afectada por la dependencia entre extracciones. Al aplicar el operador varianza sobre la suma de las variables indicadoras $X = \sum_{i=1}^{n} X_i$, debemos incluir las covarianzas entre todos los pares distintos de extracciones ($i \neq j$):

$$\mathrm{Var}(X) = \mathrm{Var}\left(\sum_{i=1}^{n} X_i\right) = \sum_{i=1}^{n} \mathrm{Var}(X_i) + 2\sum_{1 \le i < j \le n} \mathrm{Cov}(X_i, X_j)$$

1. **Varianza individual de cada extracción:** Cada indicadora sigue marginalmente una distribución de Bernoulli con parámetro $p = \frac{M}{N}$, por lo que:

$$\mathrm{Var}(X_i) = \left(\frac{M}{N}\right)\left(1 - \frac{M}{N}\right)$$

2. **Covarianza entre dos extracciones distintas ($i \neq j$):** Calculamos primero el producto esperado $\mathbb{E}[X_i X_j] = \mathbb{P}(X_i = 1 \cap X_j = 1)$ aplicando la [[PROBA 2-2 Probabilidad Condicional#3. Ley Multiplicativa de la Probabilidad|ley multiplicativa]]:

$$\mathbb{E}[X_i X_j] = \mathbb{P}(X_i = 1)\,\mathbb{P}(X_j = 1 \mid X_i = 1) = \left(\frac{M}{N}\right)\left(\frac{M - 1}{N - 1}\right)$$

Restamos el producto de las esperanzas marginales $\mathbb{E}[X_i]\mathbb{E}[X_j] = \left(\frac{M}{N}\right)^2$ para obtener la covarianza:

$$\mathrm{Cov}(X_i, X_j) = \frac{M(M - 1)}{N(N - 1)} - \frac{M^2}{N^2} = \frac{M}{N}\left(\frac{N(M - 1) - M(N - 1)}{N(N - 1)}\right) = -\frac{M(N - M)}{N^2(N - 1)}$$

$$\mathrm{Cov}(X_i, X_j) = -\frac{1}{N - 1}\left(\frac{M}{N}\right)\left(1 - \frac{M}{N}\right)$$

3. **Agrupación de términos y factor de corrección:** Dado que existen exactamente $\binom{n}{2} = \frac{n(n - 1)}{2}$ pares distintos $(i, j)$ con $i < j$, sustituimos ambas expresiones en la ecuación de la varianza total:

$$\mathrm{Var}(X) = n\left(\frac{M}{N}\right)\left(1 - \frac{M}{N}\right) + 2 \cdot \frac{n(n - 1)}{2}\left[-\frac{1}{N - 1}\left(\frac{M}{N}\right)\left(1 - \frac{M}{N}\right)\right]$$

Factorizamos $n\left(\frac{M}{N}\right)\left(1 - \frac{M}{N}\right)$ y simplificamos el paréntesis resultante:

$$\mathrm{Var}(X) = n\left(\frac{M}{N}\right)\left(1 - \frac{M}{N}\right)\left(1 - \frac{n - 1}{N - 1}\right) = n\left(\frac{M}{N}\right)\left(1 - \frac{M}{N}\right)\left(\frac{N - n}{N - 1}\right)$$

El término multiplicativo $\frac{N - n}{N - 1}$ recibe el nombre de Factor de Corrección por Población Finita (FCPF). Como $n \ge 1$, este factor es siempre menor o igual a $1$, lo que demuestra que muestrear sin reemplazo reduce la incertidumbre en comparación con el muestreo con reemplazo: en el caso extremo en que se inspecciona toda la población ($n = N$), el factor se anula ($\frac{N - N}{N - 1} = 0$) y la varianza cae a cero porque ya no queda azar alguno. Por el contrario, cuando la población es muy grande respecto a la muestra ($N \to \infty$, en la práctica $n/N \le 0.05$), el factor tiende a $1$ y la distribución Hipergeométrica converge hacia $\mathrm{Binomial}(n; p = M/N)$.

![[PROBA 4-3 Modelos Discretos III - Hipergeométrica, Multinomial y Proceso de Poisson Discreto - Comparación de la FDP de la Hipergeométrica con la Binomial.webp]]

> [!EXAMPLE] **Ejemplo 1:** Inspección de Calidad en un Lote Cerrado sin Reemplazo
> 
> De un lote cerrado de $N = 20$ piezas mecánicas fabricadas en un taller, se sabe que $M = 5$ presentan un defecto de calibración y las $15$ restantes están en perfecto estado. Si un inspector selecciona $n = 4$ piezas al azar sin reemplazo para verificar el lote, calcule la probabilidad de elegir exactamente $2$ piezas defectuosas y evalúe el efecto del factor de corrección por población finita en la varianza en comparación con un muestreo con reemplazo.

En este ejercicio aplicamos la distribución Hipergeométrica a un problema clásico de inspección de calidad sobre una población pequeña y cerrada. Dado que las cuatro piezas se retiran sin devolverse al lote antes de la siguiente extracción, la composición de piezas defectuosas cambia en cada paso, invalidando el modelo binomial.

Lo que se busca es evaluar primero la probabilidad puntual $\mathbb{P}(X = 2)$ mediante el cociente de coeficientes binomiales de Laplace, y luego calcular tanto el factor de corrección por población finita como la varianza exacta, contrastándola con la dispersión que tendría el mismo experimento si las piezas se reintegraran tras cada revisión.

1. Definimos la variable aleatoria $X =$ «cantidad de piezas defectuosas en la muestra de $4$ unidades», establecemos el modelo $X \sim \mathrm{Hipergeométrica}(N = 20; M = 5; n = 4)$ sobre el recorrido $\mathbb{R}_X = \{0, 1, 2, 3, 4\}$, y planteamos la FDP en $x = 2$.

$$p(2) = \mathbb{P}(X = 2) = \frac{\dbinom{5}{2}\dbinom{20 - 5}{4 - 2}}{\dbinom{20}{4}} = \frac{\dbinom{5}{2}\dbinom{15}{2}}{\dbinom{20}{4}}$$

2. Desarrollamos individualmente los tres coeficientes combinatorios que conforman los casos favorables y el espacio muestral total.

$$\binom{5}{2} = \frac{5 \cdot 4}{2 \cdot 1} = 10, \qquad \binom{15}{2} = \frac{15 \cdot 14}{2 \cdot 1} = 105, \qquad \binom{20}{4} = \frac{20 \cdot 19 \cdot 18 \cdot 17}{4 \cdot 3 \cdot 2 \cdot 1} = 4\,845$$

3. Sustituimos los valores combinatorios y simplificamos la fracción resultante para obtener la probabilidad exacta de hallar dos piezas defectuosas.

$$p(2) = \frac{10 \cdot 105}{4\,845} = \frac{1\,050}{4\,845} = \frac{70}{323} \approx 0.2167 \quad (21.67\%)$$

4. Calculamos la esperanza matemática $\mathbb{E}[X]$ y evaluamos el Factor de Corrección por Población Finita (FCPF), observando que como la muestra representa el $20\%$ del lote ($n/N = 4/20 = 0.20 > 0.05$), el ajuste tiene un impacto significativo.

$$\mathbb{E}[X] = n\left(\frac{M}{N}\right) = 4\left(\frac{5}{20}\right) = 1\text{ pieza defectuosa}$$

$$\mathrm{FCPF} = \frac{N - n}{N - 1} = \frac{20 - 4}{20 - 1} = \frac{16}{19} \approx 0.8421$$

5. Calculamos la varianza exacta $\mathrm{Var}(X)$ multiplicando la varianza binomial equivalente ($p = M/N = 0.25$) por el factor de corrección, comprobando que el muestreo sin reemplazo reduce la varianza en un $15.79\%$ (pasando de $0.75$ a $\approx 0.6316$).

$$\mathrm{Var}(X) = 4\left(\frac{5}{20}\right)\left(1 - \frac{5}{20}\right)\left(\frac{16}{19}\right) = 4(0.25)(0.75)\left(\frac{16}{19}\right) = \frac{3}{4} \cdot \frac{16}{19} = \frac{12}{19} \approx 0.6316$$

# 2. Distribución Multinomial

Tanto la distribución Binomial como la Hipergeométrica dividen los resultados posibles de cada observación en una dicotomía estricta: éxito o fracaso. Sin embargo, en muchos experimentos cotidianos cada ensayo independiente puede desembocar en una de $m$ categorías distintas y mutuamente excluyentes ($m \ge 2$), como clasificar artículos producidos en «óptimos», «con defecto leve» o «descartables», o registrar el medio de transporte elegido por cada pasajero de una muestra. Para modelar simultáneamente el conteo de frecuencias de todas estas categorías se introduce la distribución Multinomial.

## 2.1. Generalización Multivariada del Modelo Binomial

> [!QUOTE] **Definición Formal 2:** Distribución Multinomial
> 
> Sea $\mathbf{X} = (X_1, X_2, \dots, X_m)$ un vector aleatorio discreto de dimensión $m$, donde cada componente $X_i$ contabiliza el número de veces que ocurre la categoría $i$ al realizar $n$ ensayos independientes e idénticamente distribuidos, cada uno con $m$ resultados posibles mutuamente excluyentes y colectivamente exhaustivos. Se dice que $\mathbf{X}$ sigue una **distribución Multinomial** con parámetros $n$ y $(q_1, q_2, \dots, q_m)$, denotada como $\mathbf{X} \sim \mathrm{Multinomial}(n; q_1, \dots, q_m)$.
> 
> - **Parámetros y restricciones:** $n \in \mathbb{N}$ y $q_i \in (0, 1)$ para todo $i \in \{1, \dots, m\}$ sujetos a $\sum_{i=1}^{m} q_i = 1$. El soporte del vector aleatorio está formado por todas las $m$-tuplas de enteros no negativos que suman $n$:
> 
> $$\mathbb{R}_{\mathbf{X}} = \left\{(x_1, x_2, \dots, x_m) \in \mathbb{Z}_{\ge 0}^m \;\middle\vert{}\; \sum_{i=1}^{m} x_i = n\right\}$$
> 
> - **Función de Masa de Probabilidad Conjunta (FDP):**
> 
> $$p(x_1,\dots, x_m) = \mathbb{P}(X_1 = x_1,\dots, X_m = x_m) = \begin{cases} \dfrac{n!}{x_1!\,x_2!\cdots x_m!} q_1^{x_1} \cdots q_m^{x_m} & \text{si } (x_1, \dots, x_m) \in \mathbb{R}_{\mathbf{X}} \\ 0 & \text{en otro caso} \end{cases}$$
> 
> 

Una distribución Multinomial equivale a lanzar $n$ veces consecutivas un dado de $m$ caras posiblemente cargado, donde la cara $i$ tiene probabilidad constante $q_i$ de salir en cada lanzamiento, y anotar al final cuántas veces apareció cada una de las $m$ caras.

La deducción de su FDP conjunta sigue exactamente la misma lógica combinatoria del modelo binomial:

1. **Probabilidad de una secuencia ordenada específica:** Por la [[PROBA 2-2 Probabilidad Condicional#2. Independencia Estadística|independencia estadística]] de los $n$ ensayos, cualquier secuencia ordenada que contenga $x_1$ resultados de la primera categoría, $x_2$ de la segunda, y así hasta $x_m$ de la última tiene probabilidad conjunta $q_1^{x_1} q_2^{x_2} \cdots q_m^{x_m}$.

2. **Multiplicidad de reordenamientos:** El número total de secuencias distinguibles que comparten exactamente esas frecuencias $(x_1, x_2, \dots, x_m)$ viene dado por el [[PROBA 1-2 Permutaciones, Variaciones y Combinatoria Avanzada#3. Agrupamientos con Repetición y Restricciones de Identidad|coeficiente multinomial]] $\binom{n}{x_1, x_2, \dots, x_m} = \frac{n!}{x_1!\,x_2!\cdots x_m!}$.

Además, el teorema multinomial del álgebra garantiza que la suma de $p(x_1, \dots, x_m)$ sobre todas las particiones enteras $\sum_{i=1}^m x_i = n$ iguala a $(q_1 + q_2 + \dots + q_m)^n = 1^n = 1$, validando la normalización de la FDP. Nótese que cuando $m = 2$, fijar $X_1 = x$ obliga a que $X_2 = n - x$ y $q_2 = 1 - q_1$, reduciendo la fórmula exactamente a la distribución $\mathrm{Binomial}(n; q_1)$.

## 2.2. Distribuciones Marginales, Esperanzas y Covarianza Negativa

Si en un experimento multinomial centramos nuestra atención únicamente en una categoría específica $i$ (etiquetándola como «éxito» con probabilidad $q_i$) y agrupamos las restantes $m - 1$ categorías en una sola clase complementaria («fracaso» con probabilidad $1 - q_i$), la variable individual $X_i$ sigue exactamente una distribución $\mathrm{Binomial}(n; q_i)$. En consecuencia, sus momentos marginales son inmediatos:

$$\mathbb{E}[X_i] = n q_i, \qquad \mathrm{Var}(X_i) = n q_i (1 - q_i) \quad \forall i \in \{1, 2, \dots, m\}$$

Sin embargo, las componentes del vector $(X_1, \dots, X_m)$ no son independientes entre sí, pues están atadas por la restricción lineal $\sum_{i=1}^m X_i = n$. Si en una muestra de $10$ lanzamientos una categoría aparece más veces de lo esperado, inevitablemente deja menos intentos disponibles para las demás categorías, generando una covarianza negativa entre cualquier par de variables distintas $X_i$ y $X_j$ ($i \neq j$).

Para demostrar analíticamente el valor exacto de $\mathrm{Cov}(X_i, X_j)$, agrupamos las categorías $i$ y $j$ en un evento combinado cuya probabilidad por ensayo es $q_i + q_j$. La suma $X_i + X_j$ contabiliza cuántas veces ocurre cualquiera de ambas categorías en los $n$ ensayos independientes, por lo que $X_i + X_j \sim \mathrm{Binomial}(n; q_i + q_j)$ y su varianza es:

$$\mathrm{Var}(X_i + X_j) = n(q_i + q_j)\big(1 - q_i - q_j\big)$$

Por otra parte, la identidad general de la varianza de una suma de dos variables aleatorias establece que:

$$\mathrm{Var}(X_i + X_j) = \mathrm{Var}(X_i) + \mathrm{Var}(X_j) + 2\,\mathrm{Cov}(X_i, X_j)$$

Igualamos ambas expresiones y despejamos $2\,\mathrm{Cov}(X_i, X_j)$ sustituyendo las varianzas binomiales marginales:

$$2\,\mathrm{Cov}(X_i, X_j) = n(q_i + q_j)(1 - q_i - q_j) - n q_i(1 - q_i) - n q_j(1 - q_j)$$

Expandimos los productos algebraicos dentro del corchete y cancelamos los términos cuadráticos $q_i^2$ y $q_j^2$ junto con los lineales $q_i$ y $q_j$:

$$2\,\mathrm{Cov}(X_i, X_j) = n\Big[\big(q_i + q_j - q_i^2 - 2q_i q_j - q_j^2\big) - \big(q_i - q_i^2\big) - \big(q_j - q_j^2\big)\Big] = -2n q_i q_j$$

Dividiendo ambos miembros entre $2$ se obtiene la estructura de covarianza negativa del modelo Multinomial:

$$\mathrm{Cov}(X_i, X_j) = -n q_i q_j \quad (\text{para todo } i \neq j)$$

> [!EXAMPLE] **Ejemplo 2:** Clasificación de Calidad en una Muestra de Producción
> 
> En una planta embotelladora, cada botella inspeccionada al final de la línea de envasado se clasifica de manera independiente en una de tres categorías mutuamente excluyentes: «óptima» ($q_1 = 0.70$), «con defecto estético en la etiqueta» ($q_2 = 0.20$) o «con defecto estructural» ($q_3 = 0.10$). Si se revisa una muestra aleatoria de $n = 10$ botellas, calcule la probabilidad de obtener exactamente $6$ botellas óptimas, $3$ con defecto estético y $1$ con defecto estructural, y determine la covarianza entre la cantidad de botellas con defecto estético y la cantidad con defecto estructural.

En este ejercicio modelamos un experimento de inspección donde cada unidad evaluada admite tres clasificaciones posibles con probabilidades constantes a lo largo de la muestra. Dado que el tamaño de la muestra está fijado en $n = 10$ y se busca conocer la probabilidad de observar un reparto específico entre las tres categorías simultáneamente, corresponde aplicar la distribución Multinomial.

Adicionalmente, el problema pide cuantificar la covarianza entre los dos tipos de defectos para comprobar cómo la restricción de tamaño fijo de la muestra impone una correlación negativa entre las frecuencias observadas de distintas categorías.

1. Definimos el vector aleatorio $\mathbf{X} = (X_1, X_2, X_3) \sim \mathrm{Multinomial}(n = 10; q_1 = 0.70, q_2 = 0.20, q_3 = 0.10)$, verificamos que $x_1 + x_2 + x_3 = 6 + 3 + 1 = 10$, y planteamos la FDP conjunta en $(6, 3, 1)$.

$$p(6, 3, 1) = \mathbb{P}(X_1 = 6, X_2 = 3, X_3 = 1) = \frac{10!}{6!\,3!\,1!}(0.70)^6(0.20)^3(0.10)^1$$

2. Calculamos el coeficiente multinomial simplificando los factoriales y evaluamos cada una de las potencias de probabilidad.

$$\frac{10!}{6!\,3!\,1!} = \frac{10 \cdot 9 \cdot 8 \cdot 7}{3 \cdot 2 \cdot 1} = 840, \qquad (0.70)^6 = 0.117649, \qquad (0.20)^3 = 0.008, \qquad (0.10)^1 = 0.10$$

3. Multiplicamos todos los factores para obtener la probabilidad conjunta exacta de observar dicha combinación de frecuencias en la muestra.

$$p(6, 3, 1) = 840 \cdot (0.117649) \cdot (0.008) \cdot (0.10) \approx 0.0791 \quad (7.91\%)$$

4. Aplicamos la fórmula de covarianza multinomial $\mathrm{Cov}(X_i, X_j) = -n q_i q_j$ entre las categorías de defecto estético ($X_2$) y defecto estructural ($X_3$), confirmando su dependencia lineal negativa.

$$\mathrm{Cov}(X_2, X_3) = -n q_2 q_3 = -10(0.20)(0.10) = -0.20$$

# 3. Distribución de Poisson y Proceso de Poisson Discreto

En los modelos anteriores el experimento estaba estructurado alrededor de una cantidad conocida de ensayos discretos ($n$). Sin embargo, muchos fenómenos cotidianos consisten en contar cuántas veces ocurre un evento aislado a lo largo de un soporte continuo, como el número de llamadas recibidas en una central telefónica durante una hora, la cantidad de clientes que llegan a una taquilla bancaria en quince minutos o el número de imperfecciones en un metro cuadrado de tela. En estos escenarios no existe un parámetro $n$ natural de «intentos realizados», sino únicamente una tasa promedio constante $\lambda$ de ocurrencias por unidad de tiempo, longitud o área.

## 3.1. Deducción Analítica como Límite de la Distribución Binomial

Para construir el modelo matemático de este conteo continuo, dividimos un intervalo de observación (por ejemplo, una unidad de tiempo) en $n$ subintervalos idénticos tan breves que la probabilidad de que ocurran dos o más eventos en un mismo subintervalo sea despreciable. Si la tasa promedio total esperada en el intervalo completo es constante e igual a $\lambda > 0$, cada subintervalo funciona como un ensayo de Bernoulli con probabilidad de éxito $q = \frac{\lambda}{n}$, de modo que el número total de eventos sigue aproximadamente una distribución $\mathrm{Binomial}(n; q = \lambda/n)$.

Al hacer que la partición temporal sea infinitamente fina ($n \to \infty$), la probabilidad individual $q = \frac{\lambda}{n} \to 0$ mientras el producto $nq = \lambda$ permanece constante. Evaluamos el límite de la FDP binomial para un número fijo de $x$ ocurrencias ($x \in \{0, 1, 2, \dots\}$):

$$p(x) = \lim_{n \to \infty} \binom{n}{x} q^x (1 - q)^{n - x} = \lim_{n \to \infty} \frac{n!}{x!(n - x)!} \left(\frac{\lambda}{n}\right)^x \left(1 - \frac{\lambda}{n}\right)^{n - x}$$

1. **Reorganización algebraica:** Expandimos $\frac{n!}{(n - x)!} = n(n - 1)(n - 2)\cdots(n - x + 1)$ (que contiene exactamente $x$ factores), agrupamos cada uno de esos $x$ factores con una potencia de $\frac{1}{n}$ proveniente de $\frac{\lambda^x}{n^x}$, y separamos el término exponencial en dos potencias:

$$p(x) = \frac{\lambda^x}{x!} \lim_{n \to \infty} \left[ \frac{n}{n} \cdot \frac{n - 1}{n} \cdot \frac{n - 2}{n} \cdots \frac{n - x + 1}{n} \right] \cdot \left(1 - \frac{\lambda}{n}\right)^n \cdot \left(1 - \frac{\lambda}{n}\right)^{-x}$$

2. **Evaluación paso a paso de los tres límites:** Dado que $x$ es una constante fija mientras $n \to \infty$:

* Cada fracción en el primer bloque converge a la unidad: $\lim_{n \to \infty} \left(1 - \frac{k}{n}\right) = 1$ para todo $k \in \{0, 1, \dots, x - 1\}$.
* El segundo bloque corresponde a la definición clásica de la función exponencial de Euler: $\lim_{n \to \infty} \left(1 - \frac{\lambda}{n}\right)^n = e^{-\lambda}$.
* El tercer bloque converge a uno al tender $\frac{\lambda}{n} \to 0$: $\lim_{n \to \infty} \left(1 - \frac{\lambda}{n}\right)^{-x} = 1^{-x} = 1$.


3. **Consolidación de la fórmula límite:** Sustituyendo los tres límites obtenemos la función de masa de probabilidad de Poisson:

$$\lim_{\substack{n \to \infty \\ q \to 0, \, nq=\lambda}} \binom{n}{x} q^x (1 - q)^{n - x} = \frac{\lambda^x}{x!} \cdot (1) \cdot e^{-\lambda} \cdot (1) = \frac{e^{-\lambda} \lambda^x}{x!}$$

## 3.2. Formulación Paramétrica y Proceso de Poisson Discreto

> [!QUOTE] **Definición Formal 3:** Distribución de Poisson
> 
> Sea $X$ una variable aleatoria discreta que contabiliza el número de ocurrencias de un evento independiente que sucede a una tasa promedio constante $\lambda > 0$ en un intervalo continuo fijado. Se dice que $X$ sigue una **distribución de Poisson** con parámetro $\lambda$, denotada como $X \sim \mathrm{Poisson}(\lambda)$.
> 
> - **Parámetro y recorrido:** $\lambda \in \mathbb{R}^+$ ($\lambda > 0$), y recorrido infinito numerable sobre los enteros no negativos:
> 
> $$\mathbb{R}_X = \{0, 1, 2, 3, \dots\} = \mathbb{N}_0$$
> 
> - **Función de Masa de Probabilidad (FDP):**
> 
> $$p(x) = \mathbb{P}(X = x) = \begin{cases} \dfrac{e^{-\lambda} \lambda^x}{x!} & \text{si } x \in \{0, 1, 2, \dots\} \\ 0 & \text{en otro caso} \end{cases}$$
> 
> - **Función de Distribución Acumulada (FDA):**
> 
> $$F(x) = \mathbb{P}(X \le x) = \begin{cases} 0 & \text{si } x < 0 \\ e^{-\lambda} \displaystyle\sum_{t=0}^{\lfloor x \rfloor} \frac{\lambda^t}{t!} & \text{si } x \ge 0 \end{cases}$$

La validez de $p(x)$ como función de masa legítima queda confirmada recordando la expansión en serie de Maclaurin de la función exponencial $e^{\lambda} = \sum_{x=0}^{\infty} \frac{\lambda^x}{x!}$:

$$\sum_{x=0}^{\infty} p(x) = \sum_{x=0}^{\infty} \frac{e^{-\lambda} \lambda^x}{x!} = e^{-\lambda} \sum_{x=0}^{\infty} \frac{\lambda^x}{x!} = e^{-\lambda} \cdot e^{\lambda} = 1$$

Cuando el fenómeno se observa a lo largo de un soporte continuo de magnitud variable $T$ (como un lapso de $T$ horas, una longitud de $T$ metros o un área de $T$ hectáreas) bajo una tasa unitaria constante $\lambda_0$ de ocurrencias por unidad de medida, se configura un Proceso de Poisson homogéneo. En este marco, la variable aleatoria $W =$ «cantidad total de ocurrencias en el intervalo $[0, T]$» sigue una distribución $W \sim \mathrm{Poisson}(\lambda = \lambda_0 T)$, ajustando linealmente el parámetro a la escala observada.

Asimismo, la distribución de Poisson es la única distribución discreta con la propiedad reproductiva (o regenerativa): si $X_1, X_2, \dots, X_k$ son variables aleatorias independientes tales que $X_i \sim \mathrm{Poisson}(\lambda_i)$, entonces su suma $S = \sum_{i=1}^k X_i$ sigue también una distribución de Poisson con parámetro igual a la suma de las tasas individuales, $S \sim \mathrm{Poisson}\left(\sum_{i=1}^k \lambda_i\right)$.

![[PROBA 4-3 Modelos Discretos III - Hipergeométrica, Multinomial y Proceso de Poisson Discreto - Evolución de la FDP de Poisson y su Aproximación a la Binomial.webp]]

## 3.3. Demostración de la Propiedad de Identidad de Momentos

Una característica analítica distintiva de la distribución de Poisson es que su esperanza matemática y su varianza son exactamente iguales al parámetro $\lambda$. Ambos resultados se demuestran explotando la expansión de Maclaurin de $e^\lambda$.

### 3.3.1. Demostración de la Esperanza Matemática

Partimos de la definición formal de [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#1. Esperanza Matemática|esperanza matemática]] discreta sobre todo el recorrido $\mathbb{R}_X = \{0, 1, 2, \dots\}$:

$$\mathbb{E}[X] = \sum_{x=0}^{\infty} x \cdot p(x) = \sum_{x=0}^{\infty} x \frac{e^{-\lambda} \lambda^x}{x!}$$

Observamos que el primer sumando correspondiente a $x = 0$ es nulo ($0 \cdot p(0) = 0$), por lo que podemos iniciar la sumatoria en $x = 1$. Para todo $x \ge 1$, aplicamos la identidad factorial $x! = x(x - 1)!$ para simplificar el factor $x$ del numerador con el denominador:

$$\mathbb{E}[X] = \sum_{x=1}^{\infty} x \frac{e^{-\lambda} \lambda^x}{x(x - 1)!} = \sum_{x=1}^{\infty} \frac{e^{-\lambda} \lambda^x}{(x - 1)!}$$

Extraemos los factores constantes $e^{-\lambda}$ y una potencia $\lambda$ fuera de la sumatoria:

$$\mathbb{E}[X] = \lambda e^{-\lambda} \sum_{x=1}^{\infty} \frac{\lambda^{x - 1}}{(x - 1)!}$$

Realizamos el cambio de índice $t = x - 1$ (de modo que cuando $x = 1$, $t = 0$) y reconocemos la serie de Maclaurin de $e^\lambda$:

$$\mathbb{E}[X] = \lambda e^{-\lambda} \sum_{t=0}^{\infty} \frac{\lambda^t}{t!} = \lambda e^{-\lambda} \cdot e^{\lambda} = \lambda$$

### 3.3.2. Demostración de la Varianza

Para hallar la varianza mediante el [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#3. Medidas de Dispersión y Escalamiento|teorema de König]], calculamos primero el segundo momento factorial $\mathbb{E}[X(X - 1)]$, dado que los términos correspondientes a $x = 0$ y $x = 1$ se anulan idénticamente:

$$\mathbb{E}[X(X - 1)] = \sum_{x=0}^{\infty} x(x - 1) \frac{e^{-\lambda} \lambda^x}{x!} = \sum_{x=2}^{\infty} x(x - 1) \frac{e^{-\lambda} \lambda^x}{x(x - 1)(x - 2)!}$$

Simplificamos $x(x - 1)$ y extraemos las constantes $\lambda^2 e^{-\lambda}$ fuera de la sumatoria:

$$\mathbb{E}[X(X - 1)] = \lambda^2 e^{-\lambda} \sum_{x=2}^{\infty} \frac{\lambda^{x - 2}}{(x - 2)!}$$

Aplicamos el cambio de variable $u = x - 2$ para devolver el índice inicial a cero y sustituimos la serie de Maclaurin $\sum_{u=0}^{\infty} \frac{\lambda^u}{u!} = e^\lambda$:

$$\mathbb{E}[X(X - 1)] = \lambda^2 e^{-\lambda} \sum_{u=0}^{\infty} \frac{\lambda^u}{u!} = \lambda^2 e^{-\lambda} \cdot e^{\lambda} = \lambda^2$$

Expandimos $\mathbb{E}[X(X - 1)] = \mathbb{E}[X^2] - \mathbb{E}[X]$ para despejar el segundo momento ordinario $\mathbb{E}[X^2]$:

$$\mathbb{E}[X^2] = \mathbb{E}[X(X - 1)] + \mathbb{E}[X] = \lambda^2 + \lambda$$

Finalmente, aplicamos el teorema de König restando el cuadrado de la esperanza matemática ($\mathbb{E}[X] = \lambda$):

$$\mathrm{Var}(X) = \mathbb{E}[X^2] - \big(\mathbb{E}[X]\big)^2 = (\lambda^2 + \lambda) - \lambda^2 = \lambda$$

Queda así demostrada la identidad fundamental $\mathbb{E}[X] = \mathrm{Var}(X) = \lambda$: a medida que crece la tasa promedio de ocurrencias de un proceso de Poisson, la dispersión alrededor de dicha media aumenta en exactamente la misma proporción.

> [!EXAMPLE] **Ejemplo 3:** Reemplazo Continuo de Bombillas en un Proceso de Poisson
> En una instalación industrial, cada bombilla funciona de manera continua e ininterrumpida hasta que se quema, siendo reemplazada inmediatamente por otra nueva e idéntica. La vida útil de cada bombilla sigue una distribución continua con tiempo esperado entre fallos de $1\,200\text{ horas}$ (equivalente a $\frac{5}{3}\text{ meses}$ asumiendo meses de $30\text{ días}$), generando un proceso de Poisson homogéneo. Sea $Y$ la cantidad de bombillas reemplazadas en un lapso de $T = 5\text{ meses}$. Determine el parámetro $\lambda$ de la distribución de $Y$, la probabilidad de usar $2$ bombillas o menos en esos $5\text{ meses}$, y la probabilidad de requerir más de $2$ bombillas.

En este caso clásico extraído de la guía de clase analizamos un proceso de conteo de eventos (fallos de bombillas) a lo largo de un intervalo temporal continuo. Dado que cada bombilla quemada se sustituye al instante y los fallos ocurren de forma independiente a una tasa unitaria constante, el número de reemplazos acumulados en una ventana de tiempo fija sigue una distribución de Poisson.

Lo que se busca es transformar primero el tiempo promedio entre ocurrencias en una tasa unitaria mensual, escalar dicha tasa al horizonte de $5\text{ meses}$ para fijar el parámetro $\lambda$, y evaluar posteriormente la función de distribución acumulada en $y = 2$ junto con su complemento.

1. Calculamos la tasa unitaria de reemplazos $\lambda_0$ (en bombillas por mes) como el inverso del tiempo esperado de duración de una bombilla ($\frac{5}{3}\text{ meses}$), y multiplicamos por $T = 5\text{ meses}$ para obtener el parámetro $\lambda$ del modelo $Y \sim \mathrm{Poisson}(\lambda = 3)$.

$$\lambda_0 = \frac{1}{\frac{5}{3}\text{ meses}} = \frac{3}{5}\text{ bombillas/mes} \implies \lambda = \lambda_0 \cdot T = \left(\frac{3}{5}\right)(5) = 3\text{ bombillas}$$

2. Planteamos la probabilidad de utilizar $2$ bombillas o menos ($\mathbb{P}(Y \le 2)$) como la suma de las probabilidades puntuales en $y = 0$, $y = 1$ y $y = 2$ mediante la FDP de Poisson con $\lambda = 3$.

$$\mathbb{P}(Y \le 2) = F(2) = p(0) + p(1) + p(2) = \frac{e^{-3} 3^0}{0!} + \frac{e^{-3} 3^1}{1!} + \frac{e^{-3} 3^2}{2!}$$

3. Evaluamos numéricamente cada término factorial y efectuamos la suma para obtener la probabilidad acumulada.

$$\mathbb{P}(Y \le 2) = e^{-3}\left(1 + 3 + \frac{9}{2}\right) = 8.5\,e^{-3} \approx 8.5 \cdot (0.049787) \approx 0.4232 \quad (42.32\%)$$

4. Aplicamos la [[PROBA 2-1 Espacios de Probabilidad y los Axiomas de Kolmogorov#2. La Función Probabilística|regla del complemento]] para hallar la probabilidad de que se consuman más de $2$ bombillas durante los $5\text{ meses}$.

$$\mathbb{P}(Y > 2) = 1 - \mathbb{P}(Y \le 2) \approx 1 - 0.4232 = 0.5768 \quad (57.68\%)$$

# 4. Síntesis Comparativa

Las distribuciones Hipergeométrica, Multinomial y de Poisson extienden el análisis discreto cuando se abandona la independencia entre extracciones, la dicotomía de dos resultados o el conteo sobre un número finito de ensayos. Antes de contrastarlas en detalle, conviene destacar tres relaciones estructurales clave:

- **Reducciones y simetría combinatoria en la Hipergeométrica:** Cuando se extrae una muestra de tamaño $n = 1$, la distribución Hipergeométrica colapsa en un ensayo de $\mathrm{Bernoulli}(q = M/N)$. Asimismo, la FDP hipergeométrica es invariante si se intercambian el tamaño de la muestra $n$ y el total de éxitos poblacionales $M$: $\mathbb{P}(X = x \mid N, M, n) = \mathbb{P}(X = x \mid N, n, M)$.

- **Reducción de la Multinomial a la Binomial:** Cuando el número de categorías se restringe a $m = 2$, fijar $X_1 = x$ obliga a que $X_2 = n - x$ y $q_2 = 1 - q_1$, reduciendo la Multinomial exactamente a $\mathrm{Binomial}(n; q_1)$.

- **Adelgazamiento del Proceso de Poisson frente a la covarianza Multinomial:** Mientras que en una Multinomial las frecuencias de distintas categorías presentan covarianza negativa ($\mathrm{Cov}(X_i, X_j) = -n q_i q_j$) debido a la restricción $\sum_{i=1}^m X_i = n$, en un proceso de Poisson ocurre el fenómeno opuesto: si los eventos llegan según $\mathrm{Poisson}(\lambda)$ y cada evento se clasifica independientemente en la categoría $i$ con probabilidad $p_i$ ($\sum_{i=1}^m p_i = 1$), los conteos parciales $X_1, \dots, X_m$ son mutuamente independientes con $X_i \sim \mathrm{Poisson}(\lambda p_i)$.

| **Característica**                | **Hipergeométrica**                                                                                                     | **Multinomial**                                                                                                  | **Poisson**                                                                                            |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Notación**                      | $X \sim \mathrm{Hipergeométrica}(N; M; n)$                                                                              | $\mathbf{X} \sim \mathrm{Multinomial}(n; q_1, \dots, q_m)$                                                       | $X \sim \mathrm{Poisson}(\lambda)$                                                                     |
| **Parámetros**                    | $N \in \mathbb{N}, \; M \in \{0, \dots, N\}, \; n \in \{1, \dots, N\}$                                                  | $n \in \mathbb{N}, \; q_i \in (0, 1)$ con $\displaystyle\sum_{i=1}^m q_i = 1$                                    | $\lambda \in \mathbb{R}^+$ ($\lambda > 0$)                                                             |
| **Soporte ($\mathbb{R}_X$)**      | $\{\max(0, n - N + M), \dots, \min(n, M)\}$                                                                             | $\left\{(x_1, \dots, x_m) \in \mathbb{Z}_{\ge 0}^m \;\middle\vert{}\; \displaystyle\sum_{i=1}^m x_i = n\right\}$ | $\{0, 1, 2, 3, \dots\} = \mathbb{N}_0$                                                                 |
| **FDP**                           | $p(x) = \dfrac{\dbinom{M}{x}\dbinom{N - M}{n - x}}{\dbinom{N}{n}}$                                                      | $p(x_1, \dots, x_m) = \dfrac{n!}{x_1!\cdots x_m!} q_1^{x_1}\cdots q_m^{x_m}$                                     | $p(x) = \dfrac{e^{-\lambda}\lambda^x}{x!}$                                                             |
| **FDA**                           | $F(x) = \displaystyle\sum_{t = x_{\min}}^{\lfloor x \rfloor} \dfrac{\dbinom{M}{t}\dbinom{N - M}{n - t}}{\dbinom{N}{n}}$ | Acumulación conjunta $\displaystyle\sum_{t_1 \le x_1} \cdots \sum_{t_m \le x_m} p(t_1, \dots, t_m)$              | $F(x) = e^{-\lambda} \displaystyle\sum_{t=0}^{\lfloor x \rfloor} \dfrac{\lambda^t}{t!}$ para $x \ge 0$ |
| $\mathbb{E}[X]$                   | $n\left(\dfrac{M}{N}\right)$                                                                                            | Marginal: $\mathbb{E}[X_i] = n q_i$                                                                              | $\lambda$ (o $\lambda_0 T$ en intervalo $T$)                                                           |
| $\mathrm{Var}(X)$                 | $n\left(\dfrac{M}{N}\right)\left(1 - \dfrac{M}{N}\right)\left(\dfrac{N - n}{N - 1}\right)$                              | Marginal: $\mathrm{Var}(X_i) = n q_i(1 - q_i)$<br><br>  <br><br>Cruzada: $\mathrm{Cov}(X_i, X_j) = -n q_i q_j$   | $\lambda$ (idéntica a su esperanza)                                                                    |
| **Tendencia Central y Asimetría** | Moda en $\left\lfloor \dfrac{(n + 1)(M + 1)}{N + 2} \right\rfloor$; forma según $M/N$                                   | Vector modal cerca de $(n q_1, \dots, n q_m)$                                                                    | Moda en $\lfloor \lambda \rfloor$; asimetría positiva que se suaviza al crecer $\lambda$               |
| **Propiedad Distintiva**          | Muestreo sin reposición; incorpora el Factor de Corrección por Población Finita                                         | Generalización multivariada de la Binomial con dependencia lineal negativa                                       | Propiedad reproductiva; única distribución discreta con $\mathbb{E}[X] = \mathrm{Var}(X) = \lambda$    |

## 4.1. Criterios de Selección del Modelo

Para distinguir con rapidez cuál de estas tres distribuciones rige un problema, basta inspeccionar la estructura del muestreo y el tipo de soporte:

- **Distribución Hipergeométrica:** Se selecciona cuando se extrae una muestra de tamaño $n$ **sin reemplazo** (sin devolución) a partir de un lote cerrado o población finita de tamaño conocido $N$, dividida en dos grupos ($M$ elementos con la característica de interés y $N - M$ sin ella). Se detecta por frases como «de un lote de $N$ artículos se escogen $n$ al azar sin reposición» o «se forma un comité de $n$ personas elegido de un grupo de $M$ hombres y $N - M$ mujeres».
    
- **Distribución Multinomial:** Se selecciona cuando se ejecutan $n$ ensayos independientes y cada observación se clasifica en $m \ge 3$ categorías mutuamente excluyentes con probabilidades constantes $(q_1, \dots, q_m)$, pidiendo la probabilidad de obtener exactamente $x_1$ resultados del primer tipo, $x_2$ del segundo, y así sucesivamente. Se reconoce cuando aparecen tres o más etiquetas posibles por ensayo (por ejemplo, «óptimo», «defectuoso leve» y «descartable»).
    
- **Distribución de Poisson:** Se selecciona cuando no existe un número fijo de ensayos $n$, sino que se cuenta cuántas veces ocurre un evento independiente dentro de un intervalo continuo de tiempo, longitud, área o volumen dada una tasa promedio constante $\lambda$ (o $\lambda_0$ por unidad de medida). Sus señales características son «en promedio ocurren $\lambda$ llegadas por hora», «tasa media de fallos por kilómetro» o «eventos raros en una muestra muy grande».

## 4.2. Compromisos entre Exactitud Analítica y Eficiencia de Cálculo

Al aplicar estos modelos en escenarios de gran escala, surgen reglas de aproximación y recurrencia que simplifican drásticamente los cálculos sin sacrificar rigor:

- **Aproximación de Poisson a la Binomial y Teorema de Le Cam:** Cuando se evalúa una distribución $\mathrm{Binomial}(n; q)$ con un número muy elevado de ensayos ($n \ge 100$) y una probabilidad de éxito muy baja ($q \le 0.01$, manteniendo $nq \le 10$), calcular directamente $\binom{n}{x}$ genera factoriales intratables y riesgo de desbordamiento numérico (‘overflow’). Sustituir la Binomial por $\mathrm{Poisson}(\lambda = nq)$ reduce el cálculo a $\frac{e^{-\lambda}\lambda^x}{x!}$ con un error global acotado analíticamente por el **Teorema de Le Cam**:
    
    $$\sum_{x=0}^{\infty} \left\lvert \mathbb{P}(X_{\mathrm{Bin}} = x) - \frac{e^{-\lambda} \lambda^x}{x!} \right\rvert < 2 n q^2$$
    
    Por el contrario, si $q$ no es pequeña (especialmente si $q \ge 0.5$), ambas distribuciones divergen y la aproximación deja de ser válida.
    
- **Aproximación Binomial a la Hipergeométrica:** Cuando se muestrea sin reemplazo sobre una población finita muy grande donde la fracción muestreada no excede el $5\%$ ($n/N \le 0.05$), el Factor de Corrección por Población Finita $\frac{N - n}{N - 1}$ se aproxima a $1$, permitiendo sustituir la Hipergeométrica por $\mathrm{Binomial}(n; p = M/N)$ con error despreciable.

- **Recurrencia y bimodalidad en Poisson:** Para evaluar términos consecutivos de Poisson sin calcular factoriales grandes, se emplea $p(x + 0) = \frac{\lambda}{x + 1} p(x)$ a partir de $p(0) = e^{-\lambda}$. Cuando $\lambda$ es un entero positivo, la distribución alcanza dos máximos iguales en $x_1 = \lambda - 1$ y $x_2 = \lambda$; en caso contrario, su moda única es $\lfloor \lambda \rfloor$.

# 5. Ejercicios Prácticos Resueltos

## 5.1. Evaluación de Saturación en una Central de Atención de Emergencias

> [!EXAMPLE] **Ejemplo 4:** Arribo de Llamadas en una Central Telefónica
> Una central de atención telefónica recibe llamadas de emergencia de manera independiente a una tasa promedio constante de $\lambda = 8$ llamadas por minuto, modeladas mediante un proceso de Poisson. Calcule la probabilidad de recibir exactamente $6$ llamadas en un minuto determinado y la probabilidad de saturación de la central si las líneas colapsan al recibir más de $10$ llamadas en ese lapso.

En este caso de estudio modelamos el flujo de llamadas entrantes a un centro de atención durante una ventana temporal fija de un minuto. Dado que las llamadas ocurren de forma independiente en el tiempo continuo a una tasa promedio conocida ($\lambda = 8$), la variable aleatoria que cuenta el número de llamadas en el minuto sigue una distribución de Poisson.

Lo que se busca es evaluar primero la probabilidad puntual $\mathbb{P}(X = 6)$ mediante la FDP de Poisson, y posteriormente determinar el riesgo de saturación $\mathbb{P}(X > 10)$ aprovechando la regla del complemento para acotar el cálculo a la suma de los once primeros términos del recorrido ($\mathbb{P}(X \le 10)$).

1. Definimos la variable aleatoria $X =$ «número de llamadas de emergencia recibidas en un minuto» con distribución $X \sim \mathrm{Poisson}(\lambda = 8)$ sobre el recorrido $\mathbb{R}_X = \{0, 1, 2, \dots\}$, y calculamos la probabilidad puntual de recibir exactamente $6$ llamadas evaluando la FDP en $x = 6$.

$$p(6) = \mathbb{P}(X = 6) = \frac{e^{-8} \cdot 8^6}{6!} = \frac{e^{-8} \cdot 262\,144}{720} \approx (0.00033546) \cdot (364.0889) \approx 0.1221 \quad (12.21\%)$$

2. Planteamos el evento de saturación de las líneas como $\{X > 10\}$ (recibir más de $10$ llamadas en el minuto) y aplicamos la [[PROBA 2-1 Espacios de Probabilidad y los Axiomas de Kolmogorov#2. La Función Probabilística|regla del complemento]] para expresarlo en términos de la función de distribución acumulada $F(10) = \mathbb{P}(X \le 10)$.

$$\mathbb{P}(X > 10) = 1 - \mathbb{P}(X \le 10) = 1 - F(10) = 1 - e^{-8}\sum_{t=0}^{10} \frac{8^t}{t!}$$

3. Evaluamos cada término de la sumatoria $\frac{8^t}{t!}$ desde $t = 0$ hasta $t = 10$ y los sumamos para obtener la probabilidad acumulada de operación sin colapso.

$$\sum_{t=0}^{10} \frac{8^t}{t!} = 1 + 8 + 32 + \frac{256}{3} + \frac{512}{3} + \frac{4\,096}{15} + \frac{16\,384}{45} + \frac{131\,072}{315} + \frac{131\,072}{315} + \frac{1\,048\,576}{2\,835} + \frac{4\,194\,304}{14\,175} \approx 2\,432.1213$$

$$F(10) = \mathbb{P}(X \le 10) \approx e^{-8} \cdot (2\,432.1213) \approx (0.00033546) \cdot (2\,432.1213) \approx 0.8159$$

4. Restamos la probabilidad acumulada de la unidad para obtener la probabilidad exacta de saturación de la central telefónica en un minuto dado.

$$\mathbb{P}(X > 10) \approx 1 - 0.8159 = 0.1841 \quad (18.41\%)$$

---

> [!RESOURCES] REFERENCIAS
> - **Meyer, Paul L.** *Probabilidad y Aplicaciones Estadísticas* (Edición revisada). Addison-Wesley Iberoamericana.
> 
> - **Feller, William.** *An Introduction to Probability Theory and Its Applications*, Vol. I (3.ª ed.). John Wiley & Sons, Inc., Nueva York, 1968. Capítulos 1, 2 y 3.
> 
> - **Riordan, John.** *An Introduction to Combinatorial Analysis*. Dover Publications, Mineola, Nueva York, 2002.
> 
> - **Parzen, Emanuel.** *Modern Probability Theory and Its Applications*. John Wiley & Sons, Inc., Nueva York, 1960.
> 
> - **Lipschutz, Seymour.** *Probabilidad*. McGraw-Hill, México, 1970.
> 
> - **Universidad Central de Venezuela (UCV), Facultad de Ciencias, Escuela de Computación.** *Probabilidad y Estadística*. Caracas, Venezuela, 2023.