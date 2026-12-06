---
created: 2026-05-04 21:22
title: Modelos Discretos I - Distribuciones Uniforme Discreta, Bernoulli y Binomial
semester: 4
subject:
  - "[[PROBA 0-0 Nota Informativa|Probabilidad y Estadística]]"
unit: 4
status: done
---

<h1 id="main-title"  align="center"> Distribuciones Uniforme Discreta, Bernoulli y Binomial </h1>
> [!TLDR] SÍNTESIS 
> La **distribución Uniforme Discreta**, la **distribución de Bernoulli** y la **distribución Binomial** constituyen las familias paramétricas fundamentales para modelar fenómenos estocásticos de naturaleza discreta. Mediante el análisis de la **esperanza matemática**, la **varianza** y las secuencias de ensayos independientes, estas herramientas probabilísticas permiten cuantificar la incertidumbre y el comportamiento de eventos aleatorios en múltiples aplicaciones científicas y de ingeniería.

En la observación de fenómenos sujetos al azar, múltiples situaciones cotidianas y experimentos científicos se comportan de formas similares. Lanzar un dado, verificar si un artículo fabricado cumple los estándares de calidad o contar cuántos lanzamientos libres encesta un jugador de baloncesto en una serie de intentos responden a mecanismos probabilísticos recurrentes. Construir desde cero la tabla de probabilidades para cada caso nuevo resultaría lento y propenso a errores cuando el número de resultados posibles crece. Para resolver esta dificultad, la teoría de la probabilidad agrupa los experimentos que comparten una misma lógica generativa en familias paramétricas bien caracterizadas.

# 1. Distribución Uniforme Discreta

Cuando un experimento aleatorio selecciona un elemento dentro de un rango acotado de números enteros sin favorecer a ninguno en particular, nos encontramos frente al equivalente directo del [[PROBA 2-1 Espacios de Probabilidad y los Axiomas de Kolmogorov#3. Enfoques Metodológicos de Asignación Probabilística|modelo clásico de Laplace]]. En lugar de calcular cocientes de cardinalidades en cada ocasión, toda la estructura del fenómeno queda determinada por los dos extremos enteros que delimitan el intervalo de resultados posibles.

## 1.1. Formulación Paramétrica

> [!QUOTE] **Definición Formal 1:** Distribución Uniforme Discreta
> 
> Sea $X$ una [[PROBA 3-1 Variables Aleatorias#1. Variable Aleatoria|variable aleatoria discreta]]. Se dice que $X$ sigue una **distribución Uniforme Discreta** con parámetros enteros $a$ y $b$ (sujetos a $a \le b$), denotada como $X \sim \mathrm{DUnif}(a; b)$, si asume cada valor entero en el intervalo cerrado $[a, b]$ con idéntica probabilidad.
> 
> - **Parámetros y recorrido:** $a, b \in \mathbb{Z}$ con $a \le b$, y recorrido finito:
> 
> $$\mathbb{R}_X = \{a, a + 1, a + 2, \dots, b\}$$
> 
> - **Función de Masa de Probabilidad (FDP):**
> 
> $$p(x) = \begin{cases} \dfrac{1}{b - a + 1} & \text{si } x \in \{a, a + 1, \dots, b\} \\ 0 & \text{en otro caso} \end{cases}$$
> 
> - **Función de Distribución Acumulada (FDA):**
> 
> $$F(x) = \mathbb{P}(X \le x) = \begin{cases} 0 & \text{si } x < a \\ \dfrac{\lfloor x \rfloor - a + 1}{b - a + 1} & \text{si } a \le x < b \\ 1 & \text{si } x \ge b \end{cases}$$
> 
> donde $\lfloor x \rfloor$ representa la función parte entera (piso) de $x$ (denotada también como $[x]$ en parte de la literatura del curso).

Esta distribución funciona exactamente como un bombo de rifa tradicional que contiene boletos numerados de forma correlativa desde $a$ hasta $b$, todos del mismo tamaño y peso. Al extraer un boleto, ningún número tiene ventaja física sobre otro: cada boleto concentra exactamente una fracción idéntica de la masa total de probabilidad.

La deducción de su [[PROBA 3-1 Variables Aleatorias#2. Función de Densidad de Probabilidad|función de masa de probabilidad]] parte del axioma de normalización de los [[PROBA 2-1 Espacios de Probabilidad y los Axiomas de Kolmogorov#2. La Función Probabilística|axiomas de Kolmogórov]], que exige que la suma de todas las probabilidades sea igual a $1$. Como entre $a$ y $b$ inclusive existen exactamente $b - a + 1$ números enteros, repartir la unidad en partes iguales asigna a cada punto el peso constante $p(x) = \frac{1}{b - a + 1}$.

Por su parte, la [[PROBA 3-1 Variables Aleatorias#3. Función de Distribución Acumulada (FDA)|función de distribución acumulada]] $F(x) = \mathbb{P}(X \le x)$ suma las probabilidades puntuales desde el límite inferior $a$ hasta el mayor entero que no supera el punto de corte $x$, es decir, $\lfloor x \rfloor$:

$$F(x) = \sum_{t=a}^{\lfloor x \rfloor} p(t) = \sum_{t=a}^{\lfloor x \rfloor} \frac{1}{b - a + 1} = \frac{1}{b - a + 1} \sum_{t=a}^{\lfloor x \rfloor} 1 = \frac{\lfloor x \rfloor - a + 1}{b - a + 1}$$

A medida que $x$ avanza sobre la recta real, $F(x)$ permanece constante entre enteros consecutivos y sube mediante peldaños verticales uniformes de altura $\frac{1}{b - a + 1}$ en cada entero del soporte hasta alcanzar el valor $1$ en $x = b$.

![[PROBA 4-1 Modelos Discretos I - Distribuciones Uniforme Discreta, Bernoulli y Binomial - FDP y FDA de la Distribución Uniforme Discreta.webp]]

## 1.2. Deducción de la Esperanza Matemática

Para localizar el centro de equilibrio de una variable aleatoria $X \sim \mathrm{DUnif}(a; b)$, partimos de la definición formal de [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#1. Esperanza Matemática|esperanza matemática]] discreta evaluada sobre el soporte finito $\{a, a + 1, \dots, b\}$:

$$\mathbb{E}[X] = \sum_{x=a}^{b} x \cdot p(x)$$

Sustituimos la función de masa constante $p(x) = \frac{1}{b - a + 1}$ y, dado que este factor no depende del índice $x$, lo extraemos fuera de la sumatoria por linealidad:

$$\mathbb{E}[X] = \sum_{x=a}^{b} x \left(\frac{1}{b - a + 1}\right) = \frac{1}{b - a + 1} \sum_{x=a}^{b} x$$

La sumatoria interna corresponde a una progresión aritmética de $N = b - a + 1$ enteros consecutivos desde $a$ hasta $b$, cuya suma equivale a multiplicar el número de términos por el promedio entre el primer y el último término:

$$\sum_{x=a}^{b} x = \frac{(b - a + 1)(a + b)}{2}$$

Al sustituir esta identidad en la expresión de la esperanza y cancelar el factor de conteo $(b - a + 1)$ presente tanto en el numerador como en el denominador, obtenemos:

$$\mathbb{E}[X] = \frac{1}{b - a + 1} \cdot \frac{(b - a + 1)(a + b)}{2} = \frac{a + b}{2}$$

En consecuencia, el valor esperado de una distribución uniforme discreta recae exactamente en el punto medio aritmético del intervalo entero:

$$\mathbb{E}[X] = \frac{a + b}{2}$$

## 1.3. Deducción de la Varianza

Para deducir la [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#3. Medidas de Dispersión y Escalamiento|varianza]] sin arrastrar desarrollos binomiales extensos en $a$ y $b$, aprovechamos la invarianza de la dispersión ante traslaciones lineales. Definimos una variable auxiliar desplazada $Y = X - a + 1$, cuyo recorrido queda centrado desde $1$ hasta $N = b - a + 1$ con idéntica probabilidad $p(y) = \frac{1}{N}$ y la misma dispersión ($\mathrm{Var}(X) = \mathrm{Var}(Y)$).

Aplicamos el [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#3.2. Teorema de König|teorema de König]] sobre la variable auxiliar $Y$:

$$\mathrm{Var}(Y) = \mathbb{E}[Y^2] - \big(\mathbb{E}[Y]\big)^2$$

Calculamos en primer lugar el primer momento ordinario $\mathbb{E}[Y]$ aplicando la identidad de la suma de los primeros $N$ enteros positivos:

$$\mathbb{E}[Y] = \sum_{y=1}^{N} y \cdot \frac{1}{N} = \frac{1}{N} \sum_{y=1}^{N} y = \frac{1}{N} \left[\frac{N(N + 1)}{2}\right] = \frac{N + 1}{2}$$

Calculamos a continuación el segundo momento ordinario $\mathbb{E}[Y^2]$ recurriendo a la fórmula de la suma de los primeros $N$ cuadrados:

$$\mathbb{E}[Y^2] = \sum_{y=1}^{N} y^2 \cdot \frac{1}{N} = \frac{1}{N} \sum_{y=1}^{N} y^2 = \frac{1}{N} \left[\frac{N(N + 1)(2N + 1)}{6}\right] = \frac{(N + 1)(2N + 1)}{6}$$

Sustituimos ambos momentos ordinarios en la ecuación del teorema de König y homogeneizamos los denominadores a $12$:

$$\mathrm{Var}(Y) = \frac{(N + 1)(2N + 1)}{6} - \left(\frac{N + 1}{2}\right)^2 = \frac{2(N + 1)(2N + 1) - 3(N + 1)^2}{12}$$

Extraemos el factor común $(N + 1)$ en el numerador, simplificamos los términos lineales interiores ($4N + 2 - 3N - 3 = N - 1$) y aplicamos diferencia de cuadrados:

$$\mathrm{Var}(Y) = (N + 1)\left[\frac{2(2N + 1) - 3(N + 1)}{12}\right] = \frac{(N + 1)(N - 1)}{12} = \frac{N^2 - 1}{12}$$

Finalmente, restituimos la equivalencia original $N = b - a + 1$ y la igualdad $\mathrm{Var}(X) = \mathrm{Var}(Y)$, obteniendo la fórmula cerrada de la varianza para la distribución Uniforme Discreta:

$$\mathrm{Var}(X) = \frac{(b - a + 1)^2 - 1}{12}$$

> [!EXAMPLE] **Ejemplo 1:** Lanzamiento de un Dado Equilibrado de Seis Caras
> 
> Se lanza un dado cúbico equilibrado cuyas caras están numeradas consecutivamente del $1$ al $6$. Sea $X$ la variable aleatoria que registra el número obtenido en la cara superior. Determine la probabilidad de obtener un resultado menor o igual a $4$, así como el valor esperado $\mathbb{E}[X]$ y la varianza $\mathrm{Var}(X)$ del lanzamiento.

En este experimento cotidiano la simetría física del dado garantiza que ninguna cara tiene preferencia sobre otra, lo que permite modelar el resultado directamente mediante una distribución uniforme discreta. Lo que se busca es identificar los parámetros enteros que delimitan las caras del dado, calcular la probabilidad acumulada hasta un umbral específico usando la FDA y evaluar tanto el centro de equilibrio como la dispersión cuadrática de los resultados.

1. Identificamos los parámetros inferior y superior del soporte ($a = 1$ y $b = 6$), verificamos que $X \sim \mathrm{DUnif}(1; 6)$ y determinamos el número total de resultados equiprobables.

$$a = 1, \quad b = 6 \implies N = b - a + 1 = 6 - 1 + 1 = 6$$

2. Evaluamos la función de distribución acumulada en $x = 4$ para hallar la probabilidad $\mathbb{P}(X \le 4)$ de obtener a lo sumo cuatro puntos.

$$\mathbb{P}(X \le 4) = F(4) = \frac{\lfloor 4 \rfloor - 1 + 1}{6} = \frac{4}{6} = \frac{2}{3} \approx 0.6667$$

3. Calculamos la esperanza matemática como el punto medio entre los extremos del intervalo entero.

$$\mathbb{E}[X] = \frac{a + b}{2} = \frac{1 + 6}{2} = \frac{7}{2} = 3.5$$

4. Sustituimos el tamaño del soporte $N = 6$ en la fórmula de la varianza para cuantificar la dispersión alrededor de la media.

$$\mathrm{Var}(X) = \frac{(6 - 1 + 1)^2 - 1}{12} = \frac{36 - 1}{12} = \frac{35}{12} \approx 2.9167$$

# 2. Distribución de Bernoulli

La distribución Uniforme Discreta exige que todos los resultados posibles compartan exactamente el mismo peso probabilístico. Sin embargo, en la inmensa mayoría de los fenómenos reales los resultados son asimétricos y el análisis se reduce a clasificar un único ensayo en dos desenlaces mutuamente excluyentes: la ocurrencia de un «éxito» o un «fracaso». Para modelar esta unidad atómica de decisión binaria se introduce la distribución de Bernoulli.

## 2.1. El Ensayo Binario Elemental

> [!QUOTE] **Definición Formal 2:** Distribución de Bernoulli
> 
> Sea $Y$ una variable aleatoria discreta que representa el resultado de un único ensayo con dos desenlaces antagónicos posibles («éxito» codificado como $1$ y «fracaso» codificado como $0$). Se dice que $Y$ sigue una **distribución de Bernoulli** con parámetro $q$, denotada como $Y \sim \mathrm{Bernoulli}(q)$, si su probabilidad de éxito es $q \in (0, 1)$.
> 
> - **Parámetro y recorrido:** $q \in (0, 1)$, y recorrido binario indicador:
> 
> $$\mathbb{R}_Y = \{0, 1\}$$
> 
> - **Función de Masa de Probabilidad (FDP):**
> 
> $$p(y) = \begin{cases} q^y (1 - q)^{1 - y} & \text{si } y \in \{0, 1\} \\ 0 & \text{en otro caso} \end{cases}$$
> 
> - **Función de Distribución Acumulada (FDA):**
> 
> $$F(y) = \mathbb{P}(Y \le y) = \begin{cases} 0 & \text{si } y < 0 \\ 1 - q & \text{si } 0 \le y < 1 \\ 1 & \text{si } y \ge 1 \end{cases}$$

Una variable de Bernoulli funciona como una variable indicadora o interruptor numérico asociado a cualquier evento $A$ de un experimento. Si al lanzar un dado equilibrado decidimos observar únicamente si sale un seis («éxito», $Y = 1$, con probabilidad $q = \frac{1}{6}$) o si sale cualquier otro número («fracaso», $Y = 0$, con probabilidad $1 - q = \frac{5}{6}$), hemos reducido un experimento de seis caras a un ensayo elemental de Bernoulli.

La expresión $p(y) = q^y (1 - q)^{1 - y}$ compacta ambos casos en una sola fórmula algebraica sin necesidad de llaves condicionales dentro del soporte: al evaluar $y = 1$, el exponente del fracaso se anula ($p(1) = q^1 (1 - q)^0 = q$); al evaluar $y = 0$, el exponente del éxito se anula ($p(0) = q^0 (1 - q)^1 = 1 - q$).

![[PROBA 4-1 Modelos Discretos I - Distribuciones Uniforme Discreta, Bernoulli y Binomial - FDP y FDA de la Distribución de Bernoulli.webp]]

## 2.2. Deducción de la Esperanza Matemática

Para determinar el centro de equilibrio de un ensayo binario elemental $Y \sim \mathrm{Bernoulli}(q)$, partimos de la definición formal de esperanza matemática discreta evaluada sobre el recorrido binario $\mathbb{R}_Y = \{0, 1\}$:

$$\mathbb{E}[Y] = \sum_{y \in \{0, 1\}} y \cdot p(y)$$

Expandimos explícitamente la sumatoria para los dos únicos valores admisibles del soporte ($y = 0$ para el fracaso y $y = 1$ para el éxito):

$$\mathbb{E}[Y] = 0 \cdot p(0) + 1 \cdot p(1)$$

Sustituimos las probabilidades puntuales correspondientes a cada desenlace, $p(0) = 1 - q$ y $p(1) = q$, y simplificamos los productos resultantes:

$$\mathbb{E}[Y] = 0 \cdot (1 - q) + 1 \cdot q = 0 + q$$

En consecuencia, la esperanza matemática de una variable de Bernoulli coincide directamente con su probabilidad de éxito:

$$\mathbb{E}[Y] = q$$

## 2.3. Deducción de la Varianza

Para cuantificar la dispersión cuadrática alrededor de la media $q$ en un ensayo individual de Bernoulli, aplicamos el teorema de König, que expresa la varianza como la diferencia entre el segundo momento ordinario y el cuadrado de la esperanza:

$$\mathrm{Var}(Y) = \mathbb{E}[Y^2] - \big(\mathbb{E}[Y]\big)^2$$

Calculamos en primer lugar el segundo momento ordinario $\mathbb{E}[Y^2]$ desarrollando la sumatoria sobre el recorrido $\mathbb{R}_Y = \{0, 1\}$:

$$\mathbb{E}[Y^2] = \sum_{y \in \{0, 1\}} y^2 \cdot p(y) = 0^2 \cdot p(0) + 1^2 \cdot p(1)$$

Observamos que los elementos del soporte binario satisfacen la propiedad idempotente $y^2 = y$ (puesto que $0^2 = 0$ y $1^2 = 1$). Al sustituir $p(0) = 1 - q$ y $p(1) = q$, comprobamos que el segundo momento ordinario resulta numéricamente idéntico a la esperanza matemática:

$$\mathbb{E}[Y^2] = 0 \cdot (1 - q) + 1 \cdot q = q$$

Reemplazamos ahora los valores obtenidos $\mathbb{E}[Y^2] = q$ y $\mathbb{E}[Y] = q$ dentro de la ecuación del teorema de König:

$$\mathrm{Var}(Y) = q - q^2$$

Finalmente, factorizamos el término común $q$ para expresar la dispersión como el producto entre la probabilidad de éxito y la probabilidad de fracaso, obteniendo la fórmula cerrada de la varianza para la distribución de Bernoulli:

$$\mathrm{Var}(Y) = q(1 - q)$$

## 2.4. Varianza Máxima y Peor Caso Estocástico

La varianza $\mathrm{Var}(Y) = q(1 - q)$ cuantifica el grado de imprevisibilidad de un ensayo binario. Cuando $q$ se acerca a $0$ o a $1$, el resultado es casi determinista y la dispersión tiende a cero. Para determinar en qué punto la incertidumbre alcanza su valor extremo, definimos la función $V(q) = q(1 - q) = q - q^2$ sobre $q \in (0, 1)$ y hallamos su punto crítico mediante diferenciación:

$$\frac{dV(q)}{dq} = 1 - 2q = 0 \implies q = \frac{1}{2} = 0.5$$

La segunda derivada $\frac{d^2V(q)}{dq^2} = -2 < 0$ confirma que la curva es estrictamente cóncava y alcanza un máximo global absoluto en $q = 0.5$, donde la varianza vale:

$$V_{\max} = \mathrm{Var}(Y)\Big\vert{}_{q = 0.5} = 0.5(1 - 0.5) = 0.25$$

Este comportamiento establece un compromiso fundamental en ingeniería de sistemas y auditoría de seguridad: cuando se diseña un protocolo de verificación, un filtro de detección o una reserva de capacidad sin conocer la probabilidad basal de vulnerabilidad o corrupción de un canal, asumir $q = 0.5$ garantiza dimensionar el sistema para el peor escenario de variabilidad estocástica posible. De este modo, las cotas de error y los márgenes de tolerancia nunca quedarán subestimados frente a cualquier tasa real desconocida.

![[PROBA 4-1 Modelos Discretos I - Distribuciones Uniforme Discreta, Bernoulli y Binomial - Varianza Máxima de la Bernoulli.webp]]

# 3. Distribución Binomial

Un ensayo de Bernoulli aislado describe una única observación binaria. Sin embargo, en los procesos experimentales y productivos rara vez se evalúa un solo elemento: lo habitual es repetir exactamente el mismo ensayo binario un número fijo $n$ de veces bajo condiciones idénticas y contabilizar cuántos éxitos se acumulan en total. Esta agregación de ensayos independientes da origen a la distribución Binomial.

## 3.1. Secuencia de Ensayos Independientes

Para que el conteo total de éxitos siga estrictamente una distribución Binomial, el experimento compuesto debe satisfacer cuatro condiciones estructurales:

1. El número total de ensayos $n$ está fijado de antemano.
2. Cada ensayo admite únicamente dos resultados posibles («éxito» o «fracaso»).
3. Los $n$ ensayos son mutuamente independientes (el resultado de un intento no altera las probabilidades de los restantes, lo cual ocurre en muestreos con reemplazo o sobre poblaciones muy grandes).
4. La probabilidad de éxito $q$ permanece constante en todos los ensayos.

> [!QUOTE] **Definición Formal 3:** Distribución Binomial
> 
> Sea $X$ la variable aleatoria discreta que contabiliza el número total de éxitos obtenidos al realizar $n$ ensayos de Bernoulli independientes e idénticamente distribuidos con probabilidad de éxito $q \in (0, 1)$. Se dice que $X$ sigue una **distribución Binomial** con parámetros $n$ y $q$, denotada como $X \sim \mathrm{Binomial}(n; q)$.
> 
> - **Parámetros y recorrido:** $n \in \mathbb{N}$ y $q \in (0, 1)$, con recorrido entero acotado:
> 
> $$\mathbb{R}_X = \{0, 1, 2, \dots, n\}$$
>
> - **Función de Masa de Probabilidad (FDP):**
> 
> $$p(x) = \begin{cases} \dbinom{n}{x} q^x (1 - q)^{n - x} & \text{si } x \in \{0, 1, \dots, n\} \\ 0 & \text{en otro caso} \end{cases}$$
> 
> - **Función de Distribución Acumulada (FDA):**
> 
> $$F(x) = \mathbb{P}(X \le x) = \begin{cases} 0 & \text{si } x < 0 \\ \displaystyle\sum_{t=0}^{\lfloor x \rfloor} \dbinom{n}{t} q^t (1 - q)^{n - t} & \text{si } 0 \le x < n \\ 1 & \text{si } x \ge n \end{cases}$$

Imaginemos una línea de inspección de arandelas metálicas donde cada pieza fabricada puede salir conforme («éxito») con probabilidad constante $q$ o defectuosa («fracaso») con probabilidad $1 - q$, sin que el estado de una pieza influya en la siguiente. Si tomamos una caja de $n$ arandelas y contamos cuántas resultan conformes sin importar en qué orden salieron de la máquina, ese conteo sigue exactamente una distribución Binomial.

La estructura de su FDP surge directamente de combinar la [[PROBA 2-2 Probabilidad Condicional#2. Independencia Estadística|independencia estadística]] con el conteo sin orden mediante el [[PROBA 1-2 Permutaciones, Variaciones y Combinatoria Avanzada#2. Selecciones sin Orden y Estructura de los Coeficientes Binomiales|coeficiente binomial]]:

1. **Probabilidad de una secuencia específica:** Para obtener exactamente $x$ éxitos y $n - x$ fracasos en un orden particular (por ejemplo, todos los éxitos seguidos de todos los fracasos), multiplicamos las probabilidades individuales gracias a la independencia entre ensayos, obteniendo $q^x (1 - q)^{n - x}$.

2. **Multiplicidad de ordenamientos:** Como la variable $X$ solo cuenta el total de éxitos sin distinguir en qué posiciones ocurrieron, debemos sumar todas las secuencias posibles con $x$ éxitos y $n - x$ fracasos. La cantidad de formas distintas de elegir qué $x$ ensayos de los $n$ disponibles resultan exitosos está dada por $\binom{n}{x} = \frac{n!}{x!(n - x)!}$. Al ser secuencias mutuamente excluyentes, multiplicar ambos factores entrega la probabilidad total $p(x)$.

Asimismo, la validez de $p(x)$ como función de masa legítima queda garantizada por el [[PROBA 1-2 Permutaciones, Variaciones y Combinatoria Avanzada#2. Selecciones sin Orden y Estructura de los Coeficientes Binomiales|teorema del binomio de Newton]], puesto que la suma sobre todo el recorrido colapsa a la unidad:

$$\sum_{x=0}^{n} p(x) = \sum_{x=0}^{n} \binom{n}{x} q^x (1 - q)^{n - x} = \big(q + (1 - q)\big)^n = 1^n = 1$$

![[PROBA 4-1 Modelos Discretos I - Distribuciones Uniforme Discreta, Bernoulli y Binomial - FDP y FDA de la Distribución Binomial.webp]]

## 3.2. Deducción de la Esperanza Matemática

Para hallar el número promedio esperado de éxitos de una variable $X \sim \mathrm{Binomial}(n; q)$, evitaríamos un desarrollo algebraico extenso si intentáramos evaluar directamente la sumatoria factorial $\sum_{x=0}^{n} x \binom{n}{x} q^x (1 - q)^{n - x}$. En su lugar, descomponemos la variable binomial en sus ensayos binarios elementales.

Representamos $X$ como la suma aditiva de $n$ variables indicadoras de Bernoulli independientes e idénticamente distribuidas (i.i.d.), donde $Y_i = 1$ si el $i$-ésimo ensayo resulta exitoso y $Y_i = 0$ si resulta en fracaso:

$$X = \sum_{i=1}^{n} Y_i, \quad \text{donde } Y_i \sim \mathrm{Bernoulli}(q) \text{ i.i.d.}$$

Aplicamos el operador de esperanza matemática a ambos lados de la igualdad:

$$\mathbb{E}[X] = \mathbb{E}\left[\sum_{i=1}^{n} Y_i\right]$$

Utilizamos la propiedad de linealidad de la esperanza, la cual permite intercambiar el operador esperanza con la sumatoria finita sin requerir supuestos adicionales:

$$\mathbb{E}[X] = \sum_{i=1}^{n} \mathbb{E}[Y_i]$$

Sustituimos el valor esperado individual de cada ensayo de Bernoulli ($\mathbb{E}[Y_i] = q$, deducido previamente) dentro de la sumatoria:

$$\mathbb{E}[X] = \sum_{i=1}^{n} q = \underbrace{q + q + \dots + q}_{n \text{ veces}}$$

Al agrupar los $n$ sumandos idénticos, obtenemos la fórmula cerrada de la esperanza matemática para la distribución Binomial:

$$\mathbb{E}[X] = nq$$

## 3.3. Deducción de la Varianza

Para determinar la dispersión cuadrática total del conteo de éxitos alrededor de su media $nq$, aprovechamos nuevamente la descomposición aditiva de $X \sim \mathrm{Binomial}(n; q)$ como la suma de $n$ ensayos elementales independientes $Y_i \sim \mathrm{Bernoulli}(q)$.

Partimos de la representación aditiva y aplicamos el operador varianza en ambos miembros de la igualdad:

$$\mathrm{Var}(X) = \mathrm{Var}\left(\sum_{i=1}^{n} Y_i\right)$$

En general, la varianza de una suma de variables aleatorias incorpora las covarianzas entre todos los pares posibles ($\mathrm{Var}(\sum Y_i) = \sum \mathrm{Var}(Y_i) + 2\sum_{i < j} \mathrm{Cov}(Y_i, Y_j)$). Sin embargo, como los $n$ ensayos de Bernoulli son estocásticamente independientes por definición, todas las covarianzas cruzadas entre ensayos distintos se anulan ($\mathrm{Cov}(Y_i, Y_j) = 0$ para todo $i \neq j$), por lo que la varianza de la suma equivale exactamente a la suma de las varianzas individuales:

$$\mathrm{Var}(X) = \sum_{i=1}^{n} \mathrm{Var}(Y_i)$$

Sustituimos la varianza individual de cada ensayo de Bernoulli ($\mathrm{Var}(Y_i) = q(1 - q)$, deducida en la sección anterior) dentro de la sumatoria:

$$\mathrm{Var}(X) = \sum_{i=1}^{n} q(1 - q) = \underbrace{q(1 - q) + q(1 - q) + \dots + q(1 - q)}_{n \text{ veces}}$$

Al sumar los $n$ términos constantes idénticos, obtenemos la expresión cerrada de la varianza para la distribución Binomial:

$$\mathrm{Var}(X) = nq(1 - q)$$

## 3.3. Morfología de la Distribución Binomial según $q$

Para un número fijo de ensayos $n$, la silueta geométrica y la [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#4. Medidas de Tendencia Central y Asimetría|asimetría]] de la función de masa binomial dependen directamente de la posición del parámetro $q$ respecto al punto de equilibrio $0.5$:

- **Asimetría positiva o sesgo a la derecha ($q < 0.5$):** Cuando la probabilidad de éxito es baja, la mayor parte de la masa probabilística se concentra en valores pequeños cercanos a $0$, mientras que la función extiende una cola descendente hacia los valores grandes de $x$.

- **Simetría perfecta ($q = 0.5$):** Cuando el éxito y el fracaso son equiprobables, la distribución es completamente simétrica alrededor de su media $\mu = \frac{n}{2}$, cumpliéndose $p(x) = p(n - x)$ para todo $x \in \{0, 1, \dots, n\}$.

- **Asimetría negativa o sesgo a la izquierda ($q > 0.5$):** Cuando la probabilidad de éxito es alta, la masa de probabilidad se agrupa cerca del extremo superior $n$ y proyecta una cola alargada hacia los valores pequeños del recorrido.

![[PROBA 4-1 Modelos Discretos I - Distribuciones Uniforme Discreta, Bernoulli y Binomial - Comparación de la Asimetria Binomial.webp]]

> [!EXAMPLE] **Ejemplo 2:** Rendimiento al Bate en un Juego de Béisbol
> 
> En un partido de béisbol, un bateador posee un promedio de bateo histórico (‘Record Average’) de $200$, lo que significa que logra conectar un «hit» en una fracción $q = \frac{200}{1000} = 0.20$ de sus turnos al bate, asumiendo ensayos independientes con probabilidad constante. Si el jugador consume exactamente $n = 4$ turnos al bate durante el encuentro, calcule el número esperado de hits $\mathbb{E}[Y]$ y la probabilidad de que conecte $2$ o más hits.

En este problema cotidiano extraído de la estadística deportiva modelamos cada turno al bate como un ensayo binario independiente donde conectar un hit representa el «éxito» ($q = 0.20$) y salir «out» representa el «fracaso» ($1 - q = 0.80$). Dado que el número de turnos está fijado de antemano en $n = 4$, la cantidad total de hits sigue una distribución Binomial.

Lo que se busca es determinar primero el promedio teórico de hits en los cuatro turnos y luego calcular la probabilidad acumulada $\mathbb{P}(Y \ge 2)$ aplicando la [[PROBA 2-1 Espacios de Probabilidad y los Axiomas de Kolmogorov#2. La Función Probabilística|regla del complemento]] para evitar sumar tres términos binomiales por separado.

1. Definimos la variable aleatoria $Y =$ «cantidad de hits conectados en $4$ turnos al bate», establecemos el modelo $Y \sim \mathrm{Binomial}(n = 4; q = 0.20)$ sobre el recorrido $\mathbb{R}_Y = \{0, 1, 2, 3, 4\}$ y calculamos su esperanza matemática.

$$\mathbb{E}[Y] = nq = 4 \cdot (0.20) = 0.80\text{ hits}$$

2. Expresamos el evento de conectar $2$ o más hits mediante su complemento ($\mathbb{P}(Y \ge 2) = 1 - \mathbb{P}(Y \le 1)$), descomponiendo $\mathbb{P}(Y \le 1)$ como la suma de las probabilidades puntuales en $y = 0$ y $y = 1$.

$$\mathbb{P}(Y \ge 2) = 1 - \mathbb{P}(Y \le 1) = 1 - \big[p(0) + p(1)\big]$$

3. Evaluamos la FDP binomial en $y = 0$ y $y = 1$ sustituyendo $n = 4$, $q = 0.20$ y $1 - q = 0.80$.

$$p(0) = \binom{4}{0}(0.20)^0(0.80)^4 = 1 \cdot 1 \cdot 0.4096 = 0.4096$$

$$p(1) = \binom{4}{1}(0.20)^1(0.80)^3 = 4 \cdot (0.20) \cdot (0.512) = 0.4096$$

4. Restamos ambas probabilidades puntuales de la unidad para obtener la probabilidad exacta de lograr al menos dos hits en el partido.

$$\mathbb{P}(Y \ge 2) = 1 - (0.4096 + 0.4096) = 1 - 0.8192 = 0.1808 \quad (18.08\%)$$

# 4. Síntesis Comparativa

Aunque las distribuciones Uniforme Discreta, de Bernoulli y Binomial parten de supuestos distintos sobre la simetría y la repetición de los experimentos, mantienen vínculos algebraicos directos que permiten transformar unas en otras:

- **Reducción de la Binomial a un único ensayo:** Cuando el horizonte de repeticiones se fija en $n = 1$, la distribución Binomial colapsa exactamente en un ensayo elemental de Bernoulli: $\mathrm{Binomial}(1; q) \equiv \mathrm{Bernoulli}(q)$.

- **Equivalencia entre Uniforme Discreta y Bernoulli equilibrada:** Cuando una variable uniforme discreta se define sobre el soporte binario $\{0, 1\}$, cada desenlace recibe peso $\frac{1}{1 - 0 + 1} = \frac{1}{2}$, coincidiendo con $\mathrm{DUnif}(0; 1) \equiv \mathrm{Bernoulli}(0.5)$. En el caso límite degenerado donde $a = b$, toda la masa de probabilidad se concentra en un único punto ($\mathbb{P}(X = a) = 1$) y la varianza se anula ($\mathrm{Var}(X) = 0$).

- **Propiedad reproductiva de la Binomial bajo tasa común:** Si $X_1 \sim \mathrm{Binomial}(n_1; q)$ y $X_2 \sim \mathrm{Binomial}(n_2; q)$ son variables aleatorias independientes con la misma probabilidad de éxito $q$, su suma sigue también una distribución Binomial: $X_1 + X_2 \sim \mathrm{Binomial}(n_1 + n_2; q)$. Si las probabilidades de éxito difieren ($q_1 \neq q_2$), la suma deja de ser binomial.

- **Simetría complementaria entre éxitos y fracasos:** Si $X \sim \mathrm{Binomial}(n; q)$ contabiliza los éxitos en $n$ ensayos, la variable complementaria de fracasos $Y = n - X$ sigue una distribución $\mathrm{Binomial}(n; 1 - q)$, lo que permite invertir colas mediante $\mathbb{P}(X \ge k) = \mathbb{P}(Y \le n - k)$.

| **Característica**                | **Uniforme Discreta**                                                    | **Bernoulli**                                                                      | **Binomial**                                                                                                 |
| --------------------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Notación**                      | $X \sim \mathrm{DUnif}(a; b)$                                            | $Y \sim \mathrm{Bernoulli}(q)$                                                     | $X \sim \mathrm{Binomial}(n; q)$                                                                             |
| **Parámetros**                    | $a, b \in \mathbb{Z}$ con $a \le b$                                      | $q \in (0, 1)$                                                                     | $n \in \mathbb{N}, \; q \in (0, 1)$                                                                          |
| **Soporte ($\mathbb{R}_X$)**      | $\{a, a + 1, \dots, b\}$                                                 | $\{0, 1\}$                                                                         | $\{0, 1, 2, \dots, n\}$                                                                                      |
| **FDP**                           | $p(x) = \dfrac{1}{b - a + 1}$                                            | $p(y) = q^y (1 - q)^{1 - y}$                                                       | $p(x) = \dbinom{n}{x} q^x (1 - q)^{n - x}$                                                                   |
| **FDA**                           | $F(x) = \dfrac{\lfloor x \rfloor - a + 1}{b - a + 1}$ para $a \le x < b$ | $F(y) = \begin{cases} 0 & y < 0 \\ 1 - q & 0 \le y < 1 \\ 1 & y \ge 1 \end{cases}$ | $F(x) = \displaystyle\sum_{t=0}^{\lfloor x \rfloor} \dbinom{n}{t} q^t (1 - q)^{n - t}$ para $0 \le x < n$    |
| $\mathbb{E}[X]$                   | $\dfrac{a + b}{2}$                                                       | $q$                                                                                | $nq$                                                                                                         |
| $\mathrm{Var}(X)$)                | $\dfrac{(b - a + 1)^2 - 1}{12}$                                          | $q(1 - q)$                                                                         | $nq(1 - q)$                                                                                                  |
| **Tendencia Central y Asimetría** | Simétrica; no posee moda única (todos los puntos son equiprobables)      | Moda en $1$ si $q > 0.5$, en $0$ si $q < 0.5$; asimétrica salvo $q = 0.5$          | Moda en $\lfloor (n + 1)q \rfloor$; sesgo positivo ($q < 0.5$), simétrica ($q = 0.5$) o negativo ($q > 0.5$) |
| **Propiedad Distintiva**          | Equiprobabilidad absoluta; equivalente discreto de la regla de Laplace   | Unidad atómica binaria; varianza máxima en $q = 0.5$ ($V_{\max} = 0.25$)           | Suma de $n$ ensayos de Bernoulli i.i.d. con probabilidad constante                                           |

## 4.1. Criterios de Selección del Modelo

Para identificar qué distribución corresponde al enunciado de un problema, se debe analizar la naturaleza del experimento y la pregunta formulada:

- **Distribución Uniforme Discreta:** Se selecciona cuando el problema describe la extracción o elección aleatoria de un número entero dentro de un rango cerrado $[a, b]$ donde ningún resultado tiene ventaja física o probabilística sobre otro. Frases típicas incluyen «se elige un número entero al azar entre $a$ y $b$», «se lanza un dado equilibrado de $N$ caras» o «cada boleto numerado tiene exactamente la misma probabilidad de ser extraído».

- **Distribución de Bernoulli:** Se selecciona cuando el experimento consiste en realizar una única prueba que se clasifica de forma dicotómica («éxito» o «fracaso», «defectuoso» o «conforme», «sí» o «no») con una probabilidad conocida $q$. Se detecta cuando el enunciado evalúa un solo artículo, un único lanzamiento o el estado binario de un componente aislado.

- **Distribución Binomial:** Se selecciona cuando se repite un mismo ensayo binario un número fijo y conocido $n$ de veces bajo condiciones idénticas e independientes, y la variable aleatoria pregunta «cuántos éxitos se obtienen en total» sin importar el orden en que aparezcan. Sus señales clave son: $n$ fijado de antemano, independencia entre intentos (muestreo con reemplazo o sobre lotes muy grandes) y probabilidad de éxito $q$ constante en cada repetición.

## 4.2. Consideraciones Computacionales y Límites de Aplicación

Al evaluar probabilidades binomiales manualmente o mediante software, conviene tener presentes dos aspectos operativos adicionales:

- **Recurrencia de cálculo puntual y localización de la moda:** Para evitar evaluar factoriales repetidos al construir una tabla de probabilidades binomiales, cada término sucesivo se obtiene a partir del anterior mediante la relación recursiva $p(x + 1) = \frac{n - x}{x + 1} \cdot \frac{q}{1 - q} \, p(x)$, partiendo de $p(0) = (1 - q)^n$. Asimismo, si $(n + 1)q$ es un número entero, la distribución es bimodal con máximos iguales en $x_1 = (n + 1)q - 1$ y $x_2 = (n + 1)q$; si no es entero, la moda única reside en $\lfloor (n + 1)q \rfloor$.
    
- **Frontera de validez frente al muestreo sin reemplazo:** Si el enunciado indica que se extraen $n$ elementos **sin reposición** de una población finita de tamaño $N$, los ensayos dejan de ser independientes porque $q$ varía tras cada extracción. La distribución Binomial solo resulta válida como aproximación aceptable cuando la fracción muestreada no supera el $5\%$ de la población ($n/N \le 0.05$); de lo contrario, el modelo binomial sobreestima la varianza real del experimento.

# 5. Ejercicios Prácticos Resueltos

## 5.1. Deducción Analítica de Balanceo Uniforme

> [!EXAMPLE] **Ejemplo 3:** Asignación Equiprobable en un Clúster de Servidores
> 
> Un balanceador de carga elige aleatoriamente un servidor numerado del $10$ al $25$. Determine analíticamente la esperanza, la varianza y la probabilidad de que el servidor elegido tenga índice menor o igual a $18$.

En este ejercicio analizamos un mecanismo de reparto aleatorio donde cada servidor identificado dentro de un rango entero consecutivo tiene exactamente la misma probabilidad de ser seleccionado. La finalidad es caracterizar analíticamente el comportamiento del balanceador identificando los límites del soporte discreto, calculando el índice promedio esperado y su dispersión cuadrática, y evaluando la probabilidad acumulada hasta un umbral de índice determinado.

1. Definimos la variable aleatoria $X =$ «índice del servidor elegido», identificamos los parámetros enteros $a = 10$ y $b = 25$ de la distribución $X \sim \mathrm{DUnif}(10; 25)$, y calculamos la cardinalidad total del soporte.

$$a = 10, \quad b = 25 \implies N = b - a + 1 = 25 - 10 + 1 = 16\text{ servidores}$$

2. Calculamos la esperanza matemática $\mathbb{E}[X]$ determinando el punto medio aritmético entre los índices extremos del clúster.

$$\mathbb{E}[X] = \frac{a + b}{2} = \frac{10 + 25}{2} = \frac{35}{2} = 17.5$$

3. Determinamos la varianza $\mathrm{Var}(X)$ sustituyendo el total de servidores $N = 16$ en la expresión cerrada de dispersión de la uniforme discreta.

$$\mathrm{Var}(X) = \frac{(b - a + 1)^2 - 1}{12} = \frac{16^2 - 1}{12} = \frac{256 - 1}{12} = \frac{255}{12} = \frac{85}{4} = 21.25$$

4. Evaluamos la función de distribución acumulada en $x = 18$ contando los servidores favorables dentro del subconjunto $\{10, 11, \dots, 18\}$ y dividiendo entre el total de $16$ servidores disponibles.

$$\mathbb{P}(X \le 18) = F(18) = \frac{\lfloor 18 \rfloor - 10 + 1}{25 - 10 + 1} = \frac{9}{16} = 0.5625 \quad (56.25\%)$$

## 5.2. Control de Redundancia en Transmisión de Paquetes

> [!EXAMPLE] **Ejemplo 4:** Tolerancia a Fallos en una Trama de Red
> 
> En una transmisión de $n = 16$ paquetes, la probabilidad de error por paquete es $q = 0.15$. Calcule la probabilidad de que se corrompan exactamente $3$ paquetes, y la probabilidad de que colapse la comunicación si el sistema tolera hasta $2$ errores.

En este caso de estudio modelamos una trama de comunicaciones compuesta por un número fijo de paquetes independientes, donde cada paquete puede sufrir corrupción con probabilidad constante. Lo que se busca es evaluar primero la probabilidad puntual de registrar exactamente tres errores mediante la FDP binomial, y posteriormente determinar el riesgo de colapso del enlace (que ocurre cuando se superan los $2$ errores tolerados, es decir, $X > 2$) aprovechando la regla del complemento sobre las probabilidades acumuladas inferiores.

1. Definimos la variable aleatoria $X =$ «número de paquetes corruptos en la trama» con distribución $X \sim \mathrm{Binomial}(n = 16; q = 0.15)$ sobre el recorrido $\mathbb{R}_X = \{0, 1, \dots, 16\}$, e identificamos la probabilidad complementaria de transmisión íntegra $1 - q = 0.85$.

$$n = 16, \qquad q = 0.15, \qquad 1 - q = 0.85$$

2. Calculamos la probabilidad puntual de que se corrompan exactamente $3$ paquetes evaluando la FDP binomial en $x = 3$.

$$\mathbb{P}(X = 3) = p(3) = \binom{16}{3}(0.15)^3(0.85)^{13} = 560 \cdot (0.003375) \cdot (0.120905) \approx 0.2285 \quad (22.85\%)$$

3. Planteamos el evento de colapso de la comunicación como $\{X > 2\}$ (más de dos paquetes erróneos) y aplicamos la [[PROBA 2-1 Espacios de Probabilidad y los Axiomas de Kolmogorov#2. La Función Probabilística|regla del complemento]] para expresarlo en términos de los tres escenarios tolerables ($X = 0, 1, 2$).

$$\mathbb{P}(X > 2) = 1 - \mathbb{P}(X \le 2) = 1 - \big[p(0) + p(1) + p(2)\big]$$

4. Calculamos individualmente las probabilidades puntuales para $x = 0$, $x = 1$ y $x = 2$ mediante la fórmula binomial.

$$p(0) = \binom{16}{0}(0.15)^0(0.85)^{16} = 1 \cdot 1 \cdot 0.074251 \approx 0.0743$$

$$p(1) = \binom{16}{1}(0.15)^1(0.85)^{15} = 16 \cdot (0.15) \cdot (0.087354) \approx 0.2097$$

$$p(2) = \binom{16}{2}(0.15)^2(0.85)^{14} = 120 \cdot (0.0225) \cdot (0.102770) \approx 0.2775$$

5. Sumamos las probabilidades de operación tolerable y restamos el resultado de la unidad para obtener la probabilidad exacta de colapso de la comunicación.

$$\mathbb{P}(X \le 2) \approx 0.074251 + 0.209650 + 0.277478 = 0.561379$$

$$\mathbb{P}(X > 2) \approx 1 - 0.561379 = 0.438621 \approx 0.4386 \quad (43.86\%)$$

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