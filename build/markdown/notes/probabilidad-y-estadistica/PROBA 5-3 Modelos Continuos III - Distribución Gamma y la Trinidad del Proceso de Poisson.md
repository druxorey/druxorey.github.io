---
created: 2026-05-19T15:01:00
title: Modelos Continuos III - Distribución Gamma y la Trinidad del Proceso de Poisson
semester: 4
subject:
  - "[[PROBA 0-0 Nota Informativa|Probabilidad y Estadística]]"
unit: 5
status: done
---

<h1 id="main-title"  align="center"> Distribución Gamma y la Trinidad del Proceso de Poisson </h1>

> [!TLDR] SÍNTESIS 
> La **distribución Gamma** generaliza el tiempo de espera acumulado hasta registrar una cuota fija de eventos independientes bajo una tasa homogénea constante. Fundamentada en la **función Gamma de Euler** y conectada mediante una profunda **dualidad estocástica** con el **proceso de Poisson**, esta variable aleatoria continua permite unificar analíticamente el análisis de fiabilidad industrial y la teoría de colas.

Cuando el horizonte de observación se extiende hasta acumular una cuota fija de $k$ eventos sucesivos, el decaimiento monótono de la curva exponencial deja de describir el fenómeno, pues resulta cada vez más improbable que una serie completa de $k$ sucesos ocurra de manera casi instantánea alrededor de $x = 0$. Para modelar esta acumulación temporal y conectar de forma unificada los cronómetros continuos con los conteos discretos de la [[PROBA 4-3 Modelos Discretos III - Hipergeométrica, Multinomial y Proceso de Poisson Discreto#3. Distribución de Poisson y Proceso de Poisson Discreto|distribución de Poisson]], es necesario construir primero la extensión analítica del factorial sobre los números reales y formular a partir de ella la distribución Gamma.

# 1. La Función Gamma de Euler

En el ámbito discreto, el conteo de arreglos y la normalización de distribuciones dependen del factorial ordinario $n! = n(n - 1)\cdots 1$, definido exclusivamente para números enteros no negativos. Al trasladar el análisis de tiempos de espera al dominio de los números reales positivos, surge la necesidad de disponer de una función continua que preserve la estructura multiplicativa del factorial y garantice que las curvas de densidad encierren un área total igual a la unidad. Esta herramienta analítica es la **función Gamma**, introducida por Leonhard Euler.

## 1.1. Definición Impropia y Convergencia

> [!QUOTE] **Definición Formal 1:** Función Gamma de Euler ($\Gamma(\alpha)$)
> 
> Para cualquier número real estrictamente positivo $\alpha > 0$, la **función Gamma**, denotada por $\Gamma(\alpha)$, se define mediante la siguiente integral impropia de primera especie:
> 
> $$\Gamma(\alpha) = \int_{0}^{+\infty} t^{\alpha - 1} e^{-t} \, dt$$
> 
> En parte de la bibliografía del curso, esta integral se expresa de manera equivalente desplazando el exponente en una unidad como $\Gamma(s + 1) = \int_{0}^{+\infty} x^{s} e^{-x} \, dx$ para $s > -1$.

Para comprender el comportamiento de esta integral, basta observar la competencia entre los dos factores que componen su integrando a lo largo del semieje $t \in (0, +\infty)$:

1. **Comportamiento cerca del origen ($t \to 0^+$):** Cuando $0 < \alpha < 1$, el exponente $\alpha - 1$ es negativo, por lo que $t^{\alpha - 1}$ crece sin cota al acercarse a cero; sin embargo, al ser $\alpha > 0$, la integral impropia en el extremo inferior converge siempre.

2. **Comportamiento hacia el infinito ($t \to +\infty$):** Aunque la potencia $t^{\alpha - 1}$ crece indefinidamente cuando $\alpha > 1$, el factor exponencial $e^{-t}$ actúa como un amortiguador que decae mucho más rápido de lo que cualquier polinomio puede crecer, asegurando que el área encerrada bajo la curva sea siempre finita para todo $\alpha \in \mathbb{R}^+$.

## 1.2. Propiedad Recursiva y Equivalencia Factorial

La utilidad operativa de la función Gamma reside en que satisface una ecuación funcional de recurrencia idéntica a la regla de descomposición del factorial ordinario.

> [!QUOTE] **Teorema 1:** Propiedad Recursiva y Equivalencia Factorial de $\Gamma(\alpha)$
> Para todo número real $\alpha > 0$, la función Gamma satisface la relación de recurrencia:
> $$\Gamma(\alpha + 1) = \alpha\,\Gamma(\alpha)$$
> 
> 
> En particular, cuando el argumento es un número entero positivo $k \in \mathbb{Z}^+$, la función Gamma colapsa exactamente en el factorial desplazado:
> $$\Gamma(k) = (k - 1)! \qquad \big(\text{o equivalentemente, } \Gamma(s + 1) = s! \text{ para } s \in \mathbb{Z}_{\ge 0}\big)$$
> 
> 

Para demostrar esta propiedad partimos de la definición integral evaluada en $\alpha + 1$:

$$\Gamma(\alpha + 1) = \int_{0}^{+\infty} t^{(\alpha + 1) - 1} e^{-t} \, dt = \int_{0}^{+\infty} t^{\alpha} e^{-t} \, dt = \lim_{b \to +\infty} \int_{0}^{b} t^{\alpha} e^{-t} \, dt$$

Aplicamos la fórmula de integración por partes $\int u\,dv = uv - \int v\,du$ eligiendo:

$$u = t^{\alpha} \implies du = \alpha\,t^{\alpha - 1} \, dt, \qquad dv = e^{-t} \, dt \implies v = -e^{-t}$$

Sustituimos ambos términos en la integral definida sobre $[0, b]$:

$$\int_{0}^{b} t^{\alpha} e^{-t} \, dt = \Big[ -t^{\alpha} e^{-t} \Big]_{0}^{b} - \int_{0}^{b} \left(-e^{-t}\right)\left(\alpha\,t^{\alpha - 1} \, dt\right) = -b^{\alpha} e^{-b} + 0^{\alpha} e^{0} + \alpha \int_{0}^{b} t^{\alpha - 1} e^{-t} \, dt$$

Al tomar el límite cuando $b \to +\infty$, el término $b^{\alpha} e^{-b} = \frac{b^{\alpha}}{e^{b}}$ tiende a cero por dominancia exponencial (aplicando sucesivamente la regla de L'Hôpital), mientras que $0^{\alpha} = 0$ dado que $\alpha > 0$. La integral restante converge por definición a $\Gamma(\alpha)$:

$$\Gamma(\alpha + 1) = 0 + \alpha \int_{0}^{+\infty} t^{\alpha - 1} e^{-t} \, dt = \alpha\,\Gamma(\alpha) \quad \blacksquare$$

Calculamos ahora el caso base para $\alpha = 1$ integrando directamente la exponencial pura:

$$\Gamma(1) = \int_{0}^{+\infty} t^{1 - 1} e^{-t} \, dt = \int_{0}^{+\infty} e^{-t} \, dt = \lim_{b \to +\infty} \Big[ -e^{-t} \Big]_{0}^{b} = 0 - (-1) = 1$$

Aplicando reiteradamente la propiedad recursiva $\Gamma(k) = (k - 1)\Gamma(k - 1)$ sobre un entero positivo $k \ge 1$, encadenamos el producto descendente hasta alcanzar $\Gamma(1) = 1$:

$$\Gamma(k) = (k - 1)\Gamma(k - 1)$$

$$\Gamma(k) = (k - 1)(k - 2)\Gamma(k - 2) = \dots = (k - 1)(k - 2)\cdots(2)(1)\Gamma(1) = (k - 1)!$$

Evaluando la integral mediante coordenadas polares en el plano se obtiene además el valor clásico $\Gamma(1/2) = \sqrt{\pi}$, lo que permite evaluar $\Gamma(\alpha)$ para cualquier semientero positivo.

# 2. Distribución Gamma

Mientras que la distribución Exponencial mide el tiempo de espera hasta la primera ocurrencia, la distribución Gamma generaliza este cronómetro continuo para modelar el tiempo total que transcurre hasta registrar una cuota arbitraria de eventos sucesivos bajo una tasa homogénea constante.

## 2.1. Formulación Paramétrica y Parámetros de Forma y Tasa

> [!QUOTE] **Definición Formal 2:** Distribución Gamma
> 
> Sea $X$ una [[PROBA 3-1 Variables Aleatorias#1. Variable Aleatoria|variable aleatoria continua]]. Se dice que $X$ sigue una **distribución Gamma** con parámetro de forma $\alpha > 0$ y parámetro de tasa $\lambda > 0$, denotada como $X \sim \mathrm{Gamma}(\alpha, \lambda)$ o $X \sim \mathrm{Gamma}(\alpha; \lambda)$, si su función de densidad de probabilidad está normalizada por $\Gamma(\alpha)$.
> 
> - **Parámetros y recorrido:** $\alpha \in \mathbb{R}^+$ (**parámetro de forma**, frecuentemente denotado como el entero $k \in \mathbb{Z}^+$ cuando representa un conteo de eventos) y $\lambda \in \mathbb{R}^+$ (**parámetro de tasa** unitaria de ocurrencia). El recorrido abarca el semieje real positivo:
> 
> $$\mathbb{R}_X = (0, \infty) \quad \big(\text{o } [0, \infty) \text{ según si se incluye el origen de medida nula}\big)$$
> 
> - **Función de Densidad de Probabilidad (FDP):**
> 
> $$f(x) = \begin{cases} \dfrac{\lambda^{\alpha}}{\Gamma(\alpha)} x^{\alpha - 1} e^{-\lambda x} & \text{si } x > 0 \\ 0 & \text{si } x \le 0 \end{cases}$$
> 
> - **Función de Distribución Acumulada (FDA) para Parámetros de Forma Enteros ($\alpha = k \in \mathbb{Z}^+$):**
> 
> $$F(x) = \mathbb{P}(X \le x) = \begin{cases} 0 & \text{si } x \le 0 \\ 1 - e^{-\lambda x} \displaystyle\sum_{i=0}^{k-1} \frac{(\lambda x)^i}{i!} & \text{si } x > 0 \end{cases}$$

Imaginemos un depósito de agua que se llena mediante gotas que caen de forma independiente a un ritmo promedio constante de $\lambda$ gotas por minuto. El parámetro de forma $\alpha$ (o $k$) indica cuántas gotas deben acumularse en el recipiente para alcanzar la marca deseada, mientras que el parámetro $\lambda$ regula la velocidad del goteo. Si la meta es esperar una sola gota ($\alpha = 1$), como $\Gamma(1) = 1$ y $x^0 = 1$, la densidad se simplifica exactamente a $f(x) = \lambda e^{-\lambda x}$, demostrando que la distribución Exponencial es el caso particular $\mathrm{Exp}(\lambda) \equiv \mathrm{Gamma}(1, \lambda)$.

La validez de $f(x)$ como [[PROBA 3-1 Variables Aleatorias#2. Función de Densidad de Probabilidad|función de densidad de probabilidad]] legítima bajo los [[PROBA 2-1 Espacios de Probabilidad y los Axiomas de Kolmogorov#2. La Función Probabilística|axiomas de Kolmogórov]] se comprueba de inmediato efectuando el cambio de variable adimensional $t = \lambda x$ ($x = t/\lambda$, $dx = dt/\lambda$) en la integral de normalización sobre $(0, +\infty)$:

$$\int_{-\infty}^{+\infty} f(x)\,dx = \int_{0}^{+\infty} \frac{\lambda^{\alpha}}{\Gamma(\alpha)} x^{\alpha - 1} e^{-\lambda x}\,dx = \frac{\lambda^{\alpha}}{\Gamma(\alpha)} \int_{0}^{+\infty} \left(\frac{t}{\lambda}\right)^{\alpha - 1} e^{-t} \frac{dt}{\lambda}$$

$$\int_{-\infty}^{+\infty} f(x)\,dx = \frac{1}{\Gamma(\alpha)} \int_{0}^{+\infty} t^{\alpha - 1} e^{-t}\,dt = \frac{\Gamma(\alpha)}{\Gamma(\alpha)} = 1$$

Por otro lado, cuando $\alpha$ no es un número entero, la integral indefinida $\int_0^x f(t)\,dt$ define la función Gamma incompleta y carece de expresión cerrada en términos de funciones elementales. En cambio, cuando $\alpha = k \in \mathbb{Z}^+$ (caso conocido en la literatura como distribución de Erlang), la integración por partes repetida produce la suma finita exacta indicada en la FDA.

> [!QUESTION] **Convención Alternativa de Parametrización ($\mathrm{Gamma}(\alpha, \beta)$ con Parámetro de Escala)**
> En parte de la literatura estadística (como en los textos de Wackerly o Meyer), la distribución Gamma se parametriza mediante el **parámetro de escala** $\beta = \frac{1}{\lambda} > 0$ (que representa el tiempo medio entre eventos individuales) en lugar de la tasa $\lambda$. Bajo esa convención alternativa, la densidad se escribe como $f(x) = \frac{1}{\Gamma(\alpha)\beta^{\alpha}} x^{\alpha - 1} e^{-x/\beta}$ para $x > 0$, la esperanza vale $\mathbb{E}[X] = \alpha\beta$ y la varianza vale $\mathrm{Var}(X) = \alpha\beta^2$. Antes de evaluar cualquier fórmula, es indispensable verificar si el enunciado entrega una **tasa de ocurrencia** $\lambda$ (eventos por unidad de tiempo) o un **tiempo medio inter-evento** $\beta = \mu_0 = 1/\lambda$.

![[PROBA 5-3 Modelos Continuos III - Distribución Gamma y la Trinidad del Proceso de Poisson - FDP y FDA de la Distribución Gamma.webp]]

## 2.2. Construcción Aditiva a partir de Micro-Ciclos Exponenciales

Cuando el parámetro de forma es un entero positivo $k \in \mathbb{Z}^+$, la variable aleatoria Gamma admite una interpretación física transparente como la suma de tiempos intermedios independientes entre sucesos consecutivos.

> [!QUOTE] **Teorema 2:** Descomposición Convolutiva de $\mathrm{Gamma}(k, \lambda)$
> Sean $Y_1, Y_2, \dots, Y_k$ variables aleatorias independientes e idénticamente distribuidas (i.i.d.) tales que cada $Y_i \sim \mathrm{Exp}(\lambda)$ representa el tiempo continuo transcurrido entre el evento $(i - 1)$-ésimo y el $i$-ésimo evento. Entonces, el tiempo total acumulado $X$ hasta registrar el $k$-ésimo evento sigue una distribución Gamma con parámetros $k$ y $\lambda$:
> $$X = \sum_{i=1}^{k} Y_i = Y_1 + Y_2 + \dots + Y_k \sim \mathrm{Gamma}(k, \lambda)$$
> 
> 

Imaginemos una fila de atención en una taquilla bancaria donde un cliente observa que hay $k - 1$ personas delante de él y una siendo atendida en ese instante ($k$ servicios en total). Debido a la propiedad de [[PROBA 5-2 Modelos Continuos II - Distribución Exponencial y Teorema de Ausencia de Memoria#3. Teorema de Ausencia de Memoria y Tasa de Riesgo|ausencia de memoria]] de la distribución Exponencial, el tiempo restante para terminar con la persona actual ($Y_1$) y los tiempos de atención de cada una de las personas siguientes ($Y_2, \dots, Y_k$) son variables exponenciales independientes con idéntica tasa $\lambda$. El tiempo total que deberá esperar nuestro cliente hasta ser despachado es exactamente la suma $X = Y_1 + Y_2 + \dots + Y_k \sim \mathrm{Gamma}(k, \lambda)$.

## 2.3. Deducción Directa de la Esperanza Matemática y la Varianza

Gracias a la representación aditiva $X = \sum_{i=1}^{k} Y_i$, podemos deducir el centro de masa y la dispersión de la distribución Gamma de manera inmediata sin necesidad de integrar potencias impropias.

> [!QUOTE] **Teorema 3:** Esperanza Matemática y Varianza de la Distribución Gamma
> 
> Sea $X \sim \mathrm{Gamma}(k, \lambda)$ con $k \in \mathbb{Z}^+$ y $\lambda > 0$ (o en general $X \sim \mathrm{Gamma}(\alpha, \lambda)$ con $\alpha > 0$). Su [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#1. Esperanza Matemática|esperanza matemática]] y su [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#3. Medidas de Dispersión y Escalamiento|varianza]] están dadas por:
> 
> $$\mathbb{E}[X] = \frac{k}{\lambda}, \qquad \mathrm{Var}(X) = \frac{k}{\lambda^2}$$
> 
> En términos del parámetro de forma general $\alpha > 0$, se cumple $\mathbb{E}[X] = \dfrac{\alpha}{\lambda}$ y $\mathrm{Var}(X) = \dfrac{\alpha}{\lambda^2}$, con desviación estándar $\sigma = \dfrac{\sqrt{\alpha}}{\lambda}$.

1. **Deducción de la Esperanza Matemática:** Expresamos $X$ como suma de $k$ micro-ciclos exponenciales $Y_i \sim \mathrm{Exp}(\lambda)$ y aplicamos la propiedad de linealidad de la esperanza matemática (la cual distribuye siempre sobre sumas finitas):

$$\mathbb{E}[X] = \mathbb{E}\left[\sum_{i=1}^{k} Y_i\right] = \sum_{i=1}^{k} \mathbb{E}[Y_i]$$

Sustituimos la media individual de cada variable exponencial ($\mathbb{E}[Y_i] = \frac{1}{\lambda}$) dentro de la sumatoria de $k$ términos idénticos:

$$\mathbb{E}[X] = \sum_{i=1}^{k} \frac{1}{\lambda} = \underbrace{\frac{1}{\lambda} + \frac{1}{\lambda} + \dots + \frac{1}{\lambda}}_{k \text{ veces}} = \frac{k}{\lambda}$$

2. **Deducción de la Varianza:** Aplicamos el operador varianza sobre la suma $X = \sum_{i=1}^{k} Y_i$. Dado que los intervalos $Y_1, \dots, Y_k$ son estocásticamente independientes entre sí ([[PROBA 2-2 Probabilidad Condicional#2. Independencia Estadística|independencia estadística]]), todas las covarianzas cruzadas se anulan ($\mathrm{Cov}(Y_i, Y_j) = 0$ para todo $i \neq j$), por lo que la varianza de la suma equivale exactamente a la suma de las varianzas individuales:

$$\mathrm{Var}(X) = \mathrm{Var}\left(\sum_{i=1}^{k} Y_i\right) = \sum_{i=1}^{k} \mathrm{Var}(Y_i)$$

Sustituimos la varianza individual de cada etapa exponencial ($\mathrm{Var}(Y_i) = \frac{1}{\lambda^2}$) y sumamos los $k$ términos constantes:

$$\mathrm{Var}(X) = \sum_{i=1}^{k} \frac{1}{\lambda^2} = \underbrace{\frac{1}{\lambda^2} + \frac{1}{\lambda^2} + \dots + \frac{1}{\lambda^2}}_{k \text{ veces}} = \frac{k}{\lambda^2} \quad \blacksquare$$

Para un parámetro real arbitrario $\alpha > 0$, el mismo resultado se verifica directamente mediante integración usando $\Gamma(\alpha + 1) = \alpha\,\Gamma(\alpha)$ y $\Gamma(\alpha + 2) = (\alpha + 1)\alpha\,\Gamma(\alpha)$.

# 3. La Trinidad del Proceso Estocástico de Poisson

Un Proceso de Poisson homogéneo de tasa unitaria $\lambda > 0$ describe una sucesión continua de eventos independientes que ocurren a lo largo del tiempo (como llamadas entrantes a una central telefónica, llegadas de clientes a una tienda o fallos aleatorios de luminarias en una planta industrial). La riqueza teórica de este proceso radica en que un mismo fenómeno estocástico puede observarse desde tres prismas matemáticos complementarios, unificando el dominio discreto del conteo con el dominio continuo del tiempo.

## 3.1. Los Tres Prismas del Proceso de Poisson

Supongamos que los eventos ocurren de manera independiente a una tasa promedio constante de $\lambda$ sucesos por unidad de tiempo, generando tiempos inter-evento i.i.d. $Y_1, Y_2, \dots, Y_k \sim \mathrm{Exp}(\lambda)$:

1. **Conteo en Intervalo Ciego ($W \sim \mathrm{Poisson}(\lambda T)$):** Si fijamos de antemano una ventana temporal rígida $[0, T]$ de longitud $T > 0$ y contabilizamos cuántos eventos ocurren dentro de ese lapso sin registrar sus instantes exactos, la variable discreta $W =$ «número total de ocurrencias en $[0, T]$» sigue una distribución $\mathrm{Poisson}(\lambda T)$ con media $\mathbb{E}[W] = \lambda T$.

2. **Tiempo de Primer Arribo ($Y_1 \sim \mathrm{Exp}(\lambda)$):** Si encendemos un cronómetro continuo en $t = 0$ y lo detenemos en el instante exacto en que se produce la primera ocurrencia, el tiempo transcurrido $Y_1$ sigue una distribución $\mathrm{Exp}(\lambda)$ con media $\mathbb{E}[Y_1] = \frac{1}{\lambda}$.

3. **Tiempo Acumulado hasta el $k$-ésimo Arribo ($X \sim \mathrm{Gamma}(k, \lambda)$):** Si el sistema requiere acumular una cuota predeterminada de $k$ ocurrencias antes de completar su ciclo o agotar sus unidades de respaldo, el tiempo continuo total $X = \sum_{i=1}^k Y_i$ sigue una distribución $\mathrm{Gamma}(k, \lambda)$ con media $\mathbb{E}[X] = \frac{k}{\lambda}$.

| **Prisma del Proceso de Poisson** | **Variable Aleatoria** | **Soporte** | **Modelo Matemático** | **Relación Física Cotidiana** |
| --- | --- | --- | --- | --- |
| **Conteo en Intervalo Ciego** | $W = \text{Eventos en } [0, T]$ | $\{0, 1, 2, \dots\}$ | $\mathrm{Poisson}(\lambda T)$ | Cantidad de llamadas recibidas en una central durante un turno de $T$ horas. |
| **Tiempo de Primer Arribo** | $Y_1 = \text{Espera al 1er evento}$ | $[0, \infty)$ | $\mathrm{Exp}(\lambda)$ | Tiempo continuo hasta que se funde la primera bombilla en una instalación. |
| **Tiempo de Colapso por Cuota** | $X = \text{Espera a } k\text{ eventos}$ | $[0, \infty)$ | $\mathrm{Gamma}(k, \lambda)$ | Tiempo total hasta que se agotan $k$ bombillos de repuesto consecutivos. |

## 3.2. Dualidad Estocástica entre Tiempo Continuo y Conteo Discreto

Los tres prismas anteriores no son modelos aislados, sino caras equivalentes del mismo experimento aleatorio. En particular, la frontera temporal $T$ y la cuota entera de eventos $k$ establecen una equivalencia lógica exacta entre el evento continuo de supervivencia de una variable Gamma y el evento discreto de déficit en una variable de Poisson.

> [!QUOTE] **Teorema 4:** Dualidad Estocástica entre Gamma y Poisson
> 
> Sea $X \sim \mathrm{Gamma}(k, \lambda)$ el tiempo continuo transcurrido hasta el $k$-ésimo evento de un proceso de Poisson con tasa $\lambda > 0$, y sea $W \sim \mathrm{Poisson}(\lambda T)$ el conteo discreto de eventos ocurridos en el intervalo $[0, T]$. Para todo tiempo $T > 0$ y todo entero $k \in \mathbb{Z}^+$, los eventos $\{X > T\}$ y $\{W < k\}$ son lógicamente idénticos:
> $$\{X > T\} \iff \{W < k\} \iff \{W \le k - 1\}$$
> 
> En consecuencia, sus probabilidades coinciden exactamente:
> 
> $$\mathbb{P}(X > T) = 1 - F_{\mathrm{Gamma}}(T) = \mathbb{P}(W < k) = \sum_{i=0}^{k-1} \frac{e^{-\lambda T} (\lambda T)^i}{i!}$$
> 
> De forma complementaria, afirmar que el $k$-ésimo evento ocurre a más tardar en el instante $T$ equivale a que ocurran al menos $k$ eventos en $[0, T]$: $\mathbb{P}(X \le T) = F_{\mathrm{Gamma}}(T) = \mathbb{P}(W \ge k) = 1 - \sum_{i=0}^{k-1} \frac{e^{-\lambda T} (\lambda T)^i}{i!}$.

La equivalencia lógica es transparente: decir que el $k$-ésimo suceso tarda **más** de $T$ unidades de tiempo en aparecer ($\{X > T\}$) significa exactamente que, al cumplirse el instante $T$, todavía no se había alcanzado la cuota de $k$ ocurrencias, es decir, que en el intervalo $[0, T]$ ocurrieron estrictamente menos de $k$ eventos ($\{W < k\}$). En el caso base $k = 1$, esta identidad se reduce a $\{Y_1 > T\} \iff \{W = 0\}$, confirmando que la probabilidad de que el primer evento ocurra después de $T$ ($e^{-\lambda T}$) es idéntica a la probabilidad de registrar cero eventos en $[0, T]$ ($\frac{e^{-\lambda T}(\lambda T)^0}{0!} = e^{-\lambda T}$).

Para demostrar analíticamente esta identidad a partir de la integral de supervivencia de $X \sim \mathrm{Gamma}(k, \lambda)$, partimos de la definición de probabilidad continua sobre la cola derecha $(T, +\infty)$:

$$\mathbb{P}(X > T) = \int_{T}^{+\infty} f_X(x)\,dx = \int_{T}^{+\infty} \frac{\lambda^{k}}{(k - 1)!} x^{k - 1} e^{-\lambda x} \, dx$$

Efectuamos el cambio de variable escalar $u = \lambda x$ ($du = \lambda\,dx$), lo que transforma el límite inferior $x = T$ en $u = \lambda T$:

$$\mathbb{P}(X > T) = \frac{1}{(k - 1)!} \int_{\lambda T}^{+\infty} u^{k - 1} e^{-u} \, du$$

Aplicamos integración por partes sobre $\int_{\lambda T}^{+\infty} u^{k - 1} e^{-u} \, du$ eligiendo $v = u^{k - 1}$ ($dv = (k - 1)u^{k - 2}\,du$) y $dw = e^{-u}\,du$ ($w = -e^{-u}$):

$$\int_{\lambda T}^{+\infty} u^{k - 1} e^{-u} \, du = \lim_{b \to +\infty} \Big[ -u^{k - 1} e^{-u} \Big]_{\lambda T}^{b} + (k - 1) \int_{\lambda T}^{+\infty} u^{k - 2} e^{-u} \, du = (\lambda T)^{k - 1} e^{-\lambda T} + (k - 1) \int_{\lambda T}^{+\infty} u^{k - 2} e^{-u} \, du$$

Dividiendo ambos miembros de la igualdad entre $(k - 1)!$ y simplificando $\frac{k - 1}{(k - 1)!} = \frac{1}{(k - 2)!}$:

$$\frac{1}{(k - 1)!} \int_{\lambda T}^{+\infty} u^{k - 1} e^{-u} \, du = \frac{e^{-\lambda T} (\lambda T)^{k - 1}}{(k - 1)!} + \frac{1}{(k - 2)!} \int_{\lambda T}^{+\infty} u^{k - 2} e^{-u} \, du$$

Iterando este mismo paso de integración por partes $k - 1$ veces sucesivas, el exponente de $u$ desciende unidad por unidad hasta alcanzar la integral elemental $\int_{\lambda T}^{+\infty} e^{-u}\,du = e^{-\lambda T} = \frac{e^{-\lambda T}(\lambda T)^0}{0!}$:

$$\mathbb{P}(X > T) = \frac{e^{-\lambda T} (\lambda T)^{k - 1}}{(k - 1)!} + \frac{e^{-\lambda T} (\lambda T)^{k - 2}}{(k - 2)!} + \dots + \frac{e^{-\lambda T} (\lambda T)^{1}}{1!} + \frac{e^{-\lambda T} (\lambda T)^{0}}{0!}$$

Reordenando los $k$ sumandos desde $i = 0$ hasta $i = k - 1$, reconocemos exactamente la suma de las masas puntuales de $W \sim \mathrm{Poisson}(\lambda T)$:

$$\mathbb{P}(X > T) = \sum_{i=0}^{k-1} \frac{e^{-\lambda T} (\lambda T)^i}{i!} = \mathbb{P}(W \le k - 1) = \mathbb{P}(W < k) \quad \blacksquare$$

![[PROBA 5-3 Modelos Continuos III - Distribución Gamma y la Trinidad del Proceso de Poisson - Dualidad Estocástica entre la Gamma y la Poisson.webp]]

# 4. Síntesis Comparativa

La distribución Gamma constituye la piedra angular de los modelos continuos de tiempo acumulado y engloba como casos particulares a varias familias fundamentales de la estadística teórica y aplicada:

- **Jerarquía de casos particulares:**
    
    - Cuando el parámetro de forma vale $\alpha = 1$, se cumple $\Gamma(1) = 1$ y la distribución Gamma colapsa exactamente en la distribución Exponencial: $\mathrm{Gamma}(1, \lambda) \equiv \mathrm{Exp}(\lambda)$.
        
    - Cuando el parámetro de forma es un entero positivo $\alpha = k \in \mathbb{Z}^+$, recibe el nombre de **distribución de Erlang** ($\mathrm{Erlang}(k, \lambda)$), admite interpretación exacta como suma de $k$ tiempos exponenciales i.i.d. y posee una FDA cerrada finita.
        
    - Cuando $\alpha = \nu/2$ (con $\nu \in \mathbb{Z}^+$) y $\lambda = 1/2$, la distribución Gamma coincide exactamente con la **distribución Chi-cuadrado** con $\nu$ grados de libertad: $\mathrm{Gamma}(\nu/2, 1/2) \equiv \chi^2_{\nu}$.
        
- **Propiedad reproductiva bajo tasa común e invarianza de escala:** Si $X_1 \sim \mathrm{Gamma}(\alpha_1, \lambda)$ y $X_2 \sim \mathrm{Gamma}(\alpha_2, \lambda)$ son variables independientes con la misma tasa $\lambda$, su suma conserva la familia Gamma sumando sus parámetros de forma: $X_1 + X_2 \sim \mathrm{Gamma}(\alpha_1 + \alpha_2, \lambda)$. Además, para cualquier constante positiva $c > 0$, se cumple $cX_1 \sim \mathrm{Gamma}(\alpha_1, \lambda / c)$.
    
- **Localización exacta de la moda:** Cuando $\alpha > 1$, la función de densidad parte de $f(0) = 0$, asciende hasta un máximo interior único ubicado en $x_m = \frac{\alpha - 1}{\lambda}$ y luego decae hacia cero; cuando $0 < \alpha \le 1$, la curva es estrictamente decreciente con máximo en el origen.

| **Característica**                | **Gamma**                                                                                                                                                              |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Notación**                      | $X \sim \mathrm{Gamma}(\alpha, \lambda)$ o $X \sim \mathrm{Gamma}(k; \lambda)$ (Erlang cuando $\alpha = k \in \mathbb{Z}^+$)                                           |
| **Parámetros**                    | $\alpha \in \mathbb{R}^+$ (parámetro de forma; $k \in \mathbb{Z}^+$ para conteo de eventos), $\; \lambda \in \mathbb{R}^+$ (tasa unitaria; $\beta = 1/\lambda$ escala) |
| **Soporte ($\mathbb{R}_X$)**      | $(0, \infty)$ (o $[0, \infty)$)                                                                                                                                        |
| **FDP**                           | $f(x) = \dfrac{\lambda^{\alpha}}{\Gamma(\alpha)} x^{\alpha - 1} e^{-\lambda x}$ para $x > 0$                                                                           |
| **FDA**                           | Para $\alpha = k \in \mathbb{Z}^+$: $\; F(x) = 1 - e^{-\lambda x} \displaystyle\sum_{i=0}^{k-1} \dfrac{(\lambda x)^i}{i!}$ para $x > 0$                                |
| $\mathbb{E}[X]$                   | $\dfrac{\alpha}{\lambda}$ $\quad \left(\text{o } \dfrac{k}{\lambda} \text{ para } \alpha = k\right)$                                                                   |
| $\mathrm{Var}(X)$                 | $\dfrac{\alpha}{\lambda^2}$ $\quad \left(\text{o } \dfrac{k}{\lambda^2} \text{ para } \alpha = k\right)$                                                               |
| **Tendencia Central y Asimetría** | Moda en $x_m = \dfrac{\alpha - 1}{\lambda}$ si $\alpha > 1$ ($0$ si $\alpha \le 1$); asimetría positiva con sesgo $\gamma_1 = \dfrac{2}{\sqrt{\alpha}}$                |
| **Propiedad Distintiva**          | Suma de $k$ variables $\mathrm{Exp}(\lambda)$ i.i.d.; dualidad exacta con Poisson ($\{X > T\} \iff \{W < k\}$)                                                         |

## 4.1. Criterios de Selección del Modelo

Para identificar que un problema debe resolverse mediante la distribución Gamma y no confundirla con la Exponencial o la Poisson, conviene revisar tres pistas en el enunciado:

- **Tiempo continuo acumulado hasta completar una cuota de $k$ eventos:** A diferencia de la Exponencial (que mide la espera hasta el **primer** suceso), la Gamma mide el tiempo continuo total transcurrido hasta que ocurren **$k$ sucesos consecutivos** ($k \ge 2$) bajo una tasa constante $\lambda$. Se detecta en frases como «duración conjunta de $k$ bombillos consecutivos», «tiempo hasta que ocurra el $k$-ésimo fallo que colapsa el sistema» o «tiempo total para atender a $k$ clientes en secuencia».

- **Suma de etapas exponenciales idénticas:** Cuando un proceso se divide en $k$ fases secuenciales e independientes cuya duración individual sigue una distribución Exponencial con exactamente la misma media $\mu_0 = 1/\lambda$, el tiempo total de recorrido sigue automáticamente $\mathrm{Gamma}(k, \lambda)$.

- **Enunciado dado directamente con función Gamma o parámetros de forma y escala:** Si el problema especifica una variable continua positiva con parámetro de forma $\alpha$ (entero o fraccionario) y parámetro de tasa $\lambda$ (o escala $\beta = 1/\lambda$), se aplica directamente la formulación general de la distribución Gamma.

## 4.2. Compromisos de Modelado y Cálculo (‘Trade-offs’)

La equivalencia entre la cola de la distribución Gamma y la acumulada de Poisson, junto con su comportamiento asintótico, ofrece herramientas operativas decisivas en la resolución de problemas reales:

- **Integración analítica de la FDA de Gamma frente al conteo poissoniano:** Evaluar directamente $\mathbb{P}(X \le T)$ o $\mathbb{P}(X > T)$ para una variable $X \sim \mathrm{Gamma}(k, \lambda)$ con un parámetro de forma grande (por ejemplo, $k = 8$) mediante cálculo integral obliga a ejecutar integración por partes $k - 1 = 7$ veces consecutivas, un procedimiento extenso y propenso a errores aritméticos. Trasladar el problema al dominio discreto mediante la dualidad $\{X > T\} \iff \{W < k\}$ elimina el cálculo integral y permite obtener el resultado exacto evaluando una sumatoria finita de $k$ términos en complejidad lineal $O(k)$.
    
- **Validez de la tasa homogénea frente al envejecimiento de equipos:** Asumir que el tiempo hasta el $k$-ésimo evento sigue una distribución $\mathrm{Gamma}(k, \lambda)$ exige que cada etapa o unidad de respaldo posea una tasa instantánea de fallo constante $\lambda$ sin deterioro acumulativo. Cuando los repuestos almacenados o las etapas de un proceso sufren desgaste progresivo por el paso del tiempo, la tasa deja de ser homogénea y el modelo Gamma puro subestima los fallos tardíos.
    
- **Convergencia asintótica hacia la distribución Normal:** A medida que crece el parámetro de forma $\alpha$ (en la práctica cuando $\alpha \ge 30$), el coeficiente de asimetría $\gamma_1 = \frac{2}{\sqrt{\alpha}}$ tiende a cero y la curva Gamma pierde su sesgo positivo, pudiendo aproximarse mediante una distribución Normal $\mathcal{N}\left(\mu = \frac{\alpha}{\lambda}, \, \sigma^2 = \frac{\alpha}{\lambda^2}\right)$.

# 5. Ejercicios Prácticos Resueltos

## 5.1. Reemplazo Continuo de Bombillos en una Instalación Industrial

> [!EXAMPLE] **Ejemplo 1:** Duración Acumulada de Dos Bombillos Consecutivos
> En una nave industrial, cada bombillo funciona de manera continua e ininterrumpida hasta que se quema, siendo reemplazado inmediatamente por otro nuevo e idéntico. La duración de cada bombillo sigue una distribución exponencial con una esperanza de vida de $1\,200\text{ horas}$ (asumiendo meses exactos de $30\text{ días}$). Sea $W$ la duración conjunta (en meses) de $2$ bombillos consecutivos. Determine la distribución de $W$, su tiempo medio esperado de duración, la probabilidad de que ambos bombillos duren en total más de $3\text{ meses}$ y verifique la dualidad entre el tiempo de supervivencia de un solo bombillo más allá de $5\text{ meses}$ y el conteo de bombillos reemplazados en ese lapso.

En este ejercicio clásico de la guía del curso extendemos el análisis de un único bombillo exponencial hacia la duración acumulada de dos unidades consecutivas. Dado que cada bombillo se reemplaza al instante de fundirse y su vida útil es independiente de la anterior con media $\mu = 1\,200\text{ horas}$, la duración total de dos bombillos corresponde a la suma de dos variables exponenciales idénticas.

La finalidad es homogeneizar primero las unidades temporales en meses para obtener la tasa unitaria $\lambda$, identificar el modelo Gamma resultante para $k = 2$, evaluar la probabilidad de supervivencia conjunta más allá de $3\text{ meses}$ mediante la suma de Poisson asociada y comprobar explícitamente la equivalencia lógica entre la cola continua y el conteo nulo de eventos en $5\text{ meses}$.

1. Convertimos la esperanza de vida de un bombillo de $1\,200\text{ horas}$ a meses ($30\text{ días/mes} \times 24\text{ horas/día} = 720\text{ horas/mes}$) y obtenemos la tasa unitaria de fallo $\lambda$ como su inverso multiplicativo.

$$\mathbb{E}[Y_i] = \frac{1\,200}{30 \cdot 24} = \frac{1\,200}{720} = \frac{5}{3}\text{ meses} \implies \lambda = \frac{1}{\mathbb{E}[Y_i]} = \frac{3}{5}\text{ bombillos/mes}$$

2. Definimos $W = Y_1 + Y_2$ como la suma de las duraciones independientes de $k = 2$ bombillos consecutivos con $Y_i \sim \mathrm{Exp}(\frac{3}{5})$, establecemos el modelo $W \sim \mathrm{Gamma}\left(k = 2; \lambda = \frac{3}{5}\right)$ y calculamos su tiempo medio esperado.

$$\mathbb{E}[W] = \frac{k}{\lambda} = \frac{2}{\frac{3}{5}} = \frac{10}{3} \approx 3.3333\text{ meses}$$

3. Planteamos la probabilidad de que los $2$ bombillos duren más de $T = 3\text{ meses}$ ($\mathbb{P}(W > 3)$) aplicando la dualidad estocástica con $k = 2$ y parámetro $\lambda T = \left(\frac{3}{5}\right)(3) = \frac{9}{5} = 1.8$.

$$\mathbb{P}(W > 3) = 1 - F_W(3) = \sum_{i=0}^{2 - 1} \frac{e^{-9/5}\left(\frac{9}{5}\right)^i}{i!} = e^{-9/5}\left(1 + \frac{9}{5}\right) = \frac{14}{5}e^{-1.8} \approx 0.4628 \quad (46.28\%)$$

4. Verificamos finalmente la dualidad estocástica en el horizonte $T = 5\text{ meses}$ para $k = 1$: la probabilidad de que el primer bombillo dure más de $5\text{ meses}$ ($Y_1 > 5$) coincide exactamente con la probabilidad de que el conteo de bombillos quemados $N \sim \mathrm{Poisson}\left(\lambda T = \frac{3}{5} \cdot 5 = 3\right)$ sea igual a cero ($N = 0$).

$$\mathbb{P}(Y_1 > 5) = e^{-\left(\frac{3}{5}\right)(5)} = e^{-3} \approx 0.0498, \qquad \mathbb{P}(N = 0) = \frac{e^{-3} \cdot 3^0}{0!} = e^{-3} \approx 0.0498$$

## 5.2. Tolerancia a Fallos en un Sistema de Iluminación de Emergencia

> [!EXAMPLE] **Ejemplo 2:** Supervivencia de un Sistema con Cuatro Unidades de Respaldo
> Un sistema de iluminación de emergencia en una planta industrial opera con una luminaria principal y cuenta con un inventario de $4$ luminarias de repuesto idénticas que entran en servicio inmediatamente cada vez que falla la unidad activa, por lo que el sistema tolera hasta $4$ fallos antes de quedar fuera de servicio ($k = 5$ fallos provocan la detención total). Los fallos ocurren de manera independiente a una tasa constante de $\lambda = 0.5\text{ fallos/año}$. Calcule el tiempo medio esperado hasta la detención total del sistema y la probabilidad de que opere sin interrupción durante más de $6\text{ años}$ utilizando la dualidad con la distribución de Poisson.

En este caso de estudio modelamos la fiabilidad de un sistema con redundancia secuencial pasiva, donde cada fallo consume una unidad disponible hasta agotar las cinco luminarias (la principal más cuatro repuestos). Dado que los tiempos entre fallos consecutivos son exponenciales e independientes con tasa $\lambda = 0.5\text{ fallos/año}$, el tiempo continuo acumulado hasta el quinto fallo sigue una distribución Gamma.

Lo que se busca es calcular primero el horizonte promedio de operación total del conjunto mediante la esperanza de la distribución Gamma, y luego evaluar la probabilidad de supervivencia más allá de $T = 6\text{ años}$ transformando la desigualdad continua $\{X > 6\}$ en la suma discreta equivalente $\{W < 5\}$ sobre un conteo de Poisson.

1. Definimos la variable aleatoria $X =$ «tiempo continuo en años hasta ocurrir el $5.\text{º}$ fallo», identificamos los parámetros $k = 5$ y $\lambda = 0.5\text{ fallos/año}$ del modelo $X \sim \mathrm{Gamma}(k = 5; \lambda = 0.5)$, y calculamos el tiempo medio esperado hasta la detención del sistema.

$$\mathbb{E}[X] = \frac{k}{\lambda} = \frac{5}{0.5} = 10\text{ años}$$

2. Aplicamos el principio de dualidad estocástica para traducir el evento continuo $\{X > 6\}$ («el quinto fallo ocurre después de $6\text{ años}$») al evento discreto equivalente $\{W < 5\} \iff \{W \le 4\}$ («ocurren a lo sumo $4$ fallos en el intervalo $[0, 6]\text{ años}$»), donde $W \sim \mathrm{Poisson}(\lambda T)$ con parámetro $\lambda T = (0.5)(6) = 3$.

$$\mathbb{P}(X > 6) = \mathbb{P}(W < 5) = \mathbb{P}(W \le 4) = \sum_{i=0}^{4} \frac{e^{-3} \cdot 3^i}{i!}$$

3. Desarrollamos y sumamos los cinco primeros términos factoriales de la distribución $\mathrm{Poisson}(3)$ desde $i = 0$ hasta $i = 4$.

$$\mathbb{P}(X > 6) = e^{-3}\left(\frac{3^0}{0!} + \frac{3^1}{1!} + \frac{3^2}{2!} + \frac{3^3}{3!} + \frac{3^4}{4!}\right) = e^{-3}\left(1 + 3 + 4.5 + 4.5 + 3.375\right) = 16.375\,e^{-3}$$

4. Evaluamos numéricamente el producto exponencial ($e^{-3} \approx 0.049787$) para obtener la probabilidad exacta de que el sistema sobreviva más de $6\text{ años}$ sin quedar fuera de servicio.

$$\mathbb{P}(X > 6) \approx (16.375)(0.049787) \approx 0.8153 \quad (81.53\%)$$

## 5.3. Tiempo Total en un Circuito Secuencial de Revisión Vehicular

> [!EXAMPLE] **Ejemplo 3:** Duración Acumulada en una Línea de Inspección de Tres Etapas
> Un centro de revisión técnica vehicular consta de $3$ estaciones secuenciales e independientes (inspección visual, prueba de frenos y medición de emisiones). El tiempo de atención en cada estación sigue una distribución exponencial con una media de $10\text{ minutos}$ por vehículo. Determine la distribución exacta del tiempo total de inspección $X$, calcule su desviación estándar y halle la probabilidad de que un vehículo demore más de $45\text{ minutos}$ en completar las tres etapas.

En este ejercicio cotidiano analizamos un proceso de servicio dividido en tres fases consecutivas e independientes que comparten exactamente la misma duración promedio. Al tratarse de la suma de tres tiempos exponenciales independientes e idénticamente distribuidos, la variable aleatoria que mide la duración total del recorrido sigue una distribución Gamma con parámetro de forma entero $k = 3$.

La finalidad es convertir primero la media de atención de cada estación en su tasa unitaria $\lambda$, formular el modelo Gamma resultante, calcular su desviación estándar mediante la propiedad aditiva de varianzas independientes y evaluar la probabilidad de exceder los $45\text{ minutos}$ aplicando la dualidad estocástica con Poisson.

1. Transformamos el tiempo medio de cada estación ($\mu_i = 10\text{ minutos}$) en la tasa unitaria de servicio $\lambda$, e identificamos que la suma $X = Y_1 + Y_2 + Y_3$ de las $k = 3$ etapas independientes sigue una distribución $X \sim \mathrm{Gamma}(k = 3; \lambda = 0.1)$.

$$\mu_i = 10\text{ min} \implies \lambda = \frac{1}{\mu_i} = \frac{1}{10} = 0.1\text{ etapas/min} \implies X \sim \mathrm{Gamma}(3; 0.1)$$

2. Calculamos la esperanza matemática $\mathbb{E}[X]$, la varianza $\mathrm{Var}(X)$ y la desviación estándar $\sigma$ del tiempo total de revisión empleando las fórmulas cerradas de la distribución Gamma.

$$\mathbb{E}[X] = \frac{k}{\lambda} = \frac{3}{0.1} = 30\text{ min}, \qquad \mathrm{Var}(X) = \frac{k}{\lambda^2} = \frac{3}{(0.1)^2} = 300\text{ min}^2 \implies \sigma = \sqrt{300} = 10\sqrt{3} \approx 17.3205\text{ min}$$

3. Planteamos la probabilidad de que la inspección completa tarde más de $T = 45\text{ minutos}$ ($\mathbb{P}(X > 45)$) utilizando la dualidad con $W \sim \mathrm{Poisson}(\lambda T)$, donde $\lambda T = (0.1)(45) = 4.5$ y la suma se extiende hasta $k - 1 = 2$.

$$\mathbb{P}(X > 45) = \mathbb{P}(W < 3) = \mathbb{P}(W \le 2) = \sum_{i=0}^{2} \frac{e^{-4.5} (4.5)^i}{i!} = e^{-4.5}\left(\frac{(4.5)^0}{0!} + \frac{(4.5)^1}{1!} + \frac{(4.5)^2}{2!}\right)$$

4. Desarrollamos los tres términos de la sumatoria y multiplicamos por $e^{-4.5} \approx 0.011109$ para obtener la probabilidad exacta solicitada.

$$\mathbb{P}(X > 45) = e^{-4.5}\left(1 + 4.5 + 10.125\right) = 15.625\,e^{-4.5} \approx (15.625)(0.011109) \approx 0.1736 \quad (17.36\%)$$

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