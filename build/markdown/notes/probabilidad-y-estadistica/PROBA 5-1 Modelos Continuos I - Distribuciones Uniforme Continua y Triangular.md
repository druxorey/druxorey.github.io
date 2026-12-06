---
created: 2026-05-14T00:03:00
title: Modelos Continuos I - Distribuciones Uniforme Continua y Triangular
semester: 4
subject:
  - "[[PROBA 0-0 Nota Informativa|Probabilidad y Estadística]]"
unit: 5
status: done
---

<h1 id="main-title"  align="center"> Distribuciones Uniforme Continua y Triangular </h1>

> [!TLDR] SÍNTESIS 
> La **distribución Uniforme Continua** y la **distribución Triangular** modelan magnitudes acotadas entre fronteras conocidas cuando se carece de registros históricos profundos o se cuenta con estimaciones heurísticas a tres puntos. Estas **variables aleatorias continuas** permiten cuantificar la esperanza matemática, la varianza y la probabilidad de eventos específicos mediante curvas de densidad y funciones acumuladas adaptadas a escenarios de ingeniería y simulación.

En numerosos casos, el resultado de una medición no puede tomar cualquier valor arbitrario sobre la recta real, sino que queda confinado dentro de dos fronteras conocidas: el tiempo que tarda un autobús urbano en pasar por una parada con frecuencia fija, el espesor de una lámina metálica tras pasar por una cortadora calibrada o la duración total de una reparación doméstica. Al tratarse de magnitudes continuas donde existen infinitos valores decimales posibles dentro del rango, asignar probabilidades mediante conteos aislados resulta inviable y exige construir curvas de densidad cuya área total sea igual a la unidad.

El primer problema que surge al modelar una magnitud acotada entre un límite inferior $a$ y un límite superior $b$ consiste en decidir cómo repartir esa unidad de probabilidad a lo largo del intervalo cuando no se dispone de registros históricos previos ni de indicios físicos que favorezcan alguna zona en particular. Para evitar introducir sesgos arbitrarios sin sustento empírico, el punto de partida natural consiste en asignar exactamente el mismo peso probabilístico a cualquier subintervalo de igual longitud, dando origen a la distribución Uniforme Continua.

# 1. Distribución Uniforme Continua

Cuando una [[PROBA 3-1 Variables Aleatorias#1. Variable Aleatoria|variable aleatoria continua]] $X$ está restringida al intervalo cerrado $[a, b]$ y no existe ninguna razón física, geométrica o estadística para suponer que ciertos valores ocurren con mayor frecuencia que otros, se aplica la **hipótesis de indiferencia analítica** (conocida también como principio de razón insuficiente). Bajo este criterio, la probabilidad de que $X$ caiga dentro de un subintervalo cualquiera depende única y exclusivamente de la longitud de dicho subintervalo, funcionando como la extensión directa del [[PROBA 2-1 Espacios de Probabilidad y los Axiomas de Kolmogorov#3. Enfoques Metodológicos de Asignación Probabilística|enfoque geométrico]] y la contraparte continua de la [[PROBA 4-1 Modelos Discretos I - Distribuciones Uniforme Discreta, Bernoulli y Binomial#1. Distribución Uniforme Discreta|distribución Uniforme Discreta]].

## 1.1. Formulación Paramétrica y Geometría de la Densidad

> [!QUOTE] **Definición Formal 1:** Distribución Uniforme Continua
> 
> Sea $X$ una variable aleatoria continua. Se dice que $X$ sigue una **distribución Uniforme Continua** sobre el intervalo cerrado $[a, b]$, denotada como $X \sim U(a, b)$ o $X \sim \mathrm{Unif}(a; b)$, si su densidad de probabilidad permanece constante a lo largo de todo su recorrido.
> 
> - **Parámetros y recorrido:** $a, b \in \mathbb{R}$ sujetos a $a < b$, con recorrido compacto:
> 
> $$\mathbb{R}_X = [a, b]$$
> 
> - **Función de Densidad de Probabilidad (FDP):**
> 
> $$f(x) = \begin{cases} \dfrac{1}{b - a} & \text{si } a \le x \le b \\ 0 & \text{en otro caso} \end{cases}$$
> 
> - **Función de Distribución Acumulada (FDA):**
> 
> $$F(x) = \mathbb{P}(X \le x) = \begin{cases} 0 & \text{si } x < a \\ \dfrac{x - a}{b - a} & \text{si } a \le x \le b \\ 1 & \text{si } x > b \end{cases}$$

Esta distribución funciona exactamente como una regla rígida de longitud $b - a$ sobre la cual se esparce una capa perfectamente pareja de arena fina. Como la cantidad total de arena representa la certeza absoluta ($1$) y su grosor es idéntico en cada milímetro desde $a$ hasta $b$, la altura de la capa no puede variar de un punto a otro. Si el intervalo es muy estrecho, la capa de arena será alta; si el intervalo es muy amplio, la misma cantidad de arena deberá estirarse y su altura será baja.

La justificación analítica de la [[PROBA 3-1 Variables Aleatorias#2. Función de Densidad de Probabilidad|función de densidad de probabilidad]] parte del axioma de normalización de los [[PROBA 2-1 Espacios de Probabilidad y los Axiomas de Kolmogorov#2. La Función Probabilística|axiomas de Kolmogórov]], el cual exige que el área total encerrada bajo $f(x)$ sea igual a $1$. Como la región delimitada sobre $[a, b]$ es un rectángulo de base $b - a$ y altura constante $h$, imponer que $\text{Base} \times \text{Altura} = (b - a) \cdot h = 1$ fija de manera única la altura $h = \frac{1}{b - a}$. Además, al tratarse de una variable continua, se cumple la [[PROBA 3-1 Variables Aleatorias#4. Operatoria de Intervalos e Inversión Analítica|indiferencia de extremos en intervalos continuos]], por lo que incluir o excluir los bordes $a$ y $b$ no altera ninguna probabilidad.

Para deducir la [[PROBA 3-1 Variables Aleatorias#3. Función de Distribución Acumulada (FDA)|función de distribución acumulada]] $F(x) = \mathbb{P}(X \le x)$ en el tramo activo $a \le x \le b$, integramos la densidad constante desde el extremo inferior $a$ hasta un umbral arbitrario $x$:

$$F(x) = \int_{-\infty}^{x} f(t)\,dt = \int_{a}^{x} \frac{1}{b - a}\,dt = \frac{1}{b - a} \int_{a}^{x} 1\,dt = \frac{1}{b - a}\big[t\big]_{a}^{x} = \frac{x - a}{b - a}$$

Geométricamente, $F(x)$ describe una recta diagonal con pendiente constante $\frac{1}{b - a}$ que parte de $(a, 0)$ y alcanza $(b, 1)$, indicando que la probabilidad se acumula a ritmo uniforme conforme se avanza a través del soporte.

![[PROBA 5-1 Modelos Continuos I - Distribuciones Uniforme Continua y Triangular - Distribución Uniforme Contínua.webp]]

## 1.2. Deducción de la Esperanza Matemática

Para determinar el punto de equilibrio de una variable $X \sim U(a, b)$, partimos de la definición formal de [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#1. Esperanza Matemática|esperanza matemática]] continua evaluada sobre el intervalo $[a, b]$:

$$\mathbb{E}[X] = \int_{-\infty}^{+\infty} x \cdot f(x)\,dx = \int_{a}^{b} x \left(\frac{1}{b - a}\right) dx$$

Extraemos el factor constante $\frac{1}{b - a}$ fuera de la integral por linealidad e integramos la potencia lineal $x$:

$$\mathbb{E}[X] = \frac{1}{b - a} \int_{a}^{b} x\,dx = \frac{1}{b - a}\left[\frac{x^2}{2}\right]_{a}^{b} = \frac{b^2 - a^2}{2(b - a)}$$

Factorizamos el numerador aplicando el producto notable de diferencia de cuadrados, $b^2 - a^2 = (b - a)(a + b)$, y simplificamos el factor común $(b - a) \neq 0$:

$$\mathbb{E}[X] = \frac{(b - a)(a + b)}{2(b - a)} = \frac{a + b}{2}$$

En consecuencia, el centro de masa de una distribución uniforme continua recae exactamente en el punto medio aritmético del intervalo $[a, b]$, reflejando su perfecta simetría geométrica.

## 1.3. Deducción de la Varianza

Para cuantificar la dispersión cuadrática alrededor de la media $\mu = \frac{a + b}{2}$, aplicamos el [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#3. Medidas de Dispersión y Escalamiento|teorema de König]], que relaciona la varianza con los dos primeros momentos ordinarios:

$$\mathrm{Var}(X) = \mathbb{E}[X^2] - \big(\mathbb{E}[X]\big)^2$$

Calculamos en primer lugar el segundo momento ordinario $\mathbb{E}[X^2]$ integrando $x^2 f(x)$ a lo largo del soporte $[a, b]$:

$$\mathbb{E}[X^2] = \int_{a}^{b} x^2 \left(\frac{1}{b - a}\right) dx = \frac{1}{b - a}\left[\frac{x^3}{3}\right]_{a}^{b} = \frac{b^3 - a^3}{3(b - a)}$$

Aplicamos la identidad algebraica de factorización para la diferencia de cubos, $b^3 - a^3 = (b - a)(a^2 + ab + b^2)$, y cancelamos el término $(b - a)$:

$$\mathbb{E}[X^2] = \frac{(b - a)(a^2 + ab + b^2)}{3(b - a)} = \frac{a^2 + ab + b^2}{3}$$

Sustituimos el segundo momento ordinario y el cuadrado de la esperanza matemática en la expresión del teorema de König:

$$\mathrm{Var}(X) = \frac{a^2 + ab + b^2}{3} - \left(\frac{a + b}{2}\right)^2 = \frac{a^2 + ab + b^2}{3} - \frac{a^2 + 2ab + b^2}{4}$$

Homogeneizamos las fracciones bajo el mínimo común múltiplo $12$ y desarrollamos los productos en el numerador:

$$\mathrm{Var}(X) = \frac{4(a^2 + ab + b^2) - 3(a^2 + 2ab + b^2)}{12} = \frac{4a^2 + 4ab + 4b^2 - 3a^2 - 6ab - 3b^2}{12}$$

Agrupamos los términos semejantes y reconocemos el trinomio cuadrado perfecto $(b - a)^2$:

$$\mathrm{Var}(X) = \frac{a^2 - 2ab + b^2}{12} = \frac{(b - a)^2}{12}$$

Este resultado demuestra que la varianza de una variable uniforme continua es invariante ante desplazamientos sobre la recta real y depende exclusivamente del cuadrado de la longitud del intervalo $(b - a)^2$.

> [!EXAMPLE] **Ejemplo 1:** Tiempo de Espera en una Parada de Autobús Urbano
> Un autobús urbano pasa por una estación con una frecuencia exacta de $12\text{ minutos}$. Un pasajero llega a la parada en un instante cualquiera sin conocer el horario de salida de las unidades, por lo que su tiempo de espera $X$ (en minutos) sigue una distribución uniforme continua en el intervalo $[0, 12]$. Calcule el tiempo promedio de espera, su desviación estándar y la probabilidad de que el pasajero deba esperar más de $9\text{ minutos}$.

En este ejercicio cotidiano la llegada aleatoria del pasajero dentro de un ciclo regular de $12\text{ minutos}$ hace que cualquier instante de espera sea igualmente factible. Lo que se busca es identificar los parámetros extremos del intervalo continuo, calcular las medidas de localización y dispersión características del modelo uniforme, y evaluar la probabilidad de superar un umbral de espera empleando la función de distribución acumulada y la regla del complemento.

1. Definimos la variable aleatoria $X =$ «tiempo de espera del pasajero en minutos», establecemos el modelo $X \sim U(0, 12)$ con parámetros $a = 0$ y $b = 12$, y calculamos el tiempo esperado de espera.

$$\mathbb{E}[X] = \frac{a + b}{2} = \frac{0 + 12}{2} = 6\text{ min}$$

2. Calculamos la varianza $\mathrm{Var}(X)$ a partir de la amplitud del intervalo y extraemos su raíz cuadrada no negativa para obtener la desviación estándar $\sigma$ en minutos lineales.

$$\mathrm{Var}(X) = \frac{(b - a)^2}{12} = \frac{(12 - 0)^2}{12} = \frac{144}{12} = 12\text{ min}^2 \implies \sigma = \sqrt{12} = 2\sqrt{3} \approx 3.4641\text{ min}$$

3. Planteamos el evento de esperar más de $9\text{ minutos}$ ($\{X > 9\}$) mediante la [[PROBA 2-1 Espacios de Probabilidad y los Axiomas de Kolmogorov#2. La Función Probabilística|regla del complemento]] y evaluamos la FDA en $x = 9$.

$$\mathbb{P}(X > 9) = 1 - \mathbb{P}(X \le 9) = 1 - F(9) = 1 - \frac{9 - 0}{12 - 0} = 1 - \frac{3}{4} = \frac{1}{4} = 0.25 \quad (25\%)$$

# 2. Distribución Triangular

Aunque la distribución Uniforme Continua resulta adecuada ante una ausencia total de información interna, en la práctica cotidiana y en la planificación de proyectos rara vez se opera bajo ignorancia absoluta. Con frecuencia se conocen los límites extremos de una magnitud (un escenario mínimo optimista y un escenario máximo pesimista), pero la experiencia permite identificar además un valor típico o **más probable** alrededor del cual tiende a concentrarse el fenómeno.

Utilizar un modelo uniforme en estas circunstancias desperdicia el conocimiento acumulado y asigna la misma densidad a los extremos improbables que al centro habitual del proceso. Por otro lado, ajustar distribuciones suaves complejas requiere grandes volúmenes de datos históricos que suelen ser inexistentes cuando se evalúa una tarea nueva o un juicio experto. La solución directa a este problema es la **distribución Triangular**, construida mediante una estimación heurística a tres puntos.

## 2.1. Modelado Heurístico a Tres Puntos

> [!QUOTE] **Definición Formal 2:** Distribución Triangular
> Sea $X$ una variable aleatoria continua. Se dice que $X$ sigue una **distribución Triangular** con parámetros $a$, $b$ y $c$, denotada como $X \sim \mathrm{Triangular}(a, b, c)$, si su función de densidad adopta la forma de un triángulo sustentado sobre el intervalo cerrado $[a, b]$ con vértice superior en el punto modal $c$.
> * **Parámetros y recorrido:** Tres escalares reales $a, b, c \in \mathbb{R}$ tales que $a < b$ y $a \le c \le b$, donde $a$ es el límite inferior (estimación optimista), $b$ es el límite superior (estimación pesimista) y $c$ es la [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#4. Medidas de Tendencia Central y Asimetría|moda]] (estimación más probable). El recorrido es:
> 
> 
> $$\mathbb{R}_X = [a, b]$$
> 
> 
> * **Función de Densidad de Probabilidad (FDP):** Para $a < c < b$,
> 
> 
> $$f(x) = \begin{cases} \dfrac{2(x - a)}{(b - a)(c - a)} & \text{si } a \le x \le c \\ \dfrac{2(b - x)}{(b - a)(b - c)} & \text{si } c < x \le b \\ 0 & \text{en otro caso} \end{cases}$$
> 
> 
> * **Función de Distribución Acumulada (FDA):**
> 
> 
> $$F(x) = \mathbb{P}(X \le x) = \begin{cases} 0 & \text{si } x < a \\ \dfrac{(x - a)^2}{(b - a)(c - a)} & \text{si } a \le x \le c \\ 1 - \dfrac{(b - x)^2}{(b - a)(b - c)} & \text{si } c < x \le b \\ 1 & \text{si } x > b \end{cases}$$
> 
> 

Imaginemos un reloj de arena cuya boquilla superior permanece fija sobre una marca $c$ situada entre dos paredes verticales en $a$ y $b$. Al caer los granos de arena sobre la base horizontal, se acumula un montículo triangular cuya cúspide apunta directamente hacia $c$: cuanto más cerca nos encontramos de $c$, mayor es la concentración de arena; conforme avanzamos hacia los bordes $a$ y $b$, la altura del montículo desciende en línea recta hasta anularse por completo en los extremos. Si la boquilla está centrada entre las paredes, el montículo es simétrico; si está desplazada hacia un lado, una ladera resulta más empinada y la otra más extendida.

## 2.2. Deducción de la FDP

La expresión analítica de $f(x)$ se obtiene imponiendo el axioma de área unitaria sobre la geometría del triángulo formado en el plano cartesiano. La figura posee una base horizontal de longitud $b - a$ y una altura máxima desconocida $h$ situada exactamente sobre la abscisa modal $c$. Igualando el área del triángulo a la unidad:

$$\text{Área} = \frac{\text{Base} \cdot \text{Altura}}{2} = \frac{(b - a) \cdot h}{2} = 1 \implies h = \frac{2}{b - a}$$

Conocidas las coordenadas de los tres vértices del triángulo —el extremo izquierdo $(a, 0)$, el pico modal $\left(c, \frac{2}{b - a}\right)$ y el extremo derecho $(b, 0)$—, deducimos las ecuaciones de las dos rectas que delimitan la densidad:

**Tramo ascendente ($a \le x \le c$):** Conecta el vértice $(a, 0)$ con la cúspide $\left(c, \frac{2}{b - a}\right)$. Su pendiente $m_1$ es:

$$m_1 = \frac{\dfrac{2}{b - a} - 0}{c - a} = \frac{2}{(b - a)(c - a)}$$

Aplicando la ecuación punto-pendiente $y - y_0 = m_1(x - x_0)$ anclada en $(a, 0)$, resulta:

$$f(x) = \frac{2(x - a)}{(b - a)(c - a)}$$

**Tramo descendente ($c < x \le b$):** Conecta la cúspide $\left(c, \frac{2}{b - a}\right)$ con el vértice $(b, 0)$. Su pendiente $m_2$ es:

$$m_2 = \frac{0 - \dfrac{2}{b - a}}{b - c} = -\frac{2}{(b - a)(b - c)}$$

Aplicando la ecuación punto-pendiente anclada en $(b, 0)$, obtenemos:

$$f(x) = -\frac{2(x - b)}{(b - a)(b - c)} = \frac{2(b - x)}{(b - a)(b - c)}$$

(En los casos límite degenerados en que la moda coincide con uno de los extremos, $c = a$ o $c = b$, el triángulo se convierte en un triángulo rectángulo y únicamente sobrevive el tramo descendente o el ascendente, respectivamente).

## 2.3. Deducción de la FDA

Dado que la función de densidad está compuesta por dos segmentos lineales, su integral definida produce dos arcos parabólicos empalmados en $x = c$.

**Primer tramo ($a \le x \le c$):** Integramos la recta ascendente desde el extremo inferior $a$ hasta el punto de corte $x$:

$$F(x) = \int_{a}^{x} \frac{2(t - a)}{(b - a)(c - a)}\,dt = \frac{2}{(b - a)(c - a)}\left[\frac{(t - a)^2}{2}\right]_{a}^{x} = \frac{(x - a)^2}{(b - a)(c - a)}$$

Al evaluar la segunda derivada de este primer tramo obtenemos $F''(x) = \frac{2}{(b - a)(c - a)} > 0$, lo que demuestra que antes de alcanzar la moda la curva acumulada es **cóncava hacia arriba** (el ritmo de acumulación de probabilidad se acelera cuadráticamente).

**Segundo tramo ($c < x \le b$):** Para evitar integrar desde $a$ pasando por el vértice $c$, calculamos directamente el área de la cola derecha $\mathbb{P}(X > x) = 1 - F(x)$ integrando el tramo descendente desde $x$ hasta $b$:

$$1 - F(x) = \int_{x}^{b} \frac{2(b - t)}{(b - a)(b - c)}\,dt = \frac{2}{(b - a)(b - c)}\left[-\frac{(b - t)^2}{2}\right]_{x}^{b} = \frac{(b - x)^2}{(b - a)(b - c)}$$

Despejando $F(x)$ de la igualdad anterior se obtiene:

$$F(x) = 1 - \frac{(b - x)^2}{(b - a)(b - c)}$$

En este segundo tramo, la segunda derivada es $F''(x) = -\frac{2}{(b - a)(b - c)} < 0$, confirmando que después de superar la moda la función acumulada pasa a ser **cóncava hacia abajo** (convexa respecto al eje superior, desacelerando progresivamente su crecimiento hasta volverse tangente a la recta $y = 1$ en $x = b$).

Al evaluar ambos tramos en el punto de transición $x = c$, comprobamos que la FDA empalma de manera continua sin saltos:

$$F(c^-) = \frac{(c - a)^2}{(b - a)(c - a)} = \frac{c - a}{b - a}, \qquad F(c^+) = 1 - \frac{(b - c)^2}{(b - a)(b - c)} = 1 - \frac{b - c}{b - a} = \frac{c - a}{b - a}$$

![[PROBA 5-1 Modelos Continuos I - Distribuciones Uniforme Continua y Triangular - Distribución Triangular.webp]]

## 2.4. Centroide, Varianza y Análisis de Asimetría

Para calcular la esperanza matemática de $X \sim \mathrm{Triangular}(a, b, c)$, particionamos la integral $\int_{a}^{b} x\,f(x)\,dx$ en los dos tramos de la densidad:

$$\mathbb{E}[X] = \int_{a}^{c} x \cdot \frac{2(x - a)}{(b - a)(c - a)}\,dx + \int_{c}^{b} x \cdot \frac{2(b - x)}{(b - a)(b - c)}\,dx$$

Aplicamos los cambios de variable $u = x - a$ ($x = u + a$) en la primera integral y $v = b - x$ ($x = b - v$) en la segunda integral para simplificar los límites de evaluación:

$$I_1 = \frac{2}{(b - a)(c - a)} \int_{0}^{c - a} (u^2 + au)\,du = \frac{2}{(b - a)(c - a)}\left[\frac{u^3}{3} + \frac{a u^2}{2}\right]_{0}^{c - a} = \frac{(c - a)(a + 2c)}{3(b - a)}$$

$$I_2 = \frac{2}{(b - a)(b - c)} \int_{0}^{b - c} (bv - v^2)\,dv = \frac{2}{(b - a)(b - c)}\left[\frac{b v^2}{2} - \frac{v^3}{3}\right]_{0}^{b - c} = \frac{(b - c)(b + 2c)}{3(b - a)}$$

Sumando ambas contribuciones, expandiendo los productos y factorizando el numerador mediante diferencia de cuadrados:

$$\mathbb{E}[X] = I_1 + I_2 = \frac{(ac + 2c^2 - a^2 - 2ac) + (b^2 + bc - 2c^2)}{3(b - a)} = \frac{(b^2 - a^2) + c(b - a)}{3(b - a)} = \frac{(b - a)(a + b + c)}{3(b - a)}$$

Tras cancelar el factor común $(b - a)$, se obtiene la fórmula del **centroide simple** de un triángulo:

$$\mathbb{E}[X] = \mu = \frac{a + b + c}{3}$$

De manera análoga, evaluando el segundo momento ordinario $\mathbb{E}[X^2]$ sobre ambos tramos y restando $\mu^2$ mediante el teorema de König, se deduce la varianza poblacional del modelo triangular:

$$\mathrm{Var}(X) = \sigma^2 = \frac{a^2 + b^2 + c^2 - ab - ac - bc}{18}$$

La comparación entre la media $\mu = \frac{a + b + c}{3}$ y la moda $c$ caracteriza de forma inmediata la [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#4. Medidas de Tendencia Central y Asimetría|asimetría]] de la distribución:

* **Simetría perfecta ($\mu = c$):** Ocurre cuando la moda coincide exactamente con el punto medio del intervalo, $c = \frac{a + b}{2}$. El triángulo es isósceles y la media, la mediana y la moda coinciden en el mismo punto.
* **Asimetría positiva o sesgo a la derecha ($\mu > c$):** Ocurre cuando la moda está desplazada hacia el extremo optimista ($c < \frac{a + b}{2}$). La cola derecha hacia $b$ es más larga y arrastra el centro de masa por encima del valor más probable ($\mu - c = \frac{a + b - 2c}{3} > 0$).
* **Asimetría negativa o sesgo a la izquierda ($\mu < c$):** Ocurre cuando la moda está desplazada hacia el extremo pesimista ($c > \frac{a + b}{2}$). La cola izquierda hacia $a$ desplaza el promedio por debajo de la moda ($\mu - c = \frac{a + b - 2c}{3} < 0$).

> [!QUESTION] **Génesis Aditiva de la Distribución Triangular Simétrica**
> Si se suman dos variables aleatorias independientes e idénticamente distribuidas según una uniforme estándar, $S = U_1 + U_2$ con $U_1, U_2 \sim U(0, 1)$, la variable resultante $S$ no es uniforme, sino que sigue exactamente una distribución $\mathrm{Triangular}(a = 0, b = 2, c = 1)$. Esto se debe a que existe una única forma de obtener los extremos $S = 0$ o $S = 2$, mientras que los valores intermedios cercanos a $S = 1$ pueden formarse mediante infinitas combinaciones complementarias de ambos sumandos, concentrando allí la máxima densidad de probabilidad.

> [!EXAMPLE] **Ejemplo 2:** Estimación de Tiempo de Traslado por Carretera
> Un conductor que viaja diariamente entre dos ciudades estima, con base en su experiencia, que el trayecto toma un mínimo absoluto de $a = 40\text{ minutos}$ cuando la autopista está completamente despejada, un máximo pesimista de $b = 100\text{ minutos}$ cuando ocurren congestiones severas, y que lo más probable es tardar $c = 55\text{ minutos}$. Modelando el tiempo de viaje mediante una distribución triangular, calcule el tiempo promedio esperado de traslado, la probabilidad de llegar en menos de $50\text{ minutos}$ y la probabilidad de que el viaje supere los $70\text{ minutos}$.

En este ejercicio cotidiano disponemos de tres anclas heurísticas sobre una magnitud continua: un límite mínimo, un límite máximo y una moda claramente desplazada hacia el escenario favorable. La finalidad es aplicar la distribución Triangular para determinar el tiempo promedio esperado verificando el efecto de la asimetría positiva, y evaluar dos probabilidades de intervalo ubicadas a distintos lados de la moda empleando los dos tramos parabólicos de la función de distribución acumulada.

1. Definimos la variable aleatoria $X =$ «tiempo de traslado en minutos», establecemos el modelo $X \sim \mathrm{Triangular}(a = 40, b = 100, c = 55)$ sobre $\mathbb{R}_X = [40, 100]$, y calculamos su esperanza matemática mediante la fórmula del centroide.

$$\mathbb{E}[X] = \mu = \frac{40 + 100 + 55}{3} = \frac{195}{3} = 65\text{ min}$$

2. Observamos que, debido a la extensa cola hacia el escenario pesimista de $100\text{ minutos}$, el promedio esperado ($\mu = 65\text{ min}$) supera en $10\text{ minutos}$ al tiempo más probable ($c = 55\text{ min}$). Para hallar la probabilidad de llegar en menos de $50\text{ minutos}$, ubicamos $x = 50$ en el primer tramo ($40 \le 50 \le 55$) y evaluamos la expresión cuadrática ascendente de la FDA.

$$\mathbb{P}(X < 50) = F(50) = \frac{(50 - 40)^2}{(100 - 40)(55 - 40)} = \frac{10^2}{60 \cdot 15} = \frac{100}{900} = \frac{1}{9} \approx 0.1111 \quad (11.11\%)$$

3. Para calcular la probabilidad de que el trayecto dure más de $70\text{ minutos}$, ubicamos $x = 70$ en el segundo tramo ($55 < 70 \le 100$) y evaluamos directamente el complemento de la FDA sobre la cola derecha.

$$\mathbb{P}(X > 70) = 1 - F(70) = \frac{(100 - 70)^2}{(100 - 40)(100 - 55)} = \frac{30^2}{60 \cdot 45} = \frac{900}{2700} = \frac{1}{3} \approx 0.3333 \quad (33.33\%)$$

# 3. Síntesis Comparativa

Las distribuciones Uniforme Continua y Triangular comparten un soporte real acotado $[a, b]$ y una geometría poligonal elemental, lo que les confiere propiedades analíticas muy limpias bajo transformaciones lineales y cálculos de percentiles:

- **Invarianza ante transformaciones lineales afines:** Ambas familias son cerradas frente a cambios de escala y traslación. Si $X \sim U(a, b)$ y $\alpha > 0$, entonces $Y = \alpha X + \beta \sim U(\alpha a + \beta, \alpha b + \beta)$; de forma análoga, si $X \sim \mathrm{Triangular}(a, b, c)$ y $\alpha > 0$, entonces $Y = \alpha X + \beta \sim \mathrm{Triangular}(\alpha a + \beta, \alpha b + \beta, \alpha c + \beta)$ (si $\alpha < 0$, los límites inferior y superior invierten su orden). En particular, toda variable uniforme o triangular puede proyectarse al intervalo estándar $[0, 1]$ mediante la transformación $Z = \frac{X - a}{b - a}$.
    
- **Cálculo cerrado de la mediana en la distribución Triangular:** Mientras que en la Uniforme Continua la mediana coincide siempre con el punto medio $\frac{a + b}{2}$, en una distribución Triangular asimétrica la mediana $m$ depende de si la moda $c$ se ubica a la derecha o a la izquierda del centro del intervalo (ya que $F(c) = \frac{c - a}{b - a}$):
	
$$m = \begin{cases} a + \sqrt{\dfrac{(b - a)(c - a)}{2}} & \text{si } c \ge \dfrac{a + b}{2} \\[10pt] b - \sqrt{\dfrac{(b - a)(b - c)}{2}} & \text{si } c < \dfrac{a + b}{2} \end{cases}$$
    
- **Relación límite de casos degenerados:** Cuando en una distribución Triangular la moda coincide con uno de los extremos ($c = a$ o $c = b$), el triángulo se convierte en un triángulo rectángulo y su varianza se simplifica exactamente a $\mathrm{Var}(X) = \frac{(b - a)^2}{18}$.

| **Característica**                | **Uniforme Continua**                                                              | **Triangular**                                                                                                                                 |
| --------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Notación**                      | $X \sim U(a, b)$ o $X \sim \mathrm{Unif}(a; b)$                                    | $X \sim \mathrm{Triangular}(a, b, c)$                                                                                                          |
| **Parámetros**                    | $a, b \in \mathbb{R}$ con $a < b$                                                  | $a, b, c \in \mathbb{R}$ con $a < b$ y $a \le c \le b$                                                                                         |
| **Soporte ($\mathbb{R}_X$)**      | $[a, b]$                                                                           | $[a, b]$                                                                                                                                       |
| **FDP**                           | $f(x) = \dfrac{1}{b - a}$ para $a \le x \le b$                                     | $f(x) = \begin{cases} \dfrac{2(x - a)}{(b - a)(c - a)} & a \le x \le c \\ \dfrac{2(b - x)}{(b - a)(b - c)} & c < x \le b \end{cases}$          |
| **FDA**                           | $F(x) = \dfrac{x - a}{b - a}$ para $a \le x \le b$                                 | $F(x) = \begin{cases} \dfrac{(x - a)^2}{(b - a)(c - a)} & a \le x \le c \\ 1 - \dfrac{(b - x)^2}{(b - a)(b - c)} & c < x \le b \end{cases}$    |
| $\mathbb{E}[X]$                   | $\dfrac{a + b}{2}$                                                                 | $\dfrac{a + b + c}{3}$                                                                                                                         |
| $\mathrm{Var}(X)$                 | $\dfrac{(b - a)^2}{12}$                                                            | $\dfrac{a^2 + b^2 + c^2 - ab - ac - bc}{18}$                                                                                                   |
| **Tendencia Central y Asimetría** | Simétrica perfecta ($\mu = m = \frac{a + b}{2}$); sin moda única                   | Moda única en $c$; simétrica si $c = \frac{a + b}{2}$, sesgada a la derecha si $c < \frac{a + b}{2}$ y a la izquierda si $c > \frac{a + b}{2}$ |
| **Propiedad Distintiva**          | Densidad constante; la probabilidad de un subintervalo depende solo de su longitud | Modelado heurístico a tres puntos; la suma de dos $U(0, 1)$ i.i.d. genera $\mathrm{Triangular}(0, 2, 1)$                                       |

## 3.1. Criterios de Selección del Modelo

Ambas distribuciones se aplican exclusivamente a magnitudes continuas restringidas entre dos fronteras finitas conocidas, diferenciándose por el nivel de información disponible dentro del intervalo:

- **Distribución Uniforme Continua:** Se selecciona cuando una magnitud continua está acotada entre un valor mínimo $a$ y un máximo $b$, y el problema establece o implica que todos los subintervalos de igual longitud tienen exactamente la misma probabilidad, sin mencionar ningún valor central más frecuente. Se detecta mediante expresiones como «se elige un número real al azar en $[a, b]$», «el tiempo de llegada se distribuye uniformemente entre $a$ y $b$ minutos» o «el error de redondeo oscila homogéneamente entre $-0.5$ y $0.5$».
    
- **Distribución Triangular:** Se selecciona cuando el enunciado proporciona tres anclas numéricas sobre una magnitud continua: un límite inferior optimista ($a$), un límite superior pesimista ($b$) y un valor más probable o moda ($c$). Es el modelo estándar cuando se describen estimaciones expertas o tiempos de ejecución de tareas con frases como «tarda como mínimo $a$, como máximo $b$, pero lo más frecuente es que tome $c$».
    
- **Indiferencia de desigualdades estrictas:** Al tratarse de variables continuas en ambos casos, expresiones como $\mathbb{P}(X < x_0)$ y $\mathbb{P}(X \le x_0)$ son numéricamente idénticas y se evalúan directamente con $F(x_0)$.

## 3.2. Compromisos en Modelos de Simulación

Al construir modelos de simulación estocástica (como simulaciones de Monte Carlo para estimación de costos, tiempos de entrega o tolerancias físicas), elegir entre ambas distribuciones introduce compromisos relevantes en la valoración del riesgo:

- **Sobreestimación de eventos extremos bajo el modelo Uniforme:** Suponer una distribución $U(a, b)$ asigna exactamente la misma densidad de muestreo a las vecindades de las fronteras $a$ y $b$ que a cualquier punto interior. En simulaciones de planificación o análisis de riesgos, esto genera una frecuencia artificialmente elevada de escenarios extremos (tanto hiperoptimistas como catastróficos), inflando la varianza de salida. De hecho, cuando el vértice modal se ubica en el centro ($c = \frac{a + b}{2}$), la varianza de la triangular se reduce a $\frac{(b - a)^2}{24}$, exactamente la mitad de la varianza uniforme $\frac{(b - a)^2}{12}$.
    
- **Moderación de colas frente a fenómenos no acotados:** Sustituir la densidad plana por una triangular concentra la masa alrededor del juicio heurístico ($c$) y amortigua linealmente la densidad hacia cero en ambos extremos, permitiendo capturar sesgos reales sin exagerar los límites absolutos. No obstante, si el fenómeno físico carece de topes rígidos o presenta colas suaves extendidas, tanto la Uniforme como la Triangular truncan artificialmente los valores atípicos, siendo preferible recurrir a modelos de soporte infinito o semi-infinito.

# 4. Ejercicios Prácticos Resueltos

## 4.1. Control de Tolerancia en Corte Mecánico de Placas

> [!EXAMPLE] **Ejemplo 3:** Control de Tolerancia en Placas de Circuito Impreso
> El grosor de una placa de circuito impreso sigue una distribución uniforme continua $U(1.8, 2.4)\text{ mm}$. Calcule la media, la desviación estándar y la probabilidad de que una placa sea descartada si el cliente exige un espesor mayor a $2.25\text{ mm}$.

En este caso de estudio aplicamos la distribución Uniforme Continua a un proceso industrial de corte mecánico donde el grosor de las piezas fluctúa de manera homogénea dentro de un margen de tolerancia fijado por la maquinaria. Lo que se busca es caracterizar el espesor promedio esperado y la variabilidad típica de la línea de producción mediante la media y la desviación estándar.

Adicionalmente, el problema plantea una condición de aceptación del cliente ($X > 2.25\text{ mm}$), por lo que el evento complementario de descarte corresponde a producir una placa con espesor menor o igual a $2.25\text{ mm}$ ($X \le 2.25\text{ mm}$), magnitud que evaluaremos directamente mediante la función de distribución acumulada.

1. Definimos la variable aleatoria $X =$ «grosor de la placa en milímetros» con distribución $X \sim U(1.8, 2.4)$, identificamos los parámetros $a = 1.8\text{ mm}$ y $b = 2.4\text{ mm}$, y calculamos la media poblacional $\mu = \mathbb{E}[X]$.

$$\mu = \mathbb{E}[X] = \frac{1.8 + 2.4}{2} = \frac{4.2}{2} = 2.1\text{ mm}$$

2. Determinamos la varianza $\mathrm{Var}(X)$ y extraemos su raíz cuadrada no negativa para obtener la desviación estándar $\sigma$ expresada en milímetros.

$$\mathrm{Var}(X) = \frac{(2.4 - 1.8)^2}{12} = \frac{(0.6)^2}{12} = \frac{0.36}{12} = 0.03\text{ mm}^2 \implies \sigma = \sqrt{0.03} \approx 0.1732\text{ mm}$$

3. Traducimos la condición de rechazo (no cumplir el requisito $X > 2.25\text{ mm}$) como el evento $\{X \le 2.25\}$ y evaluamos la FDA uniforme en $x = 2.25$, concluyendo que el $75\%$ de las placas producidas bajo esta calibración serán descartadas.

$$\mathbb{P}(\text{Descarte}) = \mathbb{P}(X \le 2.25) = F(2.25) = \frac{2.25 - 1.8}{2.4 - 1.8} = \frac{0.45}{0.60} = \frac{3}{4} = 0.75 \quad (75\%)$$

## 4.2. Estimación Heurística de Migración de Bases de Datos

> [!EXAMPLE] **Ejemplo 4:** Planificación de Tiempo en una Migración de Bases de Datos
> El tiempo necesario para ejecutar la migración de un clúster de bases de datos se estima mediante tres escenarios: un tiempo mínimo optimista de $a = 2\text{ h}$, un tiempo máximo pesimista de $b = 10\text{ h}$ y un escenario más probable de $c = 5\text{ h}$. Modele el tiempo de migración mediante una distribución triangular y deduzca la esperanza de tiempo, su varianza y la probabilidad exacta de que el despliegue culmine en menos de $4\text{ horas}$.

En este ejercicio modelamos la incertidumbre temporal de una operación técnica acotada por estimaciones expertas a tres puntos. Dado que el escenario más probable ($5\text{ h}$) no coincide con el punto medio del intervalo ($6\text{ h}$), el fenómeno presenta asimetría positiva hacia el límite superior.

La finalidad es calcular primero el centroide de la distribución para obtener el tiempo esperado de ejecución y evaluar su varianza cuadrática mediante la fórmula cerrada de los tres parámetros, para luego determinar la probabilidad exacta de una finalización temprana ($\mathbb{P}(X < 4)$) evaluando el primer tramo parabólico de la función de distribución acumulada.

1. Definimos la variable aleatoria $X =$ «tiempo de migración del clúster en horas» con distribución $X \sim \mathrm{Triangular}(a = 2, b = 10, c = 5)$ sobre el recorrido $\mathbb{R}_X = [2, 10]$, y calculamos su esperanza matemática.

$$\mathbb{E}[X] = \frac{a + b + c}{3} = \frac{2 + 10 + 5}{3} = \frac{17}{3} \approx 5.6667\text{ h}$$

2. Calculamos la varianza $\mathrm{Var}(X)$ sustituyendo los parámetros $a = 2$, $b = 10$ y $c = 5$ en la expresión cerrada de dispersión de la distribución triangular.

$$\mathrm{Var}(X) = \frac{a^2 + b^2 + c^2 - ab - ac - bc}{18} = \frac{2^2 + 10^2 + 5^2 - (2)(10) - (2)(5) - (10)(5)}{18}$$

$$\mathrm{Var}(X) = \frac{4 + 100 + 25 - 20 - 10 - 50}{18} = \frac{129 - 80}{18} = \frac{49}{18} \approx 2.7222\text{ h}^2$$

3. Verificamos que el umbral de corte $x = 4\text{ h}$ se sitúa dentro del primer tramo del soporte ($2 \le 4 \le 5$) y evaluamos directamente la rama parabólica ascendente de la FDA para hallar la probabilidad exacta de culminar en menos de $4\text{ horas}$.

$$\mathbb{P}(X < 4) = F(4) = \frac{(4 - 2)^2}{(10 - 2)(5 - 2)} = \frac{2^2}{8 \cdot 3} = \frac{4}{24} = \frac{1}{6} \approx 0.1667 \quad (16.67\%)$$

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