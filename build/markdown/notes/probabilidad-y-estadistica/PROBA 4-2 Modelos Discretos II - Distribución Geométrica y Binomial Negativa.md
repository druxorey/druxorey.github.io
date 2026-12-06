---
created: 2026-05-09T22:21:00
title: Modelos Discretos II - Distribución Geométrica y Binomial Negativa
semester: 4
subject:
  - "[[PROBA 0-0 Nota Informativa|Probabilidad y Estadística]]"
unit: 4
status: done
---

<h1 id="main-title"  align="center"> Distribución Geométrica y Binomial Negativa </h1>

> [!TLDR] SÍNTESIS 
> La **distribución Geométrica** y la **distribución Binomial Negativa** modelan el tiempo de espera discreto hasta registrar una cuota específica de eventos en ensayos de Bernoulli independientes. Caracterizadas por un recorrido infinito y el **teorema de ausencia de memoria**, estas herramientas probabilísticas permiten calcular la **esperanza matemática** y la **varianza** en procesos secuenciales donde el horizonte de repeticiones es indefinido.

En numerosos procesos de la vida cotidiana el objetivo del observador consiste en repetir una acción una y otra vez hasta alcanzar un resultado específico, lo único fijo es el criterio de parada. Cuando el horizonte de repeticiones pasa a depender del momento aleatorio en que se cumple la cuota deseada, los modelos de conteo con tamaño de muestra acotado resultan insuficientes porque el experimento podría prolongarse indefinidamente. Para describir este comportamiento es necesario invertir el enfoque de análisis y construir cronómetros discretos que midan la cantidad de iteraciones acumuladas hasta satisfacer la condición de éxito.

# 1. Modelado del Tiempo de Espera

En los experimentos repetitivos basados en [[PROBA 4-1 Modelos Discretos I - Distribuciones Uniforme Discreta, Bernoulli y Binomial#2. Distribución de Bernoulli|ensayos de Bernoulli]], cada prueba individual arroja únicamente dos desenlaces mutuamente excluyentes («éxito» con probabilidad constante $q \in (0, 1)$ y «fracaso» con probabilidad $1 - q$), manteniendo [[PROBA 2-2 Probabilidad Condicional#2. Independencia Estadística|independencia estadística]] entre intentos consecutivos.

A diferencia de la [[PROBA 4-1 Modelos Discretos I - Distribuciones Uniforme Discreta, Bernoulli y Binomial#3. Distribución Binomial|distribución Binomial]], donde el número total de ensayos $n$ está fijo y la incertidumbre recae sobre la cantidad de éxitos obtenidos, los modelos de tiempo de espera fijan de antemano la cantidad objetivo de éxitos $k \in \mathbb{N}$ y definen la [[PROBA 3-1 Variables Aleatorias#1.1. Variables Aleatorias Discretas|variable aleatoria discreta]] $X$ como el número total de ensayos ejecutados hasta alcanzar dicho $k$-ésimo acierto.

Esta inversión de perspectiva transforma por completo la estructura matemática del problema:

- **Horizonte no acotado superiormente:** Como cualquier sucesión finita de intentos puede resultar en fracaso, no existe un límite máximo teórico para la duración del experimento, por lo que el recorrido $\mathbb{R}_X$ es siempre un conjunto infinito numerable.

- **Clausura obligatoria en el último intento:** El experimento se detiene exactamente en el instante en que se produce el éxito que completa la meta, lo que impone una restricción estricta sobre el desenlace del ensayo final.

# 2. Distribución Geométrica

El caso más elemental de espera discreta ocurre cuando el experimento finaliza inmediatamente después de observar el primer éxito ($k = 1$). Este fenómeno queda modelado por la distribución Geométrica.

## 2.1. Espera hasta el Primer Éxito

> [!QUOTE] **Definición Formal 1:** Distribución Geométrica
> 
> Sea $X$ una variable aleatoria discreta que representa la cantidad total de ensayos de Bernoulli independientes e idénticamente distribuidos (con probabilidad de éxito $q \in (0, 1)$) necesarios hasta obtener el primer éxito. Se dice que $X$ sigue una **distribución Geométrica** con parámetro $q$, denotada como $X \sim \mathrm{Geom}(q)$.
> 
> - **Parámetro y recorrido:** $q \in (0, 1)$, y recorrido infinito numerable sobre los enteros positivos:
> 
> $$\mathbb{R}_X = \{1, 2, 3, \dots\} = \mathbb{N}$$
> 
> - **Función de Masa de Probabilidad (FDP):**
> 
> $$p(x) = \begin{cases} (1 - q)^{x - 1} q & \text{si } x \in \{1, 2, 3, \dots\} \\ 0 & \text{en otro caso} \end{cases}$$
> 
> - **Función de Distribución Acumulada (FDA):**
> 
> $$F(x) = \mathbb{P}(X \le x) = \begin{cases} 0 & \text{si } x < 1 \\ 1 - (1 - q)^{\lfloor x \rfloor} & \text{si } x \ge 1 \end{cases}$$
> 
> donde $\lfloor x \rfloor$ denota la función parte entera (piso) de $x$ (escrita también como $[x]$ en parte de la bibliografía del curso).

Funciona como un reloj de pulsos discretos que avanza un paso cada vez que intentamos encender un fósforo: si enciende al primer intento, el reloj marca $X = 0$; si falla dos veces y enciende al tercero, marca $X = 3$. Como siempre se requiere al menos un intento para obtener el primer acierto, el recorrido arranca en $1$, y dado que en teoría una mala racha podría extenderse sin fin, el soporte carece de cota superior.

## 2.2. Deducción de la FDP y de la FDA

Para construir la [[PROBA 3-1 Variables Aleatorias#2. Función de Densidad de Probabilidad|función de masa de probabilidad]] $p(x) = \mathbb{P}(X = x)$ en cualquier entero $x \ge 1$, observamos que obtener el primer éxito precisamente en el ensayo número $x$ exige una única secuencia cronológica posible: los primeros $x - 1$ ensayos deben terminar en fracaso y el ensayo número $x$ debe resultar en éxito.

Denotando por $F_i$ el evento «fracaso en el ensayo $i$» y por $E_x$ el evento «éxito en el ensayo $x$», expresamos el suceso $\{X = x\}$ como una intersección secuencial:

$$\{X = x\} = F_1 \cap F_2 \cap \dots \cap F_{x - 1} \cap E_x$$

Aplicando la [[PROBA 2-2 Probabilidad Condicional#3. Ley Multiplicativa de la Probabilidad|ley multiplicativa]] bajo la hipótesis de independencia entre ensayos, multiplicamos las $x - 1$ probabilidades de fracaso $(1 - q)$ por la probabilidad de éxito $q$ en la última posición:

$$p(x) = \mathbb{P}(X = x) = \underbrace{(1 - q)(1 - q)\cdots(1 - q)}_{x - 1\text{ veces}} \cdot q = (1 - q)^{x - 1} q$$

Verificamos que esta expresión define una FDP legítima sumando sobre todo el recorrido $\mathbb{R}_X = \{1, 2, 3, \dots\}$ mediante la suma de una serie geométrica convergente de razón $r = 1 - q \in (0, 1)$:

$$\sum_{x=1}^{\infty} p(x) = \sum_{x=1}^{\infty} (1 - q)^{x - 1} q = q \sum_{j=0}^{\infty} (1 - q)^j = q \left(\frac{1}{1 - (1 - q)}\right) = \frac{q}{q} = 1$$

Por su parte, para deducir la [[PROBA 3-1 Variables Aleatorias#3. Función de Distribución Acumulada (FDA)|función de distribución acumulada]] $F(x) = \mathbb{P}(X \le x)$ sin sumar $x$ términos individuales, utilizamos la [[PROBA 2-1 Espacios de Probabilidad y los Axiomas de Kolmogorov#2. La Función Probabilística|regla del complemento]]. Para un entero $x \ge 1$, el evento contrario a «lograr el primer éxito a más tardar en el intento $x$» ($\{X \le x\}$) es «fracasar en todos y cada uno de los primeros $x$ intentos consecutivos» ($\{X > x\}$):

$$F(x) = \mathbb{P}(X \le x) = 1 - \mathbb{P}(X > x)$$

Como $\{X > x\} = F_1 \cap F_2 \cap \dots \cap F_x$, la independencia entre pruebas implica que $\mathbb{P}(X > x) = (1 - q)^x$. Al sustituir esta probabilidad de supervivencia y extender la expresión a cualquier número real $x \ge 1$ mediante la función parte entera $\lfloor x \rfloor$, resulta:

$$F(x) = 1 - (1 - q)^{\lfloor x \rfloor} \quad (\text{para } x \ge 1)$$

![[PROBA 4-2 Modelos Discretos II - Distribución Geométrica y Binomial Negativa - FDP y FDA de la Distribución Geométrica.webp]]

> [!QUESTION] **Convención Alternativa de Parametrización ($W = X - 1$)**
> 
> En parte de la literatura estadística, la variable geométrica se define contando únicamente la cantidad de **fracasos previos** antes de observar el primer éxito, es decir, $W = X - 1$. Bajo esta convención el recorrido comienza en cero ($\mathbb{R}_W = \{0, 1, 2, \dots\}$), la FDP adopta la forma $p(w) = (1 - q)^w q$ y la esperanza se desplaza una unidad a la izquierda ($\mathbb{E}[W] = \mathbb{E}[X] - 1 = \frac{1 - q}{q}$), mientras que la varianza permanece inalterada ($\mathrm{Var}(W) = \mathrm{Var}(X) = \frac{1 - q}{q^2}$). Al resolver ejercicios es indispensable verificar si el enunciado cuenta el ensayo exitoso final o solo los fallos anteriores.

El cálculo directo de la [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#1. Esperanza Matemática|esperanza matemática]] y la [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#3. Medidas de Dispersión y Escalamiento|varianza]] de $X \sim \mathrm{Geom}(q)$ genera series infinitas aritmético-geométricas que se resuelven diferenciando término a término la serie geométrica estándar $\sum_{x=0}^{\infty} r^x = \frac{1}{1 - r}$ (válida para $\vert{}r\vert{} < 1$).

## 2.3. Deducción de la Esperanza Matemática

Partimos de la definición de esperanza matemática discreta y extraemos el factor constante $q$ fuera de la sumatoria:

$$\mathbb{E}[X] = \sum_{x=1}^{\infty} x \cdot p(x) = \sum_{x=1}^{\infty} x (1 - q)^{x - 1} q = q \sum_{x=1}^{\infty} x (1 - q)^{x - 1}$$

Derivamos formalmente ambos miembros de la serie geométrica convergente $\sum_{x=0}^{\infty} r^x = \frac{1}{1 - r}$ respecto a la razón $r$:

$$\frac{d}{dr}\left(\sum_{x=0}^{\infty} r^x\right) = \sum_{x=1}^{\infty} x r^{x - 1} = \frac{d}{dr}\left(\frac{1}{1 - r}\right) = \frac{1}{(1 - r)^2}$$

Sustituimos $r = 1 - q$ (donde $\vert{}1 - q\vert{} < 1$ al ser $0 < q < 1$), simplificando el denominador $1 - (1 - q) = q$:

$$\sum_{x=1}^{\infty} x (1 - q)^{x - 1} = \frac{1}{\big(1 - (1 - q)\big)^2} = \frac{1}{q^2}$$

Reemplazamos este resultado en la ecuación inicial de la esperanza y cancelamos un factor $q$:

$$\mathbb{E}[X] = q \left(\frac{1}{q^2}\right) = \frac{1}{q}$$

Este resultado posee una interpretación intuitiva directa: si un evento ocurre con probabilidad $q = \frac{1}{6}$ (como obtener un seis al lanzar un dado legal), en promedio harán falta $\mathbb{E}[X] = \frac{1}{1/6} = 6$ lanzamientos para observarlo por primera vez.

## 2.4. Deducción de la Varianza

Para aplicar el [[PROBA 3-2 Medidas Descriptivas de Variables Aleatorias#3. Medidas de Dispersión y Escalamiento|teorema de König]] ($\mathrm{Var}(X) = \mathbb{E}[X^2] - (\mathbb{E}[X])^2$), calculamos primero el segundo momento factorial $\mathbb{E}[X(X - 1)]$, cuyo factor $x(x - 1)$ encaja de forma natural con la segunda derivada de una potencia:

$$\mathbb{E}[X(X - 1)] = \sum_{x=1}^{\infty} x(x - 1)(1 - q)^{x - 1} q = q(1 - q)\sum_{x=2}^{\infty} x(x - 1)(1 - q)^{x - 2}$$

Diferenciamos por segunda vez la serie geométrica respecto a $r$:

$$\frac{d^2}{dr^2}\left(\sum_{x=0}^{\infty} r^x\right) = \sum_{x=2}^{\infty} x(x - 1)r^{x - 2} = \frac{d^2}{dr^2}\left(\frac{1}{1 - r}\right) = \frac{2}{(1 - r)^3}$$

Evaluamos esta identidad en $r = 1 - q$ para obtener el valor cerrado de la sumatoria:

$$\sum_{x=2}^{\infty} x(x - 1)(1 - q)^{x - 2} = \frac{2}{\big(1 - (1 - q)\big)^3} = \frac{2}{q^3}$$

Sustituimos este resultado en la expresión del segundo momento factorial:

$$\mathbb{E}[X(X - 1)] = q(1 - q) \cdot \frac{2}{q^3} = \frac{2(1 - q)}{q^2}$$

Expandimos algebraicamente $\mathbb{E}[X(X - 1)] = \mathbb{E}[X^2] - \mathbb{E}[X]$ para despejar el segundo momento ordinario $\mathbb{E}[X^2]$:

$$\mathbb{E}[X^2] = \mathbb{E}[X(X - 1)] + \mathbb{E}[X] = \frac{2(1 - q)}{q^2} + \frac{1}{q} = \frac{2 - 2q + q}{q^2} = \frac{2 - q}{q^2}$$

Finalmente, aplicamos el teorema de König restando el cuadrado de la esperanza matemática:

$$\mathrm{Var}(X) = \mathbb{E}[X^2] - \big(\mathbb{E}[X]\big)^2 = \frac{2 - q}{q^2} - \left(\frac{1}{q}\right)^2 = \frac{2 - q - 1}{q^2} = \frac{1 - q}{q^2}$$

## 2.4. Teorema de Ausencia de Memoria Discreto

La distribución Geométrica posee una propiedad estructural única dentro de todo el universo de modelos discretos: la ausencia de memoria («memoryless»).

> [!QUOTE] **Teorema 1:** Ausencia de Memoria de la Distribución Geométrica
> 
> Sea $X \sim \mathrm{Geom}(q)$ con $q \in (0, 1)$, y sean $s, t \in \mathbb{N}$ dos enteros positivos cualesquiera. La probabilidad condicional de requerir más de $t$ ensayos adicionales para alcanzar el primer éxito, dado que ya han fallado los primeros $s$ intentos, es idéntica a la probabilidad no condicionada de requerir más de $t$ ensayos desde el inicio:
> 
> $$\mathbb{P}(X > s + t \mid X > s) = \mathbb{P}(X > t)$$

Este teorema establece que el proceso estocástico no acumula desgaste, fatiga ni historial de fallos previos. Si lanzamos una moneda equilibrada diez veces seguidas y en todas sale sello ($s = 10$), la moneda no «debe» una cara en el siguiente lanzamiento ni mejora sus probabilidades por compensación: el ensayo número once parte exactamente con las mismas probabilidades que el primer lanzamiento del día.

Para demostrar esta propiedad, partimos de la definición formal de [[PROBA 2-2 Probabilidad Condicional#1. Probabilidad Condicional y Reducción del Espacio Muestral|probabilidad condicional]] aplicada sobre los eventos $\{X > s + t\}$ y $\{X > s\}$:

$$\mathbb{P}(X > s + t \mid X > s) = \frac{\mathbb{P}\big(\{X > s + t\} \cap \{X > s\}\big)}{\mathbb{P}(X > s)}$$

Como $t \ge 1$, todo resultado que supera $s + t$ intentos supera automáticamente los primeros $s$ intentos ($\{X > s + t\} \subset \{X > s\}$), por lo que la intersección coincide con el evento más restrictivo $\{X > s + t\}$:

$$\mathbb{P}(X > s + t \mid X > s) = \frac{\mathbb{P}(X > s + t)}{\mathbb{P}(X > s)}$$

Sustituimos tanto el numerador como el denominador mediante la probabilidad de supervivencia $\mathbb{P}(X > y) = 1 - F(y) = (1 - q)^y$ válida para todo entero $y \ge 1$:

$$\frac{\mathbb{P}(X > s + t)}{\mathbb{P}(X > s)} = \frac{(1 - q)^{s + t}}{(1 - q)^s}$$

Aplicamos la división de potencias de igual base restando los exponentes y reconocemos la expresión de $\mathbb{P}(X > t)$:

$$\frac{(1 - q)^{s + t}}{(1 - q)^s} = (1 - q)^{(s + t) - s} = (1 - q)^t = \mathbb{P}(X > t) \quad \blacksquare$$

> [!EXAMPLE] **Ejemplo 1:** Turnos al Bate hasta el Primer Hit y Ausencia de Memoria
> 
> En un juego de béisbol, un bateador posee un promedio de bateo histórico (‘Record Average’) de $200$, lo que significa que logra conectar un «hit» en una proporción $q = \frac{200}{1000} = 0.20$ de sus turnos al bate (saliendo «out» con probabilidad $1 - q = 0.80$), asumiendo turnos independientes con probabilidad constante. Sea $X$ la cantidad de turnos al bate consecutivos realizados hasta conectar su primer hit. Calcule:
> 
> 1. El número promedio de turnos esperados hasta el primer hit y la probabilidad de lograrlo exactamente en el cuarto turno.
>    
> 2. La probabilidad de que el bateador salga «out» en más de $3$ turnos consecutivos ($\mathbb{P}(X > 3)$).
>    
> 3. La probabilidad de que conecte un hit en alguno de sus próximos $2$ turnos (es decir, en el cuarto o quinto turno), sabiendo que ya lleva $3$ turnos seguidos saliendo «out».

En este ejercicio modelamos la espera discreta de un bateador hasta romper una racha. La finalidad es aplicar la distribución Geométrica para cuantificar tanto el tiempo medio de espera como la probabilidad de una secuencia prolongada de turnos fallidos.

Asimismo, en el tercer inciso se busca comprobar cómo el teorema de ausencia de memoria simplifica drásticamente el cálculo de probabilidades condicionales sobre rachas futuras al descartar la historia acumulada de los primeros tres turnos fallidos.

1. Definimos el modelo $X \sim \mathrm{Geom}(q = 0.20)$ sobre el recorrido $\mathbb{R}_X = \{1, 2, 3, \dots\}$ con probabilidad de fracaso $1 - q = 0.80$, y calculamos el número promedio esperado de turnos hasta el primer hit.

$$\mathbb{E}[X] = \frac{1}{q} = \frac{1}{0.20} = 5\text{ turnos al bate}$$

2. Evaluamos la FDP en $x = 4$ multiplicando los $3$ turnos iniciales fallidos por el éxito en el cuarto turno.

$$p(4) = \mathbb{P}(X = 4) = (1 - 0.20)^{4 - 1}(0.20) = (0.80)^3(0.20) = 0.512 \cdot 0.20 = 0.1024$$

3. Calculamos la probabilidad de salir «out» en más de $3$ turnos consecutivos ($\mathbb{P}(X > 3)$) utilizando el complemento de la función de distribución acumulada en $x = 3$.

$$\mathbb{P}(X > 3) = 1 - F(3) = 1 - \big[1 - (0.80)^3\big] = (0.80)^3 = 0.512$$

4. Para hallar la probabilidad condicional $\mathbb{P}(X = 4 \lor X = 5 \mid X > 3)$, aplicamos el teorema de ausencia de memoria: haber fallado los primeros $3$ turnos reinicia el proceso, por lo que acertar en el cuarto o quinto turno equivale a acertar en el primero o segundo turno desde el inicio.

$$\mathbb{P}(X = 4 \lor X = 5 \mid X > 3) = \mathbb{P}(X = 1 \lor X = 2) = p(1) + p(2) $$

$$\mathbb{P}(X = 4 \lor X = 5 \mid X > 3) = (0.20) + (0.80)(0.20) = 0.20 + 0.16 = 0.36$$

# 3. Distribución Binomial Negativa (Pascal)

Cuando el criterio de detención de un experimento no se satisface con un único éxito aislado, sino que exige reunir una cuota plural de $k$ éxitos ($k \ge 1$), la distribución Geométrica deja de ser suficiente. Para modelar la cantidad total de intentos necesarios hasta completar esa meta múltiple se introduce la distribución Binomial Negativa, conocida también como distribución de Pascal.

> [!QUESTION] Origen del Nombre «Binomial Negativa»
> 
> El nombre de esta distribución proviene de la expansión en serie de Maclaurin de un binomio con exponente negativo $(1 - r)^{-k}$ dada por el teorema del binomio generalizado de Newton:
> 
> $$(1 - r)^{-k} = \sum_{j=0}^{\infty} \binom{-k}{j} (-r)^j = \sum_{j=0}^{\infty} \binom{k + j - 1}{j} r^j$$
> 
> Al hacer el cambio de índice $x = k + j$ y sustituir $r = 1 - q$, cada término de esta serie corresponde exactamente a la probabilidad $p(x) = \binom{x - 1}{k - 1} q^k (1 - q)^{x - k}$, garantizando además que $\sum_{x=k}^{\infty} p(x) = q^k \big(1 - (1 - q)\big)^{-k} = q^k q^{-k} = 1$.

## 3.1. Espera por Múltiples Éxitos

> [!QUOTE] **Definición Formal 2:** Distribución Binomial Negativa (Pascal)
> 
> Sea $X$ una variable aleatoria discreta que contabiliza la cantidad total de ensayos de Bernoulli independientes e idénticamente distribuidos (con probabilidad de éxito $q \in (0, 1)$) realizados hasta obtener exactamente $k$ éxitos ($k \in \mathbb{N}$). Se dice que $X$ sigue una **distribución Binomial Negativa** con parámetros $k$ y $q$, denotada como $X \sim \mathrm{NegBin}(k; q)$ (o $X \sim \mathrm{NegBn}(k; q)$).
> 
> - **Parámetros y recorrido:** $k \in \mathbb{N}$ ($k \ge 1$) y $q \in (0, 1)$, con recorrido infinito numerable acotado inferiormente por $k$:
> 
> $$\mathbb{R}_X = \{k, k + 1, k + 2, \dots\}$$
> 
> - **Función de Masa de Probabilidad (FDP):**
> 
> $$p(x) = \begin{cases} \dbinom{x - 1}{k - 1} q^k (1 - q)^{x - k} & \text{si } x \in \{k, k + 1, k + 2, \dots\} \\ 0 & \text{en otro caso} \end{cases}$$
> 
> - **Función de Distribución Acumulada (FDA):**
> 
> $$F(x) = \mathbb{P}(X \le x) = \begin{cases} 0 & \text{si } x < k \\ \displaystyle\sum_{t=k}^{\lfloor x \rfloor} \dbinom{t - 1}{k - 1} q^k (1 - q)^{t - k} & \text{si } x \ge k \end{cases}$$

Imaginemos un vendedor que realiza llamadas telefónicas diarias y tiene como meta cerrar exactamente $k = 4$ ventas antes de dar por terminada su jornada. Cada llamada es independiente y tiene probabilidad $q$ de concretar una venta. Es lógicamente imposible que el vendedor alcance su cuota en menos de $4$ llamadas (de ahí que el recorrido inicie en $x = k$), pero si sufre rechazos intercalados, el cronómetro de llamadas totales irá avanzando hasta el preciso instante en que cierre la cuarta venta. Nótese que cuando $k = 1$, la fórmula colapsa exactamente en la distribución Geométrica ($\mathrm{NegBin}(1; q) \equiv \mathrm{Geom}(q)$).

## 3.2. Deducción de la FDP

Para que el experimento culmine exactamente en el ensayo número $x$ ($x \ge k$), deben cumplirse simultáneamente dos condiciones sobre la secuencia de resultados:

1. **Clausura en el intento número $x$:** El último ensayo ejecutado debe ser obligatoriamente el $k$-ésimo éxito, ya que es el evento que completa la cuota y detiene el proceso. La probabilidad de este suceso puntual es $q$.

2. **Distribución de los éxitos previos en los primeros $x - 1$ ensayos:** Antes del ensayo final deben haberse producido exactamente $k - 1$ éxitos y $(x - 1) - (k - 1) = x - k$ fracasos en cualquier orden posible dentro de los $x - 1$ intentos anteriores. La probabilidad de este bloque preliminar queda descrita por una distribución Binomial con parámetros $n' = x - 1$ y $x' = k - 1$ mediante el [[PROBA 1-2 Permutaciones, Variaciones y Combinatoria Avanzada#2. Selecciones sin Orden y Estructura de los Coeficientes Binomiales|coeficiente binomial]] $\binom{x - 1}{k - 1}$:

$$\mathbb{P}(k - 1\text{ éxitos en } x - 1\text{ ensayos}) = \binom{x - 1}{k - 1} q^{k - 1} (1 - q)^{x - k}$$

Dado que los primeros $x - 1$ ensayos son estocásticamente independientes del ensayo número $x$, multiplicamos ambas probabilidades para obtener la FDP de la Binomial Negativa:

$$p(x) = \left[\binom{x - 1}{k - 1} q^{k - 1} (1 - q)^{x - k}\right] \cdot q = \binom{x - 1}{k - 1} q^k (1 - q)^{x - k}, \quad x \ge k$$


> [!QUESTION]  ¿Por qué no se puede deducir la FDA de la Binomial Negativa?
> Toda variable aleatoria discreta define su fda como la suma acumulada de sus probabilidades puntuales hasta un umbral $x$ inclusive, $F(x) = \mathbb{P}(X \le x) = \sum_{x_i \le x} p(x_i)$, generando siempre una función escalonada discontinua donde cada peldaño ubicado en $x_i \in \mathbb{R}_X$ tiene una altura exacta igual a $p(x_i)$. Para $X \sim \mathrm{NegBin}(k; q)$, esa acumulación adopta la forma:
> 
> $$F(x) = \mathbb{P}(X \le x) = \begin{cases} 0 & \text{si } x < k \\ \displaystyle\sum_{t=k}^{\lfloor x \rfloor} \dbinom{t - 1}{k - 1} q^k (1 - q)^{t - k} & \text{si } x \ge k \end{cases}$$
> 
> En el caso particular de la distribución Geométrica ($k = 1$), el evento contrario a «lograr el primer éxito a más tardar en el intento $x$» consiste en un único escenario elemental: fracasar todos los primeros $\lfloor x \rfloor$ intentos consecutivos, lo que permite colapsar toda la sumatoria en la expresión compacta $F(x) = 1 - (1 - q)^{\lfloor x \rfloor}$. Sin embargo, cuando exigimos $k \ge 2$ éxitos, fracasar en cumplir la cuota dentro de los primeros $\lfloor x \rfloor$ ensayos abarca múltiples configuraciones posibles (obtener $0, 1, 2, \dots, k - 1$ éxitos), por lo que la suma no se simplifica en funciones elementales (en estadística avanzada se expresa mediante la función Beta incompleta regularizada, de manera análoga a lo que ocurre con la distribución Gamma en el dominio continuo).

## 3.3. Deducción de la Esperanza Matemática

El método más directo y transparente para hallar los momentos de $X \sim \mathrm{NegBin}(k; q)$ consiste en descomponer el tiempo de espera total en tramos parciales entre éxitos sucesivos.

Definimos $Y_1$ como la cantidad de ensayos necesarios hasta el primer éxito, $Y_2$ como los ensayos adicionales requeridos entre el primer y el segundo éxito, y en general $Y_i$ como los intentos transcurridos entre el éxito $(i - 1)$-ésimo y el $i$-ésimo éxito. Gracias a la independencia entre ensayos de Bernoulli y a la ausencia de memoria de cada espera individual, las variables $Y_1, Y_2, \dots, Y_k$ son independientes e idénticamente distribuidas según $Y_i \sim \mathrm{Geom}(q)$, y su suma reconstruye exactamente la variable total:

$$X = \sum_{i=1}^{k} Y_i, \quad \text{donde } Y_i \sim \mathrm{Geom}(q)\text{ i.i.d.}$$

Aplicamos la propiedad de linealidad de la esperanza matemática sobre la suma de las $k$ esperas geométricas y sustituimos $\mathbb{E}[Y_i] = \frac{1}{q}$:

$$\mathbb{E}[X] = \mathbb{E}\left[\sum_{i=1}^{k} Y_i\right] = \sum_{i=1}^{k} \mathbb{E}[Y_i] = \sum_{i=1}^{k} \frac{1}{q} = \frac{k}{q}$$

![[PROBA 4-2 Modelos Discretos II - Distribución Geométrica y Binomial Negativa - Comparación de la FDP de la Binomial Negativa.webp]]

## 3.4. Deducción de la Varianza

Dado que los tramos inter-éxito $Y_1, \dots, Y_k$ son mutuamente independientes, todas sus covarianzas cruzadas se anulan ($\mathrm{Cov}(Y_i, Y_j) = 0$ para $i \neq j$), permitiendo sumar directamente las varianzas individuales $\mathrm{Var}(Y_i) = \frac{1 - q}{q^2}$:

$$\mathrm{Var}(X) = \mathrm{Var}\left(\sum_{i=1}^{k} Y_i\right) = \sum_{i=1}^{k} \mathrm{Var}(Y_i) = \sum_{i=1}^{k} \frac{1 - q}{q^2} = \frac{k(1 - q)}{q^2}$$

# 4. Síntesis Comparativa

Aunque la distribución Geométrica y la Binomial Negativa comparten exactamente la misma mecánica generativa basada en ensayos de Bernoulli independientes con probabilidad de éxito $q$, el paso de esperar un único acierto ($k = 1$) a esperar una cuota múltiple ($k \ge 2$) modifica propiedades esenciales del proceso:

- **Degeneración y aditividad entre tramos de espera:** Cuando la meta de éxitos se fija en $k = 1$, la distribución Binomial Negativa colapsa exactamente en la distribución Geométrica: $\mathrm{NegBin}(1; q) \equiv \mathrm{Geom}(q)$. De forma recíproca, si $X_1 \sim \mathrm{NegBin}(k_1; q)$ y $X_2 \sim \mathrm{NegBin}(k_2; q)$ son variables aleatorias independientes con la misma tasa de éxito $q$, la espera acumulada para reunir ambos grupos de éxitos sigue una distribución $\mathrm{NegBin}(k_1 + k_2; q)$.
    
- **Pérdida de la ausencia de memoria para $k \ge 2$:** Mientras que la distribución Geométrica carece por completo de memoria, la Binomial Negativa pierde esta propiedad en cuanto $k \ge 2$. Aunque los fracasos pasados siguen sin influir en los ensayos futuros, el proceso sí necesita recordar cuántos éxitos parciales lleva acumulados: haber logrado ya $k - 1$ éxitos reduce el tiempo de espera restante a una variable $\mathrm{Geom}(q)$, alterando la distribución de los intentos faltantes respecto al inicio del experimento.
    
- **Convención alternativa de conteo de fracasos ($W = X - k$):** Al igual que ocurre en la distribución Geométrica con $W = X - 1$, parte de la literatura define la Binomial Negativa contando únicamente los **fracasos previos** antes de alcanzar el $k$-ésimo éxito ($W = X - k$). Bajo esa parametrización, el recorrido arranca en cero ($\mathbb{R}_W = \{0, 1, 2, \dots\}$), la FDP adopta la forma $p(w) = \binom{w + k - 1}{w} q^k (1 - q)^w$, la esperanza se desplaza a $\mathbb{E}[W] = \frac{k(1 - q)}{q}$ y la varianza permanece intacta en $\mathrm{Var}(W) = \frac{k(1 - q)}{q^2}$.

| **Característica**                | **Geométrica**                                                                                               | **Binomial Negativa (Pascal)**                                                                                |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| **Notación**                      | $X \sim \mathrm{Geom}(q)$                                                                                    | $X \sim \mathrm{NegBin}(k; q)$                                                                                |
| **Parámetros**                    | $q \in (0, 1)$                                                                                               | $k \in \mathbb{N}$ ($k \ge 1$), $\; q \in (0, 1)$                                                             |
| **Soporte ($\mathbb{R}_X$)**      | $\{1, 2, 3, \dots\} = \mathbb{N}$                                                                            | $\{k, k + 1, k + 2, \dots\}$                                                                                  |
| **FDP**                           | $p(x) = (1 - q)^{x - 1} q$                                                                                   | $p(x) = \dbinom{x - 1}{k - 1} q^k (1 - q)^{x - k}$                                                            |
| **FDA**                           | $F(x) = 1 - (1 - q)^{\lfloor x \rfloor}$ para $x \ge 1$                                                      | $F(x) = \displaystyle\sum_{t=k}^{\lfloor x \rfloor} \dbinom{t - 1}{k - 1} q^k (1 - q)^{t - k}$ para $x \ge k$ |
| $\mathbb{E}[X]$                   | $\dfrac{1}{q}$                                                                                               | $\dfrac{k}{q}$                                                                                                |
| $\mathrm{Var}(X)$                 | $\dfrac{1 - q}{q^2}$                                                                                         | $\dfrac{k(1 - q)}{q^2}$                                                                                       |
| **Tendencia Central y Asimetría** | Moda única en $x_m = 1$; estrictamente decreciente con asimetría positiva                                    | Moda en $x_m = k + \left\lfloor \dfrac{(k - 1)(1 - q)}{q} \right\rfloor$; asimetría positiva                  |
| **Propiedad Distintiva**          | Única distribución discreta con ausencia de memoria ($\mathbb{P}(X > s + t \mid X > s) = \mathbb{P}(X > t)$) | Suma de $k$ variables geométricas i.i.d.; exige que el último ensayo sea siempre éxito                        |

## 4.1. Criterios de Selección del Modelo

El rasgo distintivo de ambos modelos frente a la distribución Binomial es que el número de intentos no está fijado de antemano, sino que es precisamente la incógnita del problema:

- **Distribución Geométrica:** Se selecciona cuando se repiten ensayos independientes de Bernoulli hasta observar el primer éxito ($k = 1$), momento en el cual el experimento se detiene. Se reconoce por expresiones como «número de intentos hasta que ocurra por primera vez...», «cantidad de lanzamientos necesarios para lograr el primer acierto» o «probabilidad de que el primer fallo ocurra en la prueba número $x$».
    
- **Distribución Binomial Negativa (Pascal):** Se selecciona cuando se repiten ensayos independientes de Bernoulli hasta acumular una cuota fija de $k$ éxitos ($k \ge 2$), deteniendo el proceso exactamente en el ensayo donde ocurre el $k$-ésimo acierto. Se identifica cuando el enunciado fija la meta de éxitos $k$ y pregunta por el total de pruebas necesarias («cantidad de llamadas hasta cerrar la cuarta venta», «número de piezas inspeccionadas hasta hallar la tercera defectuosa» o «bateadores necesarios hasta registrar el tercer out»).

- **Cuidado con la definición de «éxito»:** En ambos modelos, el término «éxito» designa el evento que detiene el experimento (por ejemplo, hallar una bombilla defectuosa o registrar un fallo), por lo que su probabilidad $q$ debe corresponder siempre a dicho evento de parada y no necesariamente a un resultado favorable en sentido coloquial.

## 4.2. Dualidad con la Binomial y Compromisos frente al Desgaste

Para resolver cálculos de colas extensas y evaluar la validez física de estos modelos en problemas aplicados, resultan fundamentales dos propiedades adicionales:

- **Dualidad exacta con la distribución Binomial:** Dado que la FDA de la Binomial Negativa carece de fórmula elemental cerrada para $k \ge 2$, las probabilidades acumuladas sobre colas largas se calculan mediante su equivalencia lógica con una variable $Y \sim \mathrm{Binomial}(n; q)$. Tardar **más** de $n$ ensayos en conseguir $k$ éxitos ($\{X > n\}$) equivale exactamente a obtener **menos** de $k$ éxitos en los primeros $n$ ensayos ($\{Y < k\}$), cumpliéndose $\mathbb{P}(X > n) = \mathbb{P}(Y \le k - 1)$ y $\mathbb{P}(X \le n) = \mathbb{P}(Y \ge k)$.

- **Compromiso de modelado frente al desgaste o aprendizaje:** Suponer que $q$ permanece invariable ensayo tras ensayo implica ignorar cualquier efecto de fatiga mecánica o mejora por práctica. En procesos reales donde una herramienta pierde filo con cada uso o un operario se fatiga tras intentos repetidos, la probabilidad real de éxito $q_i$ disminuye progresivamente con el índice del intento $i$, provocando que los modelos Geométrico y Binomial Negativo puros subestimen la probabilidad de esperas muy prolongadas.

# 5. Ejercicios Prácticos Resueltos

## 5.1. Duración de una Entrada (‘Inning’) en Béisbol

> [!EXAMPLE] **Ejemplo 2:** Turnos al Bate hasta el Tercer Out en un Inning
> 
> Durante una entrada (‘inning’) de un juego de béisbol, los bateadores del equipo ofensivo consumen turnos al bate de manera independiente hasta que la defensa logra registrar el tercer «out» para cerrar la entrada. Suponiendo que cada bateador posee un promedio de bateo de $200$ (es decir, probabilidad de salir «out» $q = \frac{4}{5} = 0.80$ y probabilidad de conectar «hit» $1 - q = \frac{1}{5} = 0.20$), defina la variable aleatoria $W =$ «cantidad total de bateadores que tienen turno al bate hasta ocurrir el tercer out», indique su distribución y esperanza matemática, y calcule la probabilidad de que menos de $5$ bateadores participen en la entrada ($\mathbb{P}(W < 5)$).

En este ejercicio cotidiano (tomado de la guía del curso) analizamos un proceso de repetición donde el evento que hace avanzar hacia el cierre de la entrada es registrar un «out», y la cuota fija necesaria para detener el experimento es acumular exactamente $k = 3$ outs. A diferencia del ejemplo anterior donde el éxito era conectar un hit, aquí definimos como «éxito» del ensayo elemental el suceso de que el bateador salga out ($q = 0.80$).

Lo que se busca es identificar el modelo de Pascal correspondiente, calcular el promedio esperado de bateadores por entrada y evaluar la probabilidad acumulada $\mathbb{P}(W < 5)$ sumando las probabilidades puntuales de los únicos dos escenarios posibles dentro del soporte que satisfacen dicha desigualdad ($W = 3$ y $W = 4$).

1. Definimos cada turno al bate como un ensayo de Bernoulli con probabilidad de éxito («out») $q = 0.80$ y probabilidad de fracaso («hit») $1 - q = 0.20$, establecemos el modelo $W \sim \mathrm{NegBin}(k = 3; q = 0.80)$ sobre el recorrido $\mathbb{R}_W = \{3, 4, 5, \dots\}$ y calculamos el número esperado de bateadores en la entrada.

$$\mathbb{E}[W] = \frac{k}{q} = \frac{3}{0.80} = \frac{15}{4} = 3.75\text{ bateadores}$$

2. Descomponemos el evento «menos de $5$ bateadores tienen turno al bate» ($\{W < 5\}$) en la unión de los eventos mutuamente excluyentes $\{W = 3\}$ y $\{W = 4\}$, dado que el recorrido comienza en $k = 3$.

$$\mathbb{P}(W < 5) = \mathbb{P}(W \le 4) = \mathbb{P}(W = 3) + \mathbb{P}(W = 4) = p(3) + p(4)$$

3. Evaluamos la FDP de la Binomial Negativa en $w = 3$ (tres outs consecutivos sin hits) y en $w = 4$ (dos outs y un hit intercalados en los primeros tres bateadores, cerrando con el tercer out en el cuarto bateador).

$$p(3) = \binom{3 - 1}{3 - 1}(0.80)^3(0.20)^{3 - 3} = \binom{2}{2}(0.80)^3(0.20)^0 = 1 \cdot 0.512 \cdot 1 = 0.512$$

$$p(4) = \binom{4 - 1}{3 - 1}(0.80)^3(0.20)^{4 - 3} = \binom{3}{2}(0.80)^3(0.20)^1 = 3 \cdot 0.512 \cdot 0.20 = 0.3072$$

4. Sumamos ambas probabilidades puntuales para obtener la probabilidad exacta de que la entrada concluya antes del quinto bateador.

$$\mathbb{P}(W < 5) = 0.512 + 0.3072 = 0.8192 \quad (81.92\%)$$

## 5.2. Inspección de Control de Calidad con Cuota Terminal

> [!EXAMPLE] **Ejemplo 3:** Muestreo de Bombillas Defectuosas en Línea de Producción
> 
> En una fábrica de iluminación, un inspector de control de calidad extrae y prueba bombillas de un lote muy grande de manera independiente hasta encontrar exactamente $k = 3$ bombillas defectuosas para enviarlas a análisis técnico. Si la proporción histórica de bombillas defectuosas es $q = 0.08$, calcule el número esperado de bombillas que deberá probar el inspector, su desviación estándar y la probabilidad de que deba inspeccionar exactamente $15$ bombillas en total para culminar su objetivo.

En este problema industrial de control de calidad modelamos una inspección secuencial donde el proceso no se detiene tras un número fijo de revisiones, sino al completar una muestra objetivo de tres unidades defectuosas. Aquí cada prueba individual constituye un ensayo de Bernoulli en el que hallar una bombilla defectuosa representa el «éxito» ($q = 0.08$) y hallar una bombilla funcional representa el «fracaso» ($1 - q = 0.92$).

La finalidad del ejercicio es caracterizar primero el esfuerzo promedio de inspección ($\mathbb{E}[X]$) y la variabilidad esperada del proceso ($\sigma_X$), para luego evaluar la probabilidad puntual de que el tercer defecto aparezca exactamente en la decimoquinta bombilla revisada ($p(15)$).

1. Definimos la variable aleatoria $X =$ «cantidad total de bombillas inspeccionadas hasta encontrar la tercera defectuosa», establecemos el modelo $X \sim \mathrm{NegBin}(k = 3; q = 0.08)$ sobre el recorrido $\mathbb{R}_X = \{3, 4, 5, \dots\}$ y calculamos el número promedio de bombillas revisadas.

$$\mathbb{E}[X] = \frac{k}{q} = \frac{3}{0.08} = 37.5\text{ bombillas}$$

2. Calculamos la varianza $\mathrm{Var}(X)$ y extraemos su raíz cuadrada no negativa para determinar la desviación estándar $\sigma_X$ del esfuerzo de inspección.

$$\mathrm{Var}(X) = \frac{k(1 - q)}{q^2} = \frac{3(1 - 0.08)}{(0.08)^2} = \frac{3 \cdot 0.92}{0.0064} = \frac{2.76}{0.0064} = 431.25\text{ bombillas}^2$$

$$\sigma_X = \sqrt{431.25} \approx 20.7666\text{ bombillas}$$

3. Planteamos la FDP de la Binomial Negativa en $x = 15$, exigiendo que en las primeras $14$ bombillas aparezcan exactamente $2$ defectuosas y $12$ funcionales, cerrando con la tercera defectuosa en la posición $15$.

$$p(15) = \binom{15 - 1}{3 - 1}(0.08)^3(1 - 0.08)^{15 - 3} = \binom{14}{2}(0.08)^3(0.92)^{12}$$

4. Evaluamos el coeficiente binomial y las potencias respectivas para obtener la probabilidad exacta solicitada.

$$\binom{14}{2} = \frac{14 \cdot 13}{2 \cdot 1} = 91, \qquad (0.08)^3 = 0.000512, \qquad (0.92)^{12} \approx 0.367666$$

$$p(15) = 91 \cdot (0.000512) \cdot (0.367666) \approx 0.01713 \quad (1.71\%)$$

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