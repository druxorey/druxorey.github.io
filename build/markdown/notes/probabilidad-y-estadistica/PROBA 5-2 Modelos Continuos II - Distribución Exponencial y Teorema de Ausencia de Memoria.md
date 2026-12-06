---
created: 2026-05-16T14:34:00
title: Modelos Continuos II - Distribución Exponencial y Teorema de Ausencia de Memoria
semester: 4
subject:
  - "[[PROBA 0-0 Nota Informativa|Probabilidad y Estadística]]"
unit: 5
status: working
---

<h1 id="main-title"  align="center"> Distribución Exponencial y Teorema de Ausencia de Memoria </h1>

> [!TLDR] SÍNTESIS 
> La **distribución Exponencial** modela el tiempo continuo de espera entre eventos independientes que ocurren a una tasa promedio constante dentro de un proceso de Poisson. Caracterizada por una **asimetría positiva** y una **tasa de riesgo** invariable, esta variable aleatoria continua cumple el **teorema de ausencia de memoria**, garantizando que el historial operativo pasado no altera la probabilidad de supervivencia futura de los componentes.

En numerosos fenómenos físicos y operativos de la vida cotidiana, la magnitud de interés consiste en medir con precisión el tiempo continuo de espera que transcurre hasta presenciar el próximo suceso: cuánto tiempo permanece encendida una bombilla antes de fundirse, cuántos minutos pasan entre la llegada de dos clientes consecutivos a una taquilla bancaria o cuál es el intervalo de silencio entre dos llamadas en una central telefónica de emergencias.

Cuando se intenta describir este tipo de cronometrajes mediante distribuciones acotadas entre un mínimo y un máximo rígidos, surge una limitación inmediata: en un proceso continuo gobernado por el azar, el tiempo de espera no posee una barrera superior finita ($\mathbb{R}_X = [0, \infty)$) y, además, las esperas breves suelen ser mucho más frecuentes que las esperas extraordinariamente prolongadas. Para resolver este problema es necesario construir un modelo continuo no acotado superiormente cuya densidad decaiga de forma natural a partir del instante inicial en función de la frecuencia con la que ocurren los eventos.

# 1. Distribución Exponencial

Cuando los sucesos ocurren de manera independiente y homogénea en el tiempo a una tasa unitaria promedio $\lambda > 0$, la [[PROBA 3-1 Variables Aleatorias#1. Variable Aleatoria|variable aleatoria continua]] $X$ que mide el tiempo transcurrido desde un instante de referencia hasta la primera ocurrencia sigue una distribución Exponencial. Este modelo constituye la contraparte continua de la [[PROBA 4-2 Modelos Discretos II - Distribución Geométrica y Binomial Negativa#2. Distribución Geométrica|distribución Geométrica]] y representa el caso base de esperar por un único evento ($k = 1$) dentro de un [[PROBA 4-3 Modelos Discretos III - Hipergeométrica, Multinomial y Proceso de Poisson Discreto#3. Distribución de Poisson y Proceso de Poisson Discreto|proceso de Poisson]].

## 1.1. Formulación Paramétrica y Relación entre Tasa y Media

> [!QUOTE] **Definición Formal 1:** Distribución Exponencial
> 
> Sea $X$ una variable aleatoria continua. Se dice que $X$ sigue una **distribución Exponencial** con parámetro de tasa $\lambda > 0$, denotada como $X \sim \mathrm{Exp}(\lambda)$ o $X \sim \mathrm{Exponencial}(\lambda)$, si modela el tiempo continuo de espera hasta la ocurrencia de un evento bajo una tasa constante.
> 
> - **Parámetro y recorrido:** $\lambda \in \mathbb{R}^+$ ($\lambda > 0$), y recorrido infinito sobre el semieje real no negativo:
> 
> $$\mathbb{R}_X = [0, \infty)$$
> 
> - **Función de Densidad de Probabilidad (FDP):**
> 
> $$f(x) = \begin{cases} \lambda e^{-\lambda x} & \text{si } x \ge 0 \\ 0 & \text{en otro caso} \end{cases}$$
> 
> - **Función de Distribución Acumulada (FDA):**
> 
> $$F(x) = \mathbb{P}(X \le x) = \begin{cases} 0 & \text{si } x < 0 \\ 1 - e^{-\lambda x} & \text{si } x \ge 0 \end{cases}$$

Imaginemos una bombilla incandescente sometida a una red eléctrica donde las fluctuaciones de voltaje ocurren de forma aleatoria a un ritmo promedio constante $\lambda$. En este componente ideal, el filamento no sufre fatiga ni adelgazamiento progresivo por las horas acumuladas de encendido; su probabilidad de fundirse en el instante siguiente depende únicamente de la intensidad constante con la que se presentan los picos de tensión. La altura inicial de la curva en $x = 0$ es igual a $\lambda$ y, a medida que el reloj avanza, la densidad $f(x) = \lambda e^{-\lambda x}$ experimenta un decaimiento monótono cóncavo hacia arriba (convexo), pues $f'(x) = -\lambda^2 e^{-\lambda x} < 0$ y $f''(x) = \lambda^3 e^{-\lambda x} > 0$ para todo $x \ge 0$.

Al plantear ejercicios con este modelo es indispensable distinguir dos magnitudes recíprocas que describen el mismo proceso desde perspectivas inversas:

1. **Parámetro de tasa unitaria ($\lambda > 0$):** Indica la velocidad promedio o número medio de eventos que ocurren por cada unidad de tiempo estandarizada (por ejemplo, $\lambda = 3\text{ llamadas/hora}$ o $\lambda = 0.2\text{ fallos/año}$).

2. **Tiempo medio de supervivencia ($\mu$):** Representa el lapso promedio esperado que transcurre entre un evento y el siguiente, expresado en las mismas unidades temporales de la variable $X$. Corresponde al inverso multiplicativo de la tasa:

$$\mu = \frac{1}{\lambda} \iff \lambda = \frac{1}{\mu}$$

Así, si en una taquilla bancaria se atiende en promedio a $\lambda = 4\text{ clientes/hora}$, el tiempo medio de espera entre llegadas es $\mu = \frac{1}{4} = 0.25\text{ horas}$ ($15\text{ minutos}$).

> [!QUESTION] Convención Alternativa de Parametrización ($\mathrm{Exp}(\mu)$)
> 
> En parte de la literatura estadística, la distribución Exponencial se parametriza directamente mediante su media $\mu > 0$ en lugar de su tasa $\lambda$, escribiendo la función de densidad como $f(x) = \frac{1}{\mu}e^{-x/\mu}$ para $x \ge 0$. Ambas convenciones describen exactamente la misma familia de curvas, pero confundir ambos parámetros al sustituir en una fórmula invierte el exponente. Antes de operar, conviene verificar si el enunciado entrega una **frecuencia de ocurrencia** por unidad de tiempo (que corresponde directamente a $\lambda$) o un **tiempo promedio** de duración o espera (que corresponde a $\mu$ y exige calcular $\lambda = 1/\mu$).

## 1.2. Deducción de la FDA

Para verificar que $f(x) = \lambda e^{-\lambda x}$ constituye una [[PROBA 3-1 Variables Aleatorias#2. Función de Densidad de Probabilidad|función de densidad de probabilidad]] legítima bajo los [[PROBA 2-1 Espacios de Probabilidad y los Axiomas de Kolmogorov#2. La Función Probabilística|axiomas de Kolmogórov]], comprobamos primero que $f(x) \ge 0$ en todo $\mathbb{R}$ (dado que $\lambda > 0$ y $e^{-\lambda x} > 0$) y evaluamos la integral impropia sobre todo el soporte activo $[0, +\infty)$:

$$\int_{-\infty}^{+\infty} f(x)\,dx = \int_{0}^{+\infty} \lambda e^{-\lambda x}\,dx = \lim_{b \to +\infty} \int_{0}^{b} \lambda e^{-\lambda x}\,dx$$

Aplicando el cambio de variable $u = -\lambda x$ ($du = -\lambda\,dx$), la antiderivada inmediata de $\lambda e^{-\lambda x}$ es $-e^{-\lambda x}$. Evaluando entre los límites $0$ y $b$ y tomando el límite cuando $b \to +\infty$:

$$\int_{0}^{+\infty} \lambda e^{-\lambda x}\,dx = \lim_{b \to +\infty} \Big[ -e^{-\lambda x} \Big]_{0}^{b} = \lim_{b \to +\infty} \left( -e^{-\lambda b} + e^{0} \right) = 0 + 1 = 1$$

Con el mismo procedimiento de integración, deducimos la [[PROBA 3-1 Variables Aleatorias#3. Función de Distribución Acumulada (FDA)|función de distribución acumulada]] $F(x) = \mathbb{P}(X \le x)$ para cualquier umbral real $x \ge 0$ integrando la densidad desde el origen temporal hasta $x$:

$$F(x) = \int_{-\infty}^{x} f(t)\,dt = \int_{0}^{x} \lambda e^{-\lambda t}\,dt = \Big[ -e^{-\lambda t} \Big]_{0}^{x} = -e^{-\lambda x} - \left(-e^{-\lambda \cdot 0}\right) = 1 - e^{-\lambda x}$$

Cuando $x < 0$, el integrando es idénticamente nulo y resulta $F(x) = 0$; además, se verifica el comportamiento asintótico $\lim_{x \to +\infty} F(x) = \lim_{x \to +\infty} (1 - e^{-\lambda x}) = 1$.

En aplicaciones de fiabilidad y control de calidad resulta muy frecuente calcular la probabilidad de que un componente sobreviva o una espera se prolongue **más allá** de un instante $t \ge 0$. Esta magnitud recibe el nombre de **función de supervivencia** (o función de confiabilidad, denotada por $S(t)$ o $R(t)$) y se obtiene aplicando la [[PROBA 2-1 Espacios de Probabilidad y los Axiomas de Kolmogorov#2. La Función Probabilística|regla del complemento]] sobre la FDA:

$$S(t) = R(t) = \mathbb{P}(X > t) = 1 - F(t) = 1 - \left(1 - e^{-\lambda t}\right) = e^{-\lambda t} \quad (\text{para } t \ge 0)$$

![[PROBA 5-2 Modelos Continuos II - Distribución Exponencial y Teorema de Ausencia de Memoria - Distribución Exponencial.webp]]

> [!EXAMPLE] **Ejemplo 1:** Duración de Bombillos Eléctricos en una Instalación Industrial
> En una nave industrial, cada bombillo funciona de forma continua e ininterrumpida hasta que se quema, momento en el cual es reemplazado inmediatamente por otro nuevo e idéntico. La duración de cada bombillo sigue una distribución exponencial con una esperanza de vida de $1\,200\text{ horas}$ (asumiendo meses exactos de $30\text{ días}$). Calcule la probabilidad de que un bombillo dure más de $50\text{ días}$, la probabilidad de que dure menos de $15\text{ días}$ y la probabilidad de que dure entre $15$ y $50\text{ días}$.

En este ejercicio clásico tomado de la guía del curso modelamos el tiempo continuo de vida útil de una luminaria sometida a una tasa constante de fallo. Como los datos del problema mezclan horas, días y meses, el primer paso indispensable consiste en unificar todas las magnitudes en una misma escala temporal (meses) antes de extraer la tasa unitaria $\lambda$.

La finalidad del ejercicio es construir el modelo exponencial correspondiente y emplear tanto la función de distribución acumulada $F(x)$ como la función de supervivencia $S(x) = 1 - F(x)$ para evaluar probabilidades sobre colas y subintervalos continuos sin necesidad de resolver nuevas integrales.

1. Convertimos la esperanza de vida de $1\,200\text{ horas}$ a meses (considerando $30\text{ días/mes} \times 24\text{ horas/día} = 720\text{ horas/mes}$) y calculamos la tasa unitaria $\lambda$ como el inverso de dicha media para definir $X \sim \mathrm{Exp}(\lambda = \frac{3}{5})$.

$$\mu = \mathbb{E}[X] = \frac{1\,200}{30 \cdot 24} = \frac{1\,200}{720} = \frac{5}{3}\text{ meses} \implies \lambda = \frac{1}{\mu} = \frac{3}{5}\text{ fallos/mes}$$

2. Expresamos el umbral de $50\text{ días}$ en meses ($50 / 30 = \frac{5}{3}\text{ meses}$) y calculamos la probabilidad de supervivencia $\mathbb{P}(X > \frac{5}{3})$ evaluando $S(t) = e^{-\lambda t}$.

$$\mathbb{P}\left(X > \frac{5}{3}\right) = 1 - F\left(\frac{5}{3}\right) = e^{-\left(\frac{3}{5}\right)\left(\frac{5}{3}\right)} = e^{-1} \approx 0.3679 \quad (36.79\%)$$

3. Convertimos el umbral de $15\text{ días}$ a meses ($15 / 30 = \frac{1}{2}\text{ mes}$) y evaluamos directamente la FDA en $x = \frac{1}{2}$ para hallar la probabilidad de que el bombillo falle antes de medio mes.

$$\mathbb{P}\left(X < \frac{1}{2}\right) = F\left(\frac{1}{2}\right) = 1 - e^{-\left(\frac{3}{5}\right)\left(\frac{1}{2}\right)} = 1 - e^{-0.3} \approx 1 - 0.7408 = 0.2592 \quad (25.92\%)$$

4. Calculamos la probabilidad de que el bombillo dure entre $15$ y $50\text{ días}$ aplicando la [[PROBA 3-1 Variables Aleatorias#4. Operatoria de Intervalos e Inversión Analítica|propiedad de intervalos continuos]] $\mathbb{P}(a \le X \le b) = F(b) - F(a)$ con los valores acumulados ya obtenidos.

$$\mathbb{P}\left(\frac{1}{2} \le X \le \frac{5}{3}\right) = F\left(\frac{5}{3}\right) - F\left(\frac{1}{2}\right) = \left(1 - e^{-1}\right) - \left(1 - e^{-0.3}\right) = e^{-0.3} - e^{-1} \approx 0.3729$$

# 2. Momentos de la Distribución Exponencial

Conocer la función de densidad y la acumulada permite calcular cualquier probabilidad de intervalo, pero resumir el comportamiento global del fenómeno exige deducir sus parámetros escalares de localización, dispersión y asimetría. Debido a que el soporte de $X \sim \mathrm{Exp}(\lambda)$ se extiende hasta $+\infty$ y su densidad combina un factor polinómico con un factor exponencial, el cálculo de momentos requiere aplicar integración por partes sobre integrales impropias.

## 2.1. Deducción de la Esperanza Matemática

Partimos de la definición formal de [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#1. Esperanza Matemática|esperanza matemática]] continua evaluada sobre el recorrido activo $[0, +\infty)$:

$$\mathbb{E}[X] = \int_{-\infty}^{+\infty} x \cdot f(x)\,dx = \int_{0}^{+\infty} x \lambda e^{-\lambda x}\,dx = \lim_{b \to +\infty} \int_{0}^{b} x \lambda e^{-\lambda x}\,dx$$

Aplicamos la fórmula de integración por partes $\int u\,dv = uv - \int v\,du$ seleccionando los siguientes factores:

$$u = x \implies du = dx, \qquad dv = \lambda e^{-\lambda x}\,dx \implies v = -e^{-\lambda x}$$

Sustituimos ambos elementos en la integral definida sobre $[0, b]$:

$$\int_{0}^{b} x \lambda e^{-\lambda x}\,dx = \Big[ -x e^{-\lambda x} \Big]_{0}^{b} - \int_{0}^{b} \left(-e^{-\lambda x}\right) dx = -b e^{-\lambda b} + 0 + \int_{0}^{b} e^{-\lambda x}\,dx$$

Resolvemos la integral exponencial remanente y pasamos al límite cuando $b \to +\infty$:

$$\mathbb{E}[X] = \lim_{b \to +\infty} \left( -b e^{-\lambda b} + \left[ -\frac{1}{\lambda} e^{-\lambda x} \right]_{0}^{b} \right) = \lim_{b \to +\infty} \left( -\frac{b}{e^{\lambda b}} - \frac{1}{\lambda} e^{-\lambda b} + \frac{1}{\lambda} \right)$$

El primer sumando presenta una indeterminación del tipo $\frac{\infty}{\infty}$ que resolvemos aplicando la regla de L'Hôpital respecto a $b$ (con $\lambda > 0$):

$$\lim_{b \to +\infty} \frac{b}{e^{\lambda b}} = \lim_{b \to +\infty} \frac{1}{\lambda e^{\lambda b}} = 0$$

Dado que $\lim_{b \to +\infty} e^{-\lambda b} = 0$, se consolida la identidad fundamental entre la esperanza matemática y el inverso de la tasa:

$$\mathbb{E}[X] = \mu = 0 - 0 + \frac{1}{\lambda} = \frac{1}{\lambda}$$

## 2.2. Deducción de la Varianza

Para determinar la [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#3. Medidas de Dispersión y Escalamiento|varianza]] aplicamos el teorema de König, $\mathrm{Var}(X) = \mathbb{E}[X^2] - (\mathbb{E}[X])^2$, lo que exige calcular primero el segundo momento ordinario $\mathbb{E}[X^2]$:

$$\mathbb{E}[X^2] = \int_{0}^{+\infty} x^2 \lambda e^{-\lambda x}\,dx = \lim_{b \to +\infty} \int_{0}^{b} x^2 \lambda e^{-\lambda x}\,dx$$

Aplicamos integración por partes eligiendo $u = x^2$ ($du = 2x\,dx$) y $dv = \lambda e^{-\lambda x}\,dx$ ($v = -e^{-\lambda x}$):

$$\int_{0}^{b} x^2 \lambda e^{-\lambda x}\,dx = \Big[ -x^2 e^{-\lambda x} \Big]_{0}^{b} - \int_{0}^{b} \left(-e^{-\lambda x}\right)(2x\,dx) = -b^2 e^{-\lambda b} + \frac{2}{\lambda} \int_{0}^{b} x \lambda e^{-\lambda x}\,dx$$

Al tomar el límite cuando $b \to +\infty$, el primer término se anula por dominancia exponencial (aplicando dos veces la regla de L'Hôpital, $\lim_{b \to +\infty} \frac{b^2}{e^{\lambda b}} = \lim_{b \to +\infty} \frac{2}{\lambda^2 e^{\lambda b}} = 0$), mientras que la integral restante converge exactamente a $\mathbb{E}[X] = \frac{1}{\lambda}$:

$$\mathbb{E}[X^2] = 0 + \frac{2}{\lambda} \cdot \mathbb{E}[X] = \frac{2}{\lambda}\left(\frac{1}{\lambda}\right) = \frac{2}{\lambda^2}$$

Sustituimos $\mathbb{E}[X^2] = \frac{2}{\lambda^2}$ y $\mathbb{E}[X] = \frac{1}{\lambda}$ en la ecuación del teorema de König:

$$\mathrm{Var}(X) = \mathbb{E}[X^2] - \big(\mathbb{E}[X]\big)^2 = \frac{2}{\lambda^2} - \left(\frac{1}{\lambda}\right)^2 = \frac{2}{\lambda^2} - \frac{1}{\lambda^2} = \frac{1}{\lambda^2}$$

En consecuencia, la desviación estándar $\sigma = \sqrt{\mathrm{Var}(X)} = \frac{1}{\lambda}$ resulta numéricamente idéntica a la esperanza matemática del proceso.

## 2.3. Cálculo de la Mediana y Contrastación de Asimetría Positiva

Para localizar el punto que divide el área total bajo la densidad en dos mitades exactas de probabilidad $0.5$, aplicamos la definición de [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#4. Medidas de Tendencia Central y Asimetría|mediana]] continua $F(m) = 0.5$:

$$1 - e^{-\lambda m} = 0.5 \implies e^{-\lambda m} = 0.5 = \frac{1}{2}$$

Aplicamos logaritmo natural en ambos miembros de la igualdad y utilizamos la identidad $\ln(1/2) = -\ln(2)$:

$$-\lambda m = \ln\left(\frac{1}{2}\right) = -\ln(2) \implies m = \frac{\ln(2)}{\lambda} \approx \frac{0.6931}{\lambda}$$

Contrastando analíticamente las tres medidas de tendencia central de la distribución Exponencial para cualquier $\lambda > 0$:

1. **Moda ($x_m$):** Al ser $f(x) = \lambda e^{-\lambda x}$ estrictamente decreciente en $[0, \infty)$, su máximo global reside en el extremo inicial $x_m = 0$.
2. **Mediana ($m$):** Se ubica en $m = \frac{\ln(2)}{\lambda} \approx \frac{0.6931}{\lambda}$.
3. **Media ($\mu$):** Se sitúa en $\mu = \frac{1}{\lambda}$.

Dado que $0 < \ln(2) \approx 0.6931 < 1$ y dividir entre $\lambda > 0$ preserva el sentido de las desigualdades, se cumple de manera universal:

$$\text{Moda} = 0 < \text{Mediana} = \frac{\ln(2)}{\lambda} < \text{Media} = \frac{1}{\lambda}$$

Esta ordenación estricta demuestra que toda distribución Exponencial presenta una marcada asimetría positiva (sesgo a la derecha): la larga cola superior de valores poco frecuentes actúa como brazo de palanca y desplaza el centro de masa $\mu$ por encima de la mediana. En términos prácticos, exactamente el $50\%$ de los componentes falla antes de alcanzar el $69.3\%$ de su vida media esperada.

![[PROBA 5-2 Modelos Continuos II - Distribución Exponencial y Teorema de Ausencia de Memoria - Asimetría Exponencial y su Tendencia Central.webp]]

# 3. Teorema de Ausencia de Memoria

Una de las propiedades estructurales más notables de la distribución Exponencial es que el historial operativo acumulado en el pasado no altera en absoluto la distribución probabilística del tiempo restante en el futuro. Este fenómeno recibe el nombre de **ausencia de memoria** (‘memoryless’).

## 3.1. Demostración Analítica en el Paradigma Continuo

> [!QUOTE] **Teorema 1:** Ausencia de Memoria de la Distribución Exponencial
> 
> Sea $X \sim \mathrm{Exp}(\lambda)$ con $\lambda > 0$. Para cualesquiera números reales positivos $s, t \in \mathbb{R}^+$ ($s, t > 0$), la probabilidad condicional de que la variable supere un tiempo acumulado $s + t$, dado que ya ha superado el tiempo inicial $s$, es exactamente igual a la probabilidad no condicionada de superar el lapso adicional $t$ desde el inicio:
> 
> $$\mathbb{P}(X > s + t \mid X > s) = \mathbb{P}(X > t)$$

Imaginemos un reloj de arena ideal cuyo cuello de vidrio no sufre desgaste por el roce de los granos ni obstrucciones. Si observamos que el reloj lleva funcionando de forma continua durante un tiempo $s$ sin detenerse, la probabilidad de que siga fluyendo durante un intervalo adicional $t$ es idéntica a la probabilidad de que fluya durante ese mismo lapso $t$ cuando se pone en marcha por primera vez. El sistema no «recuerda» cuánto tiempo lleva operando ni acumula fatiga estructural.

Para demostrar este teorema partimos de la definición formal de [[PROBA 2-2 Probabilidad Condicional#1. Probabilidad Condicional y Reducción del Espacio Muestral|probabilidad condicional]] aplicada sobre los eventos $\{X > s + t\}$ y $\{X > s\}$:

$$\mathbb{P}(X > s + t \mid X > s) = \frac{\mathbb{P}\big(\{X > s + t\} \cap \{X > s\}\big)}{\mathbb{P}(X > s)}$$

Como $t > 0$, se cumple que $s + t > s$, por lo que todo resultado perteneciente al intervalo $(s + t, +\infty)$ pertenece automáticamente al intervalo más amplio $(s, +\infty)$. Al existir la inclusión estricta $\{X > s + t\} \subset \{X > s\}$, la intersección de ambos eventos se reduce al conjunto más restrictivo $\{X > s + t\}$:

$$\mathbb{P}(X > s + t \mid X > s) = \frac{\mathbb{P}(X > s + t)}{\mathbb{P}(X > s)}$$

Sustituimos tanto el numerador como el denominador mediante la función de supervivencia exponencial $S(u) = \mathbb{P}(X > u) = 1 - F(u) = e^{-\lambda u}$:

$$\frac{\mathbb{P}(X > s + t)}{\mathbb{P}(X > s)} = \frac{e^{-\lambda(s + t)}}{e^{-\lambda s}}$$

Aplicamos la propiedad de multiplicación de potencias de igual base en el numerador ($e^{-\lambda(s + t)} = e^{-\lambda s - \lambda t} = e^{-\lambda s} \cdot e^{-\lambda t}$) y cancelamos el factor común $e^{-\lambda s} > 0$:

$$\frac{e^{-\lambda s} \cdot e^{-\lambda t}}{e^{-\lambda s}} = e^{-\lambda t} = \mathbb{P}(X > t) \quad \blacksquare$$

Dado que $X$ es una variable aleatoria continua y $\mathbb{P}(X = u) = 0$ para todo punto aislado $u$, la identidad es igualmente válida formulada con desigualdades no estrictas: $\mathbb{P}(X \ge s + t \mid X > s) = \mathbb{P}(X \ge t)$

La distribución Exponencial es la única distribución continua que posee la propiedad de ausencia de memoria; cualquier otra densidad continua introduce dependencia respecto al tiempo transcurrido $s$.

## 3.2. Tasa de Riesgo Constante

En teoría de la fiabilidad se define la función de tasa de riesgo (o tasa instantánea de fallo, denotada por $h(t)$) como la velocidad instantánea a la que fallan los componentes que han logrado sobrevivir hasta el instante $t$:

$$h(t) = \lim_{\Delta t \to 0^+} \frac{\mathbb{P}(t \le X < t + \Delta t \mid X > t)}{\Delta t} = \frac{f(t)}{S(t)} = \frac{f(t)}{1 - F(t)}$$

Al evaluar este cociente para una variable $X \sim \mathrm{Exp}(\lambda)$ sustituyendo $f(t) = \lambda e^{-\lambda t}$ y $S(t) = e^{-\lambda t}$, el término exponencial se cancela por completo:

$$h(t) = \frac{\lambda e^{-\lambda t}}{e^{-\lambda t}} = \lambda \quad (\text{constante para todo } t \ge 0)$$

Este resultado explica la física profunda del modelo exponencial: la propensión inmediata al fallo $h(t)$ no crece ni disminuye con la edad $t$ del componente. Físicamente, un elemento cuya vida útil sigue una distribución exponencial **no envejece**; en cualquier instante $t$ en que siga operativo, su comportamiento estocástico futuro es indistinguible del de un componente recién salido de fábrica («como nuevo»). Los fallos no ocurren por desgaste interno acumulado, sino por eventos externos puramente aleatorios (como una sobretensión eléctrica repentina o un impacto fortuito) que golpean con tasa constante $\lambda$.

> [!EXAMPLE] **Ejemplo 2:** Supervivencia de un Transformador Eléctrico Residencial
> 
> La vida útil de un transformador eléctrico residencial sigue una distribución exponencial con tiempo medio de supervivencia de $\mu = 5\text{ años}$ ($\lambda = 0.2\text{ fallos/año}$). Si un transformador lleva $4\text{ años}$ operando de forma ininterrumpida sin averías, calcule la probabilidad de que supere los $7\text{ años}$ de vida total aplicando formalmente el teorema de ausencia de memoria.

En este ejercicio analizamos la fiabilidad de un componente eléctrico cuya tasa de fallo permanece constante a lo largo del tiempo. Dado que ya tenemos certeza de que el transformador ha sobrevivido los primeros $4\text{ años}$, la pregunta plantea una probabilidad condicional sobre su horizonte de vida total.

La finalidad es descomponer el tiempo total exigido ($7\text{ años}$) en el tiempo ya transcurrido ($s = 4\text{ años}$) más el tiempo adicional requerido ($t = 3\text{ años}$), y aplicar el teorema de ausencia de memoria para demostrar que los $4\text{ años}$ previos de operación no degradan sus probabilidades futuras de supervivencia.

1. Definimos la variable aleatoria $X =$ «tiempo de vida útil del transformador en años» con distribución $X \sim \mathrm{Exp}(\lambda = 0.2)$, verificando la relación entre la media dada y la tasa unitaria.

$$\mu = 5\text{ años} \implies \lambda = \frac{1}{\mu} = \frac{1}{5} = 0.2\text{ fallos/año}$$

2. Expresamos la probabilidad solicitada de superar los $7\text{ años}$ totales sabiendo que ya superó los $4\text{ años}$ ($\mathbb{P}(X > 7 \mid X > 4)$) separando $7 = 4 + 3$ (identificando $s = 4\text{ años}$ y $t = 3\text{ años}$).

$$\mathbb{P}(X > 7 \mid X > 4) = \mathbb{P}(X > 4 + 3 \mid X > 4)$$

3. Aplicamos formalmente el Teorema de Ausencia de Memoria para descartar los $4\text{ años}$ de servicio ya transcurridos y reducir el cálculo a la probabilidad de supervivencia de un transformador nuevo durante $3\text{ años}$ adicionales.

$$\mathbb{P}(X > 4 + 3 \mid X > 4) = \mathbb{P}(X > 3)$$

4. Evaluamos $\mathbb{P}(X > 3)$ mediante la función de supervivencia $S(3) = e^{-\lambda \cdot 3}$, obteniendo una probabilidad aproximada del $54.88\%$.

$$\mathbb{P}(X > 3) = 1 - F(3) = e^{-0.2 \cdot 3} = e^{-0.6} \approx 0.5488 \quad (54.88\%)$$

# 4. Síntesis Comparativa

La distribución Exponencial ocupa una posición central entre los modelos continuos no acotados debido a su vínculo directo con el proceso de Poisson y a sus propiedades estructurales frente a operaciones de mínimo y reescalamiento:

- **Distribución del mínimo de variables exponenciales independientes:** Si $X_1, X_2, \dots, X_n$ son variables aleatorias exponenciales independientes con tasas individuales $\lambda_1, \lambda_2, \dots, \lambda_n$, el tiempo continuo hasta que ocurra el primer evento o fallo entre todos ellos, definido como $X_{\min} = \min(X_1, X_2, \dots, X_n)$, sigue también una distribución Exponencial con tasa igual a la suma de las tasas individuales:
    
$$X_{\min} \sim \mathrm{Exp}\left(\sum_{i=1}^{n} \lambda_i\right)$$
    
    En cambio, el tiempo hasta el último fallo ($X_{\max} = \max(X_1, \dots, X_n)$) **no** es exponencial, y la suma de $n$ variables exponenciales independientes de igual tasa $\lambda$ sigue una distribución Gamma con parámetro de forma $n$.
    
- **Invarianza bajo cambio de escala positiva:** Si $X \sim \mathrm{Exp}(\lambda)$ y $c > 0$ es una constante real positiva (por ejemplo, un factor de conversión de horas a minutos), la variable reescalada $Y = cX$ sigue una distribución $\mathrm{Exp}(\lambda / c)$, preservando la morfología exponencial y ajustando inversamente la tasa.
    
- **Constancia del coeficiente de variación:** Para cualquier valor de $\lambda > 0$, la desviación estándar $\sigma = \frac{1}{\lambda}$ es numéricamente idéntica a la media $\mu = \frac{1}{\lambda}$, por lo que su coeficiente de variación es invariante e igual a $\mathrm{CV} = \frac{\sigma}{\mu} = 1$.

| **Característica**                | **Exponencial**                                                                                                                              |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Notación**                      | $X \sim \mathrm{Exp}(\lambda)$ o $X \sim \mathrm{Exponencial}(\lambda)$                                                                      |
| **Parámetros**                    | $\lambda \in \mathbb{R}^+$ ($\lambda > 0$, tasa unitaria de ocurrencia; inverso de la media $\mu = 1/\lambda$)                               |
| **Soporte ($\mathbb{R}_X$)**      | $[0, \infty)$                                                                                                                                |
| **FDP**                           | $f(x) = \lambda e^{-\lambda x}$ para $x \ge 0$                                                                                               |
| **FDA**                           | $F(x) = 1 - e^{-\lambda x}$ para $x \ge 0$ (Función de supervivencia: $S(x) = 1 - F(x) = e^{-\lambda x}$)                                    |
| $\mathbb{E}[X]$                   | $\mu = \dfrac{1}{\lambda}$                                                                                                                   |
| $\mathrm{Var}(X)$                 | $\sigma^2 = \dfrac{1}{\lambda^2}$                                                                                                            |
| **Tendencia Central y Asimetría** | Moda en $x_m = 0 < \text{Mediana} = \dfrac{\ln(2)}{\lambda} < \text{Media} = \dfrac{1}{\lambda}$; asimetría positiva estricta                |
| **Propiedad Distintiva**          | Única distribución continua sin memoria ($\mathbb{P}(X > s + t \mid X > s) = \mathbb{P}(X > t)$) y tasa de riesgo constante $h(t) = \lambda$ |

## 4.1. Criterios de Selección del Modelo

Para reconocer que un problema exige aplicar la distribución Exponencial, conviene verificar tres indicadores en el planteamiento del enunciado:

- **Variable continua de espera hasta un único evento:** La incógnita mide un lapso continuo de tiempo (o distancia) transcurrido desde un instante inicial hasta que ocurre una sola vez el suceso observado: «tiempo que dura una bombilla antes de quemarse», «tiempo entre dos llamadas consecutivas» o «duración de atención de un cliente en taquilla».
    
- **Dato expresado como tasa constante o vida media sin desgaste:** El enunciado proporciona una frecuencia promedio constante de eventos por unidad de tiempo (que corresponde directamente a $\lambda$) o un tiempo promedio esperado entre ocurrencias (que corresponde a $\mu$, exigiendo calcular $\lambda = 1/\mu$). También puede mencionarse explícitamente que los eventos siguen un proceso de Poisson o que el componente «no envejece».
    
- **Preguntas condicionadas sobre tiempo de supervivencia adicional:** Si el problema pregunta por la probabilidad de que un equipo que ya lleva funcionando $s$ horas sobreviva al menos $t$ horas adicionales ($\mathbb{P}(X > s + t \mid X > s)$), es una señal directa del teorema de ausencia de memoria exponencial, que reduce el cálculo a $\mathbb{P}(X > t) = e^{-\lambda t}$.

## 4.2. Asunción Exponencial frente al Desgaste Físico Real

En ingeniería de mantenimiento, logística y teoría de colas, modelar los tiempos entre fallos o entre llegadas mediante una distribución Exponencial ofrece una ventaja analítica decisiva: al depender de un único parámetro $\lambda$ y carecer de memoria, permite resolver sistemas complejos de líneas de espera mediante ecuaciones algebraicas lineales sin rastrear la antigüedad individual de cada elemento.

Sin embargo, adoptar esta hipótesis introduce un compromiso de modelado importante frente al comportamiento físico real de muchos dispositivos:

- **Validez en fallos aleatorios externos:** La asunción exponencial describe con gran exactitud fenómenos gobernados por choques externos puramente aleatorios durante la etapa de vida útil estable de componentes electrónicos simples, fusibles o llegadas independientes de usuarios a un servicio.

- **Subestimación del riesgo por desgaste y fatiga:** En elementos mecánicos o electromecánicos sometidos a fricción, fatiga de materiales, corrosión o sobrecalentamiento acumulado (como rodamientos industriales, turbinas hidráulicas, neumáticos o motores de combustión), la tasa instantánea de fallo $h(t)$ no permanece constante, sino que crece aceleradamente con las horas de uso. Asimismo, si en un conjunto de mediciones empíricas la desviación estándar difiere drásticamente de la media ($\sigma \neq \mu$), la hipótesis exponencial subestima o distorsiona el riesgo en etapas avanzadas del ciclo de vida, obligando a emplear modelos con memoria de desgaste como la distribución de Weibull o la distribución Gamma.

# 5. Ejercicios Prácticos Resueltos

## 5.1. Tiempo de Despacho en una Caseta de Peaje

> [!EXAMPLE] **Ejemplo 3:** Atención de Vehículos en una Caseta de Peaje
> 
> En una estación de peaje de autopista, el tiempo que tarda un operador en cobrar y despachar cada vehículo sigue una distribución exponencial con una tasa promedio de atención de $\lambda = 2.5\text{ vehículos/minuto}$. Calcule el tiempo medio de atención por vehículo, la mediana del tiempo de despacho y la probabilidad de que un vehículo tarde entre $0.2$ y $0.8\text{ minutos}$ en ser atendido.

En este ejercicio cotidiano modelamos la duración continua de un servicio individual en una estación de peaje donde la velocidad promedio de despacho se conoce directamente como una tasa unitaria $\lambda$. Al tratarse de tiempos de atención independientes bajo ritmo constante, la variable aleatoria sigue una distribución Exponencial.

Lo que se busca es transformar primero la tasa de servicio en su tiempo promedio esperado $\mu$ y calcular la mediana $m$ para observar el efecto de la asimetría positiva, para luego determinar la probabilidad de que la atención caiga dentro de la franja $[0.2, 0.8]\text{ minutos}$ mediante la diferencia de valores de la función de distribución acumulada.

1. Definimos la variable aleatoria $X =$ «tiempo de atención de un vehículo en minutos» con distribución $X \sim \mathrm{Exp}(\lambda = 2.5)$ sobre $\mathbb{R}_X = [0, \infty)$, y calculamos el tiempo medio esperado de atención como el inverso de la tasa.

$$\mu = \mathbb{E}[X] = \frac{1}{\lambda} = \frac{1}{2.5} = 0.4\text{ min} \quad (24\text{ segundos})$$

2. Calculamos la mediana $m$ del tiempo de atención aplicando la fórmula $m = \frac{\ln(2)}{\lambda}$, comprobando que la mitad de los vehículos son despachados en menos de $16.64\text{ segundos}$.

$$m = \frac{\ln(2)}{2.5} \approx \frac{0.6931}{2.5} \approx 0.2773\text{ min} \quad (16.64\text{ segundos})$$

3. Planteamos la probabilidad de que el despacho dure entre $0.2$ y $0.8\text{ minutos}$ ($\mathbb{P}(0.2 \le X \le 0.8)$) como la diferencia $F(0.8) - F(0.2)$ empleando la FDA exponencial $F(x) = 1 - e^{-2.5x}$.

$$\mathbb{P}(0.2 \le X \le 0.8) = F(0.8) - F(0.2) = \left(1 - e^{-2.5 \cdot 0.8}\right) - \left(1 - e^{-2.5 \cdot 0.2}\right) = e^{-0.5} - e^{-2.0}$$

4. Evaluamos numéricamente ambos términos exponenciales para obtener la probabilidad exacta solicitada.

$$\mathbb{P}(0.2 \le X \le 0.8) \approx 0.6065 - 0.1353 = 0.4712 \quad (47.12\%)$$

## 5.2. Control de Intervalos en una Central Telefónica de Emergencias

> [!EXAMPLE] **Ejemplo 4:** Intervalo entre Llamadas en una Central de Emergencias
> Una central telefónica de atención ciudadana recibe llamadas de manera aleatoria e independiente a una tasa constante de $\lambda = 4\text{ llamadas/hora}$. Determine:
> 1. La probabilidad de que transcurran más de $20\text{ minutos}$ entre dos llamadas consecutivas.
> 2. La probabilidad de que, habiendo transcurrido ya $10\text{ minutos}$ sin recibir ninguna llamada, la próxima llamada entre antes de cumplirse $15\text{ minutos}$ adicionales.
> 
> 

En este caso de estudio analizamos los intervalos de silencio entre llamadas entrantes en una central telefónica homogénea. Dado que la tasa $\lambda$ está expresada por hora mientras que las preguntas del enunciado vienen formuladas en minutos, resulta fundamental convertir todos los tiempos a fracciones de hora para mantener la coherencia dimensional del modelo.

La finalidad es evaluar primero una probabilidad simple de supervivencia mediante $S(t) = e^{-\lambda t}$ y posteriormente combinar el teorema de ausencia de memoria con la regla del complemento para resolver una probabilidad condicional sobre el tiempo de espera adicional.

1. Definimos la variable aleatoria $T =$ «tiempo en horas transcurrido entre dos llamadas consecutivas» con distribución $T \sim \mathrm{Exp}(\lambda = 4)$, y expresamos los $20\text{ minutos}$ del primer inciso en horas ($20 / 60 = \frac{1}{3}\text{ h}$).

$$\mathbb{P}\left(T > \frac{1}{3}\right) = S\left(\frac{1}{3}\right) = e^{-4 \cdot \left(\frac{1}{3}\right)} = e^{-4/3} \approx 0.2636 \quad (26.36\%)$$

2. Para el segundo inciso, convertimos tanto el tiempo ya transcurrido ($s = 10\text{ min} = \frac{1}{6}\text{ h}$) como el tiempo adicional máximo ($t = 15\text{ min} = \frac{1}{4}\text{ h}$) a horas, y planteamos la probabilidad condicional buscada.

$$\mathbb{P}\left(T \le \frac{1}{6} + \frac{1}{4} \;\middle\vert{}\; T > \frac{1}{6}\right) = 1 - \mathbb{P}\left(T > \frac{1}{6} + \frac{1}{4} \;\middle\vert{}\; T > \frac{1}{6}\right)$$

3. Aplicamos el Teorema de Ausencia de Memoria para eliminar los $10\text{ minutos}$ iniciales de silencio y evaluamos la FDA exponencial en $t = \frac{1}{4}\text{ h}$.

$$\mathbb{P}\left(T \le \frac{1}{6} + \frac{1}{4} \;\middle\vert{}\; T > \frac{1}{6}\right) = 1 - \mathbb{P}\left(T > \frac{1}{4}\right) = F\left(\frac{1}{4}\right) = 1 - e^{-4 \cdot \left(\frac{1}{4}\right)} = 1 - e^{-1} \approx 0.6321$$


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