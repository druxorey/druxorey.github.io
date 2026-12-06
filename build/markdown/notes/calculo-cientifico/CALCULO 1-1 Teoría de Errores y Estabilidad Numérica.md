---
created: 2026-11-28 16:17
title: Teoría de Errores y Estabilidad Numérica
semester: 5
subject:
  - "[[CALCULO 0-0 Nota Informativa|Cálculo Científico]]"
unit: 1
status: done
---

<h1 id="main-title"  align="center"> Teoría de Errores y Estabilidad Numérica </h1>

> [!TLDR] SÍNTESIS 
> El Cálculo Científico traslada la **matemática continua** a entornos digitales discretos mediante aproximaciones que inevitablemente introducen discrepancias. La **teoría de errores** clasifica estas desviaciones según su origen en el modelado, la medición, el truncamiento y el redondeo, mientras que el **análisis de estabilidad** y el **condicionamiento** evalúan cuantitativamente la sensibilidad del problema y la propagación de inexactitudes para garantizar resultados numéricos confiables.

Las leyes de la naturaleza se expresan mediante ecuaciones sobre magnitudes que varían de forma continua en el espacio y el tiempo, sin embargo los procesadores digitales con los que simulamos estos fenómenos operan exclusivamente con estados discretos y disponen de una cantidad finita de memoria para cada número. Resulta inevitable sustituir infinitos decimales por representaciones recortadas y reemplazar operaciones analíticas exactas por secuencias finitas de sumas y multiplicaciones aproximadas.

Esto plantea una pregunta crítica para la ciencia: si cada paso de una simulación introduce pequeñas inexactitudes, ¿cuándo se mantienen acotadas esas discrepancias hasta entregar un resultado confiable y cuándo se amplifican hasta destruir por completo el significado físico de la respuesta? Responder a este dilema exige distinguir entre las limitaciones propias del problema matemático y los defectos de los métodos empleados para resolverlo.

# 1. El Paradigma de la Simulación Computacional

La computación tradicional concentra gran parte de su esfuerzo en estructuras inherentemente discretas: grafos, cadenas de caracteres, autómatas finitos o bases de datos relacionales, donde los datos son exactos y los algoritmos alcanzan la solución exacta en un número finito de pasos. El Cálculo Científico ocupa el territorio complementario: el diseño, análisis e implementación de algoritmos para resolver problemas matemáticos formulados sobre magnitudes continuas como la posición, la velocidad, la temperatura, la presión o los campos electromagnéticos.

La mayoría de los modelos de la matemática continua carecen de fórmulas analíticas cerradas que permitan hallar su solución en una cantidad finita de operaciones. En consecuencia, el Cálculo Científico adopta como estrategia la sustitución de un problema continuo difícil por otro problema discreto más sencillo cuya solución sea idéntica o suficientemente cercana a la original. Algunos ejemplos de esta estrategia son:

- Reemplazar espacios vectoriales de dimensión infinita por espacios de dimensión finita.

- Sustituir procesos infinitos (como límites, series infinitas, integrales) por procesos finitos tales como sumas parciales, diferencias finitas o cuadraturas numéricas.

- Transformar ecuaciones diferenciales en sistemas de ecuaciones algebraicas, y aproximar problemas no lineales mediante sucesiones de problemas lineales.

- Reemplazar funciones trascendentes complejas por polinomios y matrices densas generales por matrices estructuradas (triangulares, diagonales o tridiagonales).

## 1.1. El Flujo de Trabajo de la Simulación Computacional

La simulación computacional constituye hoy el tercer pilar de la investigación científica junto a la teoría y el experimento, permitiendo explorar escenarios inaccesibles en el laboratorio (como la colisión de agujeros negros regida por las ecuaciones de Einstein) o realizar «prototipado virtual» en ingeniería. Todo estudio basado en simulación atraviesa seis etapas acopladas:

1. **Modelado físico-matemático:** Formular las ecuaciones (algebraicas, diferenciales o integrales) que abstraen el fenómeno real.

2. **Diseño y análisis de algoritmos numéricos:** Seleccionar o construir métodos discretos convergentes, eficientes y confiables para resolver las ecuaciones del modelo.

3. **Implementación en software:** Traducir los algoritmos a código científico respetando las restricciones de la aritmética finita y la jerarquía de memoria.

4. **Ejecución:** Correr el programa sobre la arquitectura computacional disponible para generar los datos numéricos.

5. **Visualización:** Representar los resultados en estructuras gráficas comprensibles.

6. **Interpretación y validación:** Contrastar las salidas numéricas con la teoría y las mediciones experimentales, retroalimentando las etapas anteriores cuando se detectan discrepancias.

## 1.2. Problemas Bien Planteados y Necesidad del Análisis Cuantitativo

Para que un problema matemático sea plausible, primero debe poseer sentido físico y matemático. Siguiendo la formulación clásica de Jacques Hadamard, un problema está bien planteado si satisface tres condiciones simultáneas: 

1) Existe al menos una solución.
2) Dicha solución es única.
3) La solución depende de manera continua de los datos de entrada.

Cuando alguna de estas condiciones falla, el problema se denomina mal planteado. Sin embargo, en el entorno discreto de un computador, la mera continuidad resulta insuficiente. Un problema puede tener solución única y continua respecto a sus datos, pero variar en varios órdenes de magnitud ante una perturbación microscópica en las entradas.

Debido a que los computadores no representan todos los números reales con exactitud, cada dato ingresado y cada operación aritmética introducen pequeñas perturbaciones. Por ello, el analista numérico necesita métricas cuantitativas para clasificar el origen de las aproximaciones y medir su impacto.

> [!QUESTION] ¿Puede un problema bien planteado ser intratable en un computador?
> 
> Sí. La condición de Hadamard solo exige que la aplicación de datos a solución sea continua, lo cual garantiza que si la perturbación en los datos tiende a cero, el cambio en la solución también tenderá a cero. No obstante, esa continuidad no acota cuán empinada puede ser la pendiente de cambio: un sistema lineal $2 \times 2$ de rectas casi paralelas tiene solución única y continua, pero una variación de $10^{-6}$ en un coeficiente puede desplazar el punto de intersección en millones de unidades, volviéndolo prácticamente irresoluble sin aritmética de altísima precisión.

# 2. Taxonomía de las Fuentes de Aproximación

Al evaluar la confiabilidad de un resultado se tiene que identificar de dónde provienen las desviaciones respecto a la realidad. Si una simulación arroja un valor erróneo, atribuir toda la responsabilidad al código sería incorrecto, pues el modelo matemático y las mediciones iniciales ya arrastran incertidumbres antes de la ejecución.

Para aislar el origen de cada discrepancia, consideremos el problema prototípico de evaluar una función exacta $f: \mathbb{R} \to \mathbb{R}$ en un dato verdadero $x \in \mathbb{R}$. En la práctica no disponemos del dato exacto $x$, sino de una aproximación $\hat{x}$, ni ejecutamos la función ideal $f$, sino un algoritmo aproximado $\hat{f}$. Sumando y restando el término intermedio $f(\hat{x})$, la discrepancia global se descompone en dos fuentes independientes.

> [!QUOTE] **Definición 1:** Descomposición Fundamental del Error Total
> 
> Sea $f: \mathbb{R} \to \mathbb{R}$ la función matemática exacta evaluada en el dato verdadero $x$, y sea $\hat{f}$ el algoritmo aproximado evaluado sobre el dato perturbado $\hat{x}$. El error total cometido admite la descomposición aditiva:
> 
> $$\hat{f}(\hat{x}) - f(x) = \underbrace{\left[\hat{f}(\hat{x}) - f(\hat{x})\right]}_{\text{Error computacional}} + \underbrace{\left[f(\hat{x}) - f(x)\right]}_{\text{Error propagado de datos}}$$

Esta identidad algebraica separa dos responsabilidades distintas. El segundo sumando, $f(\hat{x}) - f(x)$, representa la diferencia que obtendría incluso un computador infinito y perfecto por el simple hecho de alimentar el problema con un dato inicial inexacto $\hat{x}$. La elección del algoritmo no tiene efecto alguno sobre este término. El primer sumando, $\hat{f}(\hat{x}) - f(\hat{x})$, constituye el error computacional: mide la inexactitud introducida exclusivamente por el método numérico y la aritmética de la máquina al procesar el dato $\hat{x}$.

## 2.1. Errores Previos al Cómputo

Los errores previos al cómputo determinan el término $\hat{x} - x$ y suelen escapar al control directo del programador, aunque fijan un techo máximo a la exactitud alcanzable:

- **Simplificaciones de modelado:** Todo modelo matemático idealiza la realidad omitiendo fenómenos secundarios, como despreciar la resistencia del aire en tiro parabólico.

- **Incertidumbre en mediciones empíricas:** Los instrumentos de laboratorio poseen resolución finita y están sujetos a ruido aleatorio o sesgos sistemáticos. Incluso las constantes fundamentales de la física (como la constante gravitacional $G$ o la constante de Planck $h$) se conocen experimentalmente con alrededor de $8$ o $9$ dígitos decimales significativos.

- **Errores heredados de cálculos previos:** En simulaciones multietapa, los datos de entrada de un módulo suelen ser las salidas aproximadas de una etapa anterior.

## 2.2. Errores Generados Durante el Cómputo

El error computacional $\hat{f}(\hat{x}) - f(\hat{x})$ se subdivide a su vez en dos mecanismos fundamentales sobre los cuales el analista numérico sí posee control de diseño:

- **Error de truncamiento (o discretización):** Surge al sustituir un proceso matemático infinito por un procedimiento finito. Aparece al cortar una serie infinita de Taylor tras un número finito de términos, al reemplazar una derivada por un cociente incremental de paso $h > 0$, al aproximar una integral mediante una suma finita de áreas o al detener un método iterativo antes de alcanzar el límite teórico. Representa la discrepancia que existiría incluso si el computador ejecutara aritmética real exacta sin redondeos.

- **Error de redondeo:** Proviene de la imposibilidad de representar el continuo infinito de los números reales $\mathbb{R}$ dentro de una memoria digital finita. Números irracionales como $\pi$ o racionales con expansión binaria periódica como $1/10$ deben aproximarse mediante el conjunto discreto de números de máquina $\mathbb{F}$ usando una mantisa de $t$ dígitos en base $\beta$, incurriendo en una perturbación relativa acotada por la unidad de redondeo $\mu$ (o épsilon de máquina $\epsilon_{\text{mach}}$) en cada operación elemental.

Para ilustrar cómo coexisten las cuatro fuentes en un mismo problema, basta calcular el volumen $V = \frac{4}{3}\pi r^3$ o el área superficial $A = 4\pi r^2$ de la Tierra. Asumir que el planeta es una esfera introduce un error de modelado; emplear $r \approx 6370\text{ km}$ incorpora errores de medición empírica y cálculos geodésicos previos; reemplazar $\pi$ por una expansión finita como $3.14159$ introduce error de truncamiento; y ejecutar las multiplicaciones en los registros del procesador añade errores de redondeo.

# 3. Métricas de Error, Precisión y Cifras Significativas

Una vez identificadas las fuentes de aproximación, surge la necesidad de cuantificar su magnitud. Medir únicamente la diferencia bruta entre el valor calculado y el valor verdadero resulta insuficiente cuando se comparan fenómenos de escalas dispares, pues una misma desviación física puede ser despreciable en astronomía y catastrófica en física atómica.

> [!QUOTE] **Definición 2:** Error Absoluto y Error Relativo
> 
> Sea $x \in \mathbb{R}$ el valor verdadero de una cantidad y sea $\hat{x} \in \mathbb{R}$ una aproximación de $x$. Se definen:
> 
> 1. El **error absoluto** como la magnitud de la discrepancia directa:
> 
> $$E_{\text{abs}} = \vert{}\hat{x} - x\vert{}$$
> 
> 1. El **error relativo** como la razón entre el error absoluto y la magnitud del valor verdadero, siempre que $x \neq 0$:
> 
> $$E_{\text{rel}} = \frac{\vert{}\hat{x} - x\vert{}}{\vert{}x\vert{}} \quad (x \neq 0)$$
> 
> Multiplicando $E_{\text{rel}}$ por $100$ se obtiene el **error porcentual**. De manera equivalente, la relación entre el valor aproximado y el verdadero se expresa como $\hat{x} = x(1 + \delta)$, donde $\vert{}\delta\vert{} = E_{\text{rel}}$.

El error absoluto mide «cuántas unidades me equivoqué» en las mismas unidades físicas de la magnitud estudiada, mientras que el error relativo mide «qué fracción del tamaño total representa mi equivocación». En la práctica casi nunca conocemos el valor verdadero $x$, por lo que se trabaja con cotas superiores del error o se normaliza el error relativo respecto al valor aproximado $\vert{}\hat{x}\vert{}$.

## 3.1. Regímenes de Validez y Falla de Cada Métrica

Ninguna de las dos métricas es universalmente superior; cada una falla en un régimen específico de escala:

- **¿Cuándo falla el error absoluto?:** Pierde capacidad diagnóstica en magnitudes muy grandes o muy pequeñas. Si $x = 10^{-9}$ y $\hat{x} = 2 \times 10^{-9}$, el error absoluto es $10^{-9}$ (aparentemente minúsculo), pero el error relativo es $1$ ($100\%$), indicando que la aproximación no contiene ningún dígito correcto.

- **¿Cuándo falla el error relativo?:** Se indefine matemáticamente cuando $x = 0$ y pierde significado práctico cuando $x$ está muy próximo a cero (por ejemplo, al aproximar la raíz de una función donde $f(x^*) = 0$). Cuando una cantidad sufre underflow y la máquina la aproxima por $\hat{x} = 0$, el error relativo es $\frac{\vert{}0 - x\vert{}}{\vert{}x\vert{}} = 1$ ($100\%$) sin importar cuán pequeño sea $\vert{}x\vert{}$, por lo que cerca del cero se debe recurrir al error absoluto o a métricas híbridas.

## 3.2. Precisión frente a Exactitud y Dígitos Correctos

Es común confundir los términos «precisión» y «exactitud», pero en Cálculo Científico designan propiedades ortogonales. La precisión refiere al número de dígitos con los que se expresa o almacena una cantidad, mientras que la exactitud refiere al número de dígitos significativos correctos que esa aproximación comparte con el valor verdadero. Por ejemplo, el número $3.252603764690804$ posee una alta precisión de $16$ cifras decimales, pero es sumamente inexacto como aproximación de $\pi \approx 3.141592653589793$, pues solo acierta el primer dígito.

> [!QUOTE] **Definición 3:**  Dígitos Significativos y Dígitos Correctos
> Los **dígitos significativos** de un número son todos los dígitos hacia la derecha empezando con el primer dígito distinto de cero. Por otro lado se dice que una aproximación $\hat{x}$ posee $p$ **dígitos correctos (o exactos)** respecto al valor verdadero $x$ en base $\beta$ si $p$ es el entero no negativo más grande tal que:
> 
> $$\vert{}\hat{x} - x\vert{} \le \frac{1}{2} \beta^{1 - p}$$
> 
> En aritmética decimal ($\beta = 10$), una aproximación con un error relativo de orden $E_{\text{rel}} \approx 10^{-p}$ posee aproximadamente $p$ dígitos decimales significativos correctos.

Los dígitos significativos cuentan cuánta información no nula exhibe el número escrito (por ejemplo, $0.0231$ tiene $3$ dígitos significativos porque los ceros a la izquierda solo fijan la posición de la coma), mientras que los dígitos correctos miden cuántas de esas cifras son verdaderamente fiables antes de que aparezca el ruido del error. Así, $\hat{x} = 0.823$ aproxima a $x = 0.827$ con $p = 2$ dígitos decimales correctos, ya que $\vert{}0.823 - 0.827\vert{} = 0.004 \le \frac{1}{2} \times 10^{1-2} = 0.005$. En cambio, $\hat{x} = 0.11$ tiene $p = 0$ dígitos correctos respecto a $x = 0.17$, pues $\vert{}0.11 - 0.17\vert{} = 0.06 > 0.05$.

| Métrica / Concepto          | Expresión Matemática                                                 | Qué Cuantifica                                                                  | Limitación Crítica                                                        |
| --------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| **Error Relativo**          | $E_{\text{rel}} = \frac{\vert{}\hat{x} - x\vert{}}{\vert{}x\vert{}}$ | Proporción de error respecto al tamaño real ($E_{\text{rel}} \approx 10^{-p}$). | Indefinido si $x = 0$ y distorsionado cuando $x \approx 0$.               |
| **Dígitos Correctos ($p$)** | $\vert{}\hat{x} - x\vert{} \le \frac{1}{2}\beta^{1-p}$               | Número de cifras líderes fiables libres de error de aproximación.               | Requiere conocer la base $\beta$ y acotar la magnitud absoluta del error. |

# 4. Análisis de la Estabilidad y Condicionamiento

Cuando un algoritmo ejecuta millones de operaciones en punto flotante, intentar rastrear cómo se acumula el error en cada paso individual hasta llegar al resultado final resulta inviable y produce cotas tan pesimistas que carecen de utilidad práctica. En la década de 1960, el matemático británico James H. Wilkinson resolvió este cuello de botella invirtiendo la dirección del análisis: en lugar de preguntar cuán lejos está la respuesta calculada de la solución exacta, propuso averiguar qué tan cercano es el problema que la máquina resolvió exactamente respecto al problema original.

## 4.1. Error Hacia Adelante vs. Error Hacia Atrás

> [!QUOTE] **Definición 4:** Error Hacia Adelante y Error Hacia Atrás
> 
> Sea $y = f(x)$ el problema matemático exacto y sea $\hat{y} = \hat{f}(x)$ el resultado devuelto por un algoritmo numérico para el dato de entrada $x$:
> 
> 1. El **error hacia adelante** es la discrepancia entre la salida calculada y la salida exacta en el espacio de llegada:
> 
> $$\Delta y = \hat{y} - y = \hat{f}(x) - f(x)$$
> 
> 1. El **error hacia atrás** es la perturbación $\Delta x = \hat{x} - x$ en el espacio de partida tal que la salida calculada $\hat{y}$ coincide con la **solución exacta** del problema original evaluado en el dato perturbado $\hat{x}$:
> 
> $$f(\hat{x}) = \hat{y} \iff f(x + \Delta x) = \hat{f}(x)$$

El operador exacto $f$ proyecta el punto $x$ del dominio sobre el punto $y = f(x)$ del codominio, mientras que el algoritmo $\hat{f}$ desvía ese mismo punto $x$ hacia $\hat{y} = \hat{f}(x)$. La distancia vertical $\vert{}\hat{y} - y\vert{}$ en el eje de salida mide el error hacia adelante. El análisis hacia atrás proyecta $\hat{y}$ de regreso al dominio mediante la relación inversa para localizar el punto $\hat{x}$ que produce exactamente $\hat{y}$ bajo la función exacta $f$; la distancia horizontal $\vert{}\hat{x} - x\vert{}$ en el eje de entrada mide el error hacia atrás.

![[CALCULO 1-1 Teoría de Errores y Estabilidad Numérica - Esquema de Error Hacia Adelante y Atrás.webp]]

El análisis hacia atrás cambia la pregunta de «¿cuánto se equivocó mi respuesta?» por «¿de qué problema ligeramente modificado hemos encontrado la respuesta exacta?». Si los datos de entrada reales ya contienen una incertidumbre experimental del $1\%$ y nuestro algoritmo entrega la respuesta exacta de un problema cuyos datos difieren en apenas $10^{-14}\%$ de los originales, la respuesta calculada es indistinguible de la verdad física y no puede reprochársele nada al algoritmo.

## 4.2. Estabilidad Numérica y Estabilidad en Sentido Inverso

El concepto de error hacia atrás proporciona el criterio para juzgar la calidad de un algoritmo, independientemente de cuán difícil sea el problema que intenta resolver.

> [!QUOTE] **Definición 5:** Estabilidad en Sentido Inverso (Estabilidad en Retroceso)
> 
> Un algoritmo numérico $\hat{f}$ es **estable en sentido inverso** (o **estable en retroceso**) si, para todo dato de entrada $x$ en su dominio, produce una salida $\hat{y} = \hat{f}(x)$ que coincide con la solución exacta $f(\hat{x})$ de un problema ligeramente perturbado $\hat{x} = x + \Delta x$, donde la magnitud relativa de la perturbación satisface:
> 
> $$\frac{\lVert \Delta x \rVert}{\lVert x \rVert} = O(\epsilon_{\text{mach}})$$
> 
> es decir, es comparable a la unidad de redondeo de la máquina.

Cuando se afirma que un algoritmo es numéricamente estable, se hace referencia precisamente a la estabilidad en sentido inverso. Un algoritmo estable no amplifica los errores internos generados durante su ejecución más allá del efecto que tendría una perturbación diminuta (del orden de la precisión de máquina) en los datos originales. Por el contrario, un algoritmo inestable toma pequeños errores de redondeo intermedios y los magnifica paso a paso hasta corromper la solución incluso cuando el problema original es sencillo.

Por ejemplo, en una cocina industrial donde se siguen diez pasos para preparar una mezcla, un procedimiento estable es aquel en el que un ligero error de $1\text{ g}$ al pesar la harina en el paso inicial no altera la textura final del producto; un procedimiento inestable sería aquel donde esa variación de $1\text{ g}$ desencadena una reacción en cadena que arruina toda la cocción. En aritmética de punto flotante IEEE 754, las operaciones elementales $+, -, \times, /$ son estables en sentido inverso, pues $\text{fl}(x + y) = (x + y)(1 + \delta) = x(1 + \delta) + y(1 + \delta)$ equivale a sumar exactamente operandos perturbados en a lo sumo $\epsilon_{\text{mach}}$.

## 4.3. Sensibilidad Intrínseca y Número de Condición

Incluso si empleamos un algoritmo perfectamente estable en sentido inverso, la salida $\hat{y} = f(\hat{x})$ puede terminar muy lejos de la solución verdadera $y = f(x)$ si la función $f$ es hipersensible a cambios en su argumento. Esta propiedad pertenece exclusivamente al problema matemático y recibe el nombre de condicionamiento.

> [!QUOTE] **Definición 6:** Condicionamiento de un Problema y Análisis de Perturbación
> 
> En el **análisis de perturbación**, un problema matemático $y = f(x)$ se denomina **mal condicionado** si una perturbación relativa pequeña en los datos de entrada $x$ produce un cambio relativo grande en la solución $y$, con total independencia del algoritmo empleado para resolverlo. En caso contrario (cuando cambios relativos pequeños en los datos producen cambios relativos comparables en la solución), el problema se denomina **bien condicionado**.

### 4.3.1. Derivación del Número de Condición Relativo y Absoluto

Para cuantificar la sensibilidad de un problema $y = f(x)$ donde $f$ es diferenciable en un entorno de $x \neq 0$ con $f(x) \neq 0$, evaluamos el cociente entre el cambio relativo en la salida y el cambio relativo en la entrada ante una perturbación $\Delta x$.

1. Expresamos el cambio relativo en la salida como $\frac{|f(x + \Delta x) - f(x)|}{|f(x)|}$ y el cambio relativo en la entrada como $\frac{|\Delta x|}{|x|}$.

2. Dividiendo ambas magnitudes relativas y tomando el límite cuando $\Delta x \to 0$, obtenemos el número de condición relativo $\kappa(x)$:

$$\kappa(x) = \lim_{\Delta x \to 0} \frac{|f(x + \Delta x) - f(x)| / |f(x)|}{|\Delta x| / |x|} = \lim_{\Delta x \to 0} \left( \frac{|x|}{|f(x)|} \cdot \frac{|f(x + \Delta x) - f(x)|}{|\Delta x|} \right)$$

3. Reconociendo el límite del cociente incremental como $|f'(x)|$, llegamos a la fórmula cerrada:

$$\kappa(x) = \frac{|x \cdot f'(x)|}{|f(x)|}$$

Cuando $x = 0$ o $f(x) = 0$ (como ocurre al evaluar una función cerca de una raíz $x^*$), el número de condición relativo se indefine y se emplea el número de condición absoluto $\kappa_{\text{abs}}(x) = \lim_{\Delta x \to 0} \frac{|\Delta y|}{|\Delta x|} = |f'(x)|$. Para el problema inverso de hallar la raíz $x^*$ tal que $f(x^*) = 0$, el número de condición absoluto resulta ser $\kappa_{\text{abs}} = \frac{1}{|f'(x^*)|}$ siempre que $f'(x^*) \neq 0$.

En el ámbito multidimensional de los sistemas de ecuaciones lineales $Ax = b$ (donde $A \in \mathbb{R}^{n \times n}$ es no singular), el papel de $\kappa(x)$ lo desempeña el número de condición matricial $\text{Cond}(A) = \|A\| \|A^{-1}\| \ge 1$. Geométricamente, en $\mathbb{R}^2$, resolver $Ax = b$ equivale a hallar la intersección de dos rectas. Si las rectas son casi perpendiculares ($\text{Cond}(A) \approx 1$), mover ligeramente una de ellas desplaza muy poco el cruce (problema bien condicionado). Si las rectas son casi paralelas ($\text{Cond}(A) \gg 1$), una inclinación imperceptible en una recta desplaza el punto de intersección a una distancia enorme (problema mal condicionado).

Una analogía cotidiana inmediata del mal condicionamiento es el mezclador de agua caliente de una ducha antigua: cuando la válvula está mal condicionada, girar la perilla apenas un milímetro hace que el agua pase de helada a hirviendo. El efecto en la salida es desproporcionado respecto a la causa en la entrada.

### 4.3.2. La Ley Fundamental de Exactitud Numérica

Combinando la definición del número de condición relativo con la relación entre error directo y error inverso ($\Delta y = \hat{y} - y = f(\hat{x}) - f(x)$), se obtiene la ecuación maestra que gobierna la confiabilidad de todo cálculo científico:

> [!QUOTE] **Teorema 1:** Regla General de Exactitud en Cálculo Científico
> 
> Para cualquier problema numérico suficientemente suave con número de condición relativo $\kappa(x)$ resuelto mediante un algoritmo con error relativo hacia atrás $E_{\text{rel, bwd}} = \frac{|\hat{x} - x|}{|x|}$:
> 
> $$E_{\text{rel, fwd}} \approx \kappa(x) \times E_{\text{rel, bwd}}$$
> 
> En aritmética de punto flotante de base $10$, si el algoritmo es estable en sentido inverso ($E_{\text{rel, bwd}} \approx \epsilon_{\text{mach}}$), la solución calculada pierde aproximadamente $\log_{10}(\kappa(x))$ dígitos decimales significativos respecto a la precisión de trabajo.

Esta relación demuestra por qué la estabilidad por sí sola no basta para garantizar resultados exactos. Si aplicamos un algoritmo estable ($E_{\text{rel, bwd}} \approx 10^{-16}$) a un problema bien condicionado ($\kappa \approx 1$), obtenemos una respuesta exacta ($E_{\text{rel, fwd}} \approx 10^{-16}$). En cambio, si aplicamos el mismo algoritmo estable a un problema severamente mal condicionado ($\kappa \approx 10^{14}$), el error relativo hacia adelante ascenderá a $10^{14} \times 10^{-16} = 10^{-2}$, destruyendo $14$ de los $16$ dígitos disponibles debido a la amplificación intrínseca del problema.

### 4.3.3. Vector Residuo, Invariancia del Condicionamiento y Preguntas Clave de Examen

Al resolver un sistema de ecuaciones lineales $Ax = b$ (con $A \in \mathbb{R}^{n \times n}$ no singular y $b \neq 0$) mediante un algoritmo numérico, suele disponerse únicamente de una solución aproximada $\hat{x}$ y de su **vector residuo** $r = b - A\hat{x}$. Evaluar la calidad de $\hat{x}$ observando únicamente cuán pequeño es $\lVert r \rVert$ constituye una trampa frecuente cuando la matriz del sistema es sensible.

> [!QUOTE] **Teorema 2:** Cota de Error Relativo mediante el Residuo y Distancia a la Singularidad
> 
> Sea $A \in \mathbb{R}^{n \times n}$ una matriz no singular con número de condición $\kappa(A) = \lVert A \rVert \lVert A^{-1} \rVert \ge 1$ respecto a una norma matricial inducida, y sea $\hat{x}$ una aproximación a la solución exacta de $Ax = b$ ($b \neq 0$) con residuo $r = b - A\hat{x}$. Entonces el error relativo directo satisface:
> 
> $$\frac{\lVert x - \hat{x} \rVert}{\lVert x \rVert} \le \kappa(A)\frac{\lVert r \rVert}{\lVert b \rVert}$$
> 
> Asimismo, $\kappa(A)$ es invariante ante escalamiento ($\kappa(cA) = \kappa(A)$ para todo $c \neq 0$) y su recíproco mide la distancia relativa de $A$ al conjunto $\mathcal{S}$ de matrices singulares:
> 
> $$\min_{B \in \mathcal{S}} \frac{\lVert A - B \rVert}{\lVert A \rVert} = \frac{1}{\kappa(A)}$$

El residuo $r$ mide qué tan bien $\hat{x}$ satisface las ecuaciones originales al sustituirlo en ellas, pero el factor $\kappa(A)$ actúa como un amplificador que traduce ese desajuste en la distancia real entre $\hat{x}$ y la solución verdadera $x$. Si imaginamos dos carreteras rectas casi paralelas dibujadas en un mapa, un punto ubicado a varios kilómetros del cruce real sigue estando a apenas unos milímetros de ambas líneas; de manera idéntica, cuando $\kappa(A) \gg 1$, una solución muy alejada de la verdadera produce un residuo engañosamente pequeño.

Esta relación permite responder directamente tres preguntas conceptuales recurrentes en evaluaciones de Cálculo Científico:

- **¿Un vector residuo pequeño $r = b - A\hat{x}$ garantiza que $\hat{x}$ esté cerca de la solución exacta $x$?** **No.** Si la matriz está mal condicionada (por ejemplo, $\kappa(A) \approx 10^{10}$), un residuo relativo aparentemente diminuto de orden $\frac{\lVert r \rVert}{\lVert b \rVert} \approx 10^{-10}$ permite un error relativo en la solución de hasta $10^{10} \times 10^{-10} = 1$ ($100\%$ de error). Solo cuando $\kappa(A) \approx 1$ un residuo pequeño garantiza una solución exacta.

- **¿Aumentar la precisión de la máquina (pasar de `float32` a `float64`) mejora el condicionamiento del problema?** **No.** Incrementar el número de bits reduce la unidad de redondeo de la máquina (de $\approx 5.96 \times 10^{-8}$ a $\approx 1.11 \times 10^{-16}$), lo que disminuye el error relativo hacia atrás de un algoritmo estable y permite conservar más cifras finales. Sin embargo, $\kappa$ es una propiedad geométrica intrínseca del problema matemático y permanece idéntico sin importar la precisión del hardware.

- **¿Basta con utilizar un algoritmo estable en retroceso para obtener una respuesta confiable?** **No.** Un algoritmo estable garantiza únicamente que el error hacia atrás sea del orden de la precisión de máquina, pero la exactitud final depende del producto $\kappa(x) \times E_{\text{rel, bwd}}$. Si el problema está severamente mal condicionado, incluso el mejor algoritmo posible sufrirá pérdida de dígitos significativos.

| Dimensión de Análisis | Condicionamiento del Problema | Estabilidad del Algoritmo |
| --- | --- | --- |
| **Objeto evaluado** | El problema matemático $f(x)$ en sí mismo. | El procedimiento numérico $\hat{f}(x)$ elegido para resolverlo. |
| **Fuente de perturbación** | Perturbaciones en los datos de entrada ($\Delta x$). | Errores de redondeo y truncamiento internos durante la ejecución. |
| **Independencia** | Independiente del algoritmo y de la precisión de máquina. | Depende de la secuencia de operaciones algebraicas del algoritmo. |
| **Criterio de calidad** | *Bien condicionado* ($\kappa \approx 1$) vs. *Mal condicionado* ($\kappa \gg 1$). | *Estable* (error inverso pequeño) vs. *Inestable* (amplifica errores). |

# 5. Tensión entre Truncamiento y Redondeo

En el diseño de algoritmos rara vez es posible minimizar simultáneamente todas las fuentes de error. El caso más común de esta tensión ocurre en la diferenciación numérica, donde se aproxima la primera derivada de una función suave $f: \mathbb{R} \to \mathbb{R}$ en un punto $x_0$ mediante el cociente incremental hacia adelante con paso $h > 0$:

$$f'(x_0) \approx D_+(h) = \frac{f(x_0 + h) - f(x_0)}{h}$$

Dado que la derivada analítica se define como el límite cuando $h \to 0$, parecería que elegir un paso $h$ tan pequeño como permita el computador debería producir la aproximación más exacta posible. Sin embargo, al ejecutar esta fórmula en aritmética de punto flotante aparece un conflicto directo entre el error de truncamiento y el error de redondeo.

Para cuantificar el compromiso de diseño, suponemos que $f \in C^2$ en un entorno de $x_0$ con $|f''(t)| \le M$ y que cada evaluación de la función en punto flotante comete un error acotado por $\epsilon$ (donde $\epsilon \approx \epsilon_{\text{mach}} |f(x_0)|$ o $\epsilon = \mu$ cuando $|f(x_0)| \approx 1$):

**1. Cota del error de truncamiento:** 

Desarrollando $f(x_0 + h)$ mediante el Teorema de Taylor alrededor de $x_0$ hasta segundo orden:

$$f(x_0 + h) = f(x_0) + f'(x_0)h + \frac{f''(\xi)}{2}h^2, \qquad \xi \in (x_0, x_0 + h)$$

Despejando $f'(x_0)$, identificamos el residuo de truncamiento exacto:

$$\left| \frac{f(x_0 + h) - f(x_0)}{h} - f'(x_0) \right| = \frac{|f''(\xi)|}{2}h \le \frac{M}{2}h$$

Este término decrece linealmente con $h$: cuanto menor sea el paso $h$, menor será el error geométrico de sustituir la tangente por una secante.

**2. Cota del error de redondeo:**
   
En la máquina no evaluamos $f(x_0 + h)$ ni $f(x_0)$ con exactitud, sino valores perturbados $\hat{f}(x_0 + h) = f(x_0 + h) + e_1$ y $\hat{f}(x_0) = f(x_0) + e_2$ con $|e_1|, |e_2| \le \epsilon$. Al restar dos cantidades casi iguales cuando $h \ll 1$, los dígitos significativos principales se anulan (cancelación catastrófica) y el error residual se divide por el factor pequeño $h$:

$$\left| \frac{\hat{f}(x_0 + h) - \hat{f}(x_0)}{h} - \frac{f(x_0 + h) - f(x_0)}{h} \right| = \frac{|e_1 - e_2|}{h} \le \frac{2\epsilon}{h}$$

Este término crece inversamente con $h$: al hacer $h \to 0$, el error de redondeo explota hacia infinito.

**3. Minimización de la cota del error total:**

Sumando ambas contribuciones, el error computacional total queda acotado por la función $\Phi(h)$:

$$E_{\text{total}}(h) \le \Phi(h) = \frac{M}{2}h + \frac{2\epsilon}{h}$$

Para hallar el paso óptimo $h^*$ que minimiza $\Phi(h)$, derivamos respecto a $h$ e igualamos a cero:

$$\Phi'(h) = \frac{M}{2} - \frac{2\epsilon}{h^2} = 0 \implies (h^*)^2 = \frac{4\epsilon}{M} \implies h^* = 2\sqrt{\frac{\epsilon}{M}}$$

Dado que $\Phi''(h^*) = \frac{4\epsilon}{(h^*)^3} > 0$, el punto crítico es un mínimo global estricto. Cuando $M \approx 1$ y $\epsilon \approx \epsilon_{\text{mach}}$, el paso óptimo escala como $h^* \approx \sqrt{\epsilon_{\text{mach}}}$, equilibrando ambos errores y alcanzando una exactitud máxima de orden $O(\sqrt{\epsilon_{\text{mach}}})$ (la mitad de los dígitos significativos disponibles en la máquina).

![[CALCULO 1-1 Teoría de Errores y Estabilidad Numérica - Error de Diferenciación Numérica.webp]]

# 6. Ejercicios Prácticos Resueltos

## 6.1. Condicionamiento Funcional y Pérdida de Dígitos Significativos

> [!EXAMPLE] **Ejemplo 1:** Condicionamiento Funcional y Pérdida de Dígitos Significativos
> 
> Calcule analíticamente el número de condición relativo $\kappa(x)$ de la función $f(x) = \ln(x)$ en vecindades de $x = 1$ (contrastándolo con el problema inverso de hallar la raíz $\ln(x^*) = 0$) y de la operación de sustracción $g(x_1, x_2) = x_1 - x_2$ cuando $x_1 \approx x_2$. Determine cuántos dígitos decimales significativos se pierden ante perturbaciones relativas de entrada de orden $\varepsilon_{\text{in}} = 10^{-8}$ cuando $|x - 1| = 10^{-6}$ o $|x_1 - x_2| = 10^{-6}$ con $x_1, x_2 \approx 1$.

El objetivo de este ejercicio es demostrar cómo operaciones aparentemente elementales pueden volverse severamente mal condicionadas en regiones específicas de su dominio, sin que exista defecto alguno en el algoritmo utilizado. Analizaremos la sensibilidad intrínseca de ambas funciones y aplicaremos la regla fundamental de exactitud para cuantificar la destrucción de cifras significativas en datos experimentales de alta precisión.

**1. Cálculo del número de condición relativo de $f(x) = \ln(x)$ cerca de $x = 1$:**

Aplicamos la definición del número de condición relativo utilizando $f'(x) = \frac{1}{x}$ para $x > 0$ y $x \neq 1$:

$$\kappa_{\ln}(x) = \frac{|x \cdot f'(x)|}{|f(x)|} = \frac{\left|x \cdot \frac{1}{x}\right|}{|\ln(x)|} = \frac{1}{|\ln(x)|}$$

Al acercarnos a $x = 1$, hacemos $x = 1 + \delta$ con $|\delta| \ll 1$ y sustituimos el desarrollo de Taylor $\ln(1 + \delta) = \delta - \frac{\delta^2}{2} + O(\delta^3) \approx \delta$:

$$\kappa_{\ln}(1 + \delta) \approx \frac{1}{|\delta|}$$

Cuando $x \to 1$, $\kappa_{\ln}(x) \to +\infty$, lo que demuestra que evaluar relativamente $\ln(x)$ cerca de $x = 1$ es un problema mal condicionado porque el denominador funcional $\ln(1) = 0$ amplifica cualquier perturbación relativa en $x$. Por el contrario, para el problema inverso de encontrar la raíz $x^* = 1$ donde $\ln(x^*) = 0$, el número de condición absoluto es $\kappa_{\text{abs}} = \frac{1}{|f'(1)|} = \frac{1}{1} = 1$, indicando que hallar la raíz es un problema perfectamente bien condicionado.

**2. Cálculo del número de condición relativo de la resta $g(x_1, x_2) = x_1 - x_2$:**

Consideremos perturbaciones relativas $\delta_1 = \frac{\Delta x_1}{x_1}$ y $\delta_2 = \frac{\Delta x_2}{x_2}$ en los operandos con $|\delta_1|, |\delta_2| \le \varepsilon_{\text{in}}$ y $x_1 \neq x_2$. Acotamos el error relativo en la salida $y = x_1 - x_2$ mediante la desigualdad triangular:

$$\frac{|\Delta y|}{|y|} = \frac{|(x_1 + \Delta x_1) - (x_2 + \Delta x_2) - (x_1 - x_2)|}{|x_1 - x_2|} = \frac{|x_1 \delta_1 - x_2 \delta_2|}{|x_1 - x_2|} \le \frac{|x_1| + |x_2|}{|x_1 - x_2|} \max(|\delta_1|, |\delta_2|)$$

De esta cota óptima identificamos el número de condición relativo de la sustracción escalar:

$$\kappa_{\text{resta}}(x_1, x_2) = \frac{|x_1| + |x_2|}{|x_1 - x_2|}$$

Cuando $x_1 \approx x_2$ con igual signo, el denominador $|x_1 - x_2|$ tiende a cero mientras el numerador permanece cercano a $2|x_1|$, provocando que $\kappa_{\text{resta}}(x_1, x_2) \gg 1$ (fenómeno de cancelación catastrófica).

**3. Cuantificación de la pérdida de dígitos significativos ante $\varepsilon_{\text{in}} = 10^{-8}$:**

Para $x = 1 + 10^{-6}$ en $f(x) = \ln(x)$ (o equivalentemente $x_1 = 1 + 10^{-6}$ y $x_2 = 1$ en la resta, donde $\kappa_{\text{resta}} = \frac{2 + 10^{-6}}{10^{-6}} \approx 2 \times 10^6$), el orden del número de condición es $\kappa \approx 10^6$. Aplicando la regla general de exactitud:

$$E_{\text{rel, fwd}} \approx \kappa \times \varepsilon_{\text{in}} \approx 10^6 \times 10^{-8} = 10^{-2}$$

El número de dígitos decimales significativos destruidos es:

$$\Delta p \approx \log_{10}(\kappa) \approx \log_{10}(10^6) = 6 \text{ dígitos perdidos}$$

En consecuencia, aunque los datos iniciales posean $8$ dígitos significativos confiables, el resultado final conserva únicamente $8 - 6 = 2$ dígitos significativos correctos. Si la proximidad alcanza $|x - 1| \le 10^{-8}$, entonces $\kappa \ge 10^8$ y se pierde el $100\%$ de la información significativa.

## 6.2. Equilibrio entre Truncamiento y Redondeo en Derivación Numérica

> [!EXAMPLE] **Ejemplo 2:** Equilibrio entre Truncamiento y Redondeo en Derivación Numérica
> Trace teórica y numéricamente las cotas de error de truncamiento, error de redondeo y error total al aproximar $f'(x_0)$ mediante la fórmula de diferencias hacia adelante $D_+(h) = \frac{f(x_0 + h) - f(x_0)}{h}$ para $f(x) = e^x$ en $x_0 = 0$ utilizando aritmética IEEE 754 de doble precisión ($\mu = 2^{-53} \approx 1.11 \times 10^{-16}$), evaluando los pasos $h \in \{10^{-1}, 10^{-4}, 10^{-8}, 10^{-15}\}$. Demuestre analíticamente el paso óptimo $h^* \approx \sqrt{\epsilon_{\text{mach}}}$ donde ambas contribuciones se equilibran.

En este caso de estudio contrastamos el comportamiento asintótico opuesto del error de discretización y del error por precisión finita. Al evaluar la cota teórica $E_{\text{cota}}(h) = \frac{M}{2}h + \frac{2\mu}{h}$ sobre cuatro órdenes de magnitud distintos del paso $h$, visualizamos por qué reducir $h$ indiscriminadamente degrada la exactitud en lugar de mejorarla.

 **1. Determinación de los parámetros del modelo de error:**

Para $f(x) = e^x$ en $x_0 = 0$, el valor exacto de la derivada es $f'(0) = e^0 = 1$, y la segunda derivada satisface $f''(x) = e^x \approx 1$ en vecindades cercanas a cero, por lo que fijamos $M = 1$. En doble precisión IEEE 754 con redondeo al más cercano, la unidad de redondeo es $\mu = \frac{1}{2} \cdot 2^{1-53} = 2^{-53} \approx 1.11 \times 10^{-16}$, de modo que el término de cota de truncamiento es $E_{\text{trunc}}(h) = 0.5\,h$ y el término de cota de redondeo es $E_{\text{red}}(h) = \frac{2\mu}{h} \approx \frac{2.22 \times 10^{-16}}{h}$.

**2. Traza analítica para los valores de paso $h$ solicitados:**

Evaluamos ambas cotas y su suma para cada paso:

- **Para $h = 10^{-1}$:** El error de truncamiento es $0.5 \times 10^{-1} = 5.00 \times 10^{-2}$ y el de redondeo es $2.22 \times 10^{-15}$. El error total acotado es $5.00 \times 10^{-2}$, dominado íntegramente por la discretización gruesa (apenas $1$ dígito decimal correcto).

- **Para $h = 10^{-4}$:** El error de truncamiento desciende a $0.5 \times 10^{-4} = 5.00 \times 10^{-5}$ y el de redondeo sube a $2.22 \times 10^{-12}$. El error total acotado es $5.00 \times 10^{-5}$, aún gobernado por el truncamiento (alrededor de $4$ dígitos correctos).

- **Para $h = 10^{-8}$:** El error de truncamiento cae a $0.5 \times 10^{-8} = 5.00 \times 10^{-9}$, mientras que el error de redondeo asciende al mismo orden: $2.22 \times 10^{-8}$. El error total acotado alcanza su mínimo de $2.72 \times 10^{-8}$, preservando cerca de $8$ dígitos decimales significativos exactos.

- **Para $h = 10^{-15}$:** El error de truncamiento es despreciable ($5.00 \times 10^{-16}$), pero la cancelación en $e^{10^{-15}} - 1$ dividida por $10^{-15}$ dispara la cota de redondeo hasta $\frac{2.22 \times 10^{-16}}{10^{-15}} = 2.22 \times 10^{-1}$ ($22.2\%$ de error relativo), destruyendo casi toda la exactitud del cálculo.

**3. Demostración analítica del punto de equilibrio $h^*$:**

Buscamos el valor $h > 0$ donde ambas fuentes de error se compensan minimizando $\Phi(h) = \frac{M}{2}h + \frac{2\mu}{h}$. Igualando la primera derivada de $\Phi(h)$ a cero:

$$\frac{d\Phi}{dh} = \frac{M}{2} - \frac{2\mu}{h^2} = 0 \iff \frac{M}{2}h = \frac{2\mu}{h}$$

Observamos que en el mínimo ambas contribuciones son exactamente iguales entre sí ($E_{\text{trunc}}(h^*) = E_{\text{red}}(h^*)$). Despejando $h^*$:

$$(h^*)^2 = \frac{4\mu}{M} \implies h^* = 2\sqrt{\frac{\mu}{M}}$$

Para constantes suaves de orden unitario ($M \approx 1$) y identificando $\mu$ con la precisión de máquina $\epsilon_{\text{mach}}$, concluimos que $h^* \approx \sqrt{\epsilon_{\text{mach}}}$. En doble precisión ($\epsilon_{\text{mach}} \approx 1.11 \times 10^{-16}$), esto predice $h^* \approx 1.05 \times 10^{-8}$, confirmando los resultados obtenidos en la traza anterior.

| Paso $h$   | Cota Truncamiento ($\frac{M}{2}h$) | Cota Redondeo ($\frac{2\mu}{h}$) | Cota Error Total      | Régimen Dominante                                                   |
| ---------- | ---------------------------------- | -------------------------------- | --------------------- | ------------------------------------------------------------------- |
| $10^{-1}$  | $5.00 \times 10^{-2}$              | $2.22 \times 10^{-15}$           | $5.00 \times 10^{-2}$ | Truncamiento (paso excesivamente grande)                            |
| $10^{-4}$  | $5.00 \times 10^{-5}$              | $2.22 \times 10^{-12}$           | $5.00 \times 10^{-5}$ | Truncamiento                                                        |
| $10^{-8}$  | $5.00 \times 10^{-9}$              | $2.22 \times 10^{-8}$            | $2.72 \times 10^{-8}$ | **Equilibrio óptimo** ($h^* \approx \sqrt{\epsilon_{\text{mach}}}$) |
| $10^{-15}$ | $5.00 \times 10^{-16}$             | $2.22 \times 10^{-1}$            | $2.22 \times 10^{-1}$ | Redondeo / Cancelación catastrófica                                 |

---

> [!RESOURCES] REFERENCIAS
> - **Burden, Hernández L., Faires, J. D.** *Análisis numérico* (10.ª ed.). Cengage Learning.
> - **De Boor, C.** *A Practical Guide to Splines*. Springer-Verlag.
> - **Hildebrand, F. B.** *Introduction to Numerical Analysis*. Dover Publications.
> - **Powell, M. J. D.** *Approximation Theory and Methods*. Cambridge University Press.
> - **Schultz, M. H.** *Spline Analysis*. Prentice-Hall.