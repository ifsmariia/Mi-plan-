# Mi plan: especificación para Claude Code

Versión 2 · diciembre de 2026

## Resumen

**Mi plan** es una app instalable para un celular Android que acompaña a una usuaria a bajar de peso de forma sostenible, sin dietas rígidas. Junta en un solo lugar:

- Pesas en el gimnasio, con foco en glúteo y pierna.
- Pilates, hipopresivos y automasaje linfático en casa.
- Caminatas y elíptica como cardio (por ahora no disfruta correr).
- Comida rica y antojos de volumen.
- Suplementos para la ansiedad por el dulce y la comida chatarra, y fibra para la saciedad.
- Un ayuno intermitente opcional y progresivo, de menos a más horas, con un tope seguro (ver Reglas del plan).

Su centro es la cocina: ella cuenta qué hay en la casa (al día, cada semana o cada quincena) y la app le dice qué puede preparar, con calorías y proteína. Además, crece con ella por fases cada 10 kg menos: ajusta la comida, la rutina y las recetas poco a poco, sin exagerar, para que el cambio se pueda mantener.

Lo que debe resolver:

- Saber qué cocinar con lo que hay en la casa, sin inventarse nada.
- Tener antojos dulces y salados de mucho volumen y pocas calorías, con productos de D1, Ara y supermercados (ver el catálogo en Recetario y datos).
- Llegar a su meta del día (al inicio, 2.100–2.500 kcal según si entrena o no) y a 110–130 g de proteína con porciones caseras aproximadas, sin pesar cada cosa.
- Saber cuánto comer los días que no entrena, y tener una forma suave de equilibrar un día en que comió de más, sin culpa ni castigos.
- Seguir su rutina de gym, pilates e hipopresivos, que va cambiando, y saber cuándo conviene cambiarla. Si se estanca, que la app haga las cuentas con su rutina de ese momento y le dé opciones de rutina o de comida.
- Ver su avance hacia sus dos metas de peso (una intermedia con fecha y una final para mantener siempre) con medidas y fotos, porque no tiene báscula a la mano, y que la app se actualice al llegar a cada meta.
- Manejar su presupuesto de comida del mes y saber cuándo se le acaban los suplementos.
- Tener una IA opcional dentro de la app (Gemini, en su nivel gratis) que le dé recetas con lo que hay, le busque recetas virales bajas en calorías y le calcule platos, sin mandarle sus datos personales.

Lo que **no** debe ser: una lista rígida de reglas, un contador de calorías que regaña, ni una app que pierda los datos. Tampoco debe costar nada: es 100 % gratis, sin anuncios ni suscripciones.

## Cómo debe verse y sentirse

Colorida, tierna y con antojo: debe sentirse como una app de recetas bonita, no como una hoja de cálculo de dieta.

- **Colores pastel:** rosa (su favorito), amarillo clarito y azul, con sus tonos pastel. Lilas, puntitos, adorable. Fondo claro y modo oscuro. El texto va oscuro sobre los fondos pastel para que se lea bien, pero no tan agresiva la transición, pueden ser colores pasteles más opacos y oscuros para que todo sea vea uniforme.
- **Mascotas dibujadas:** pollitos y perritos pug francés (sus "pibbles") en colores claritos. Saludan en Hoy, celebran los logros y acompañan las recetas. Todo dibujado en SVG propio: nada de fotos de stock ni personajes de otras marcas.
- **Letras redondeadas y burbujosas:** a ella le gustan las letras tipo burbuja (como Bubble, Blishfully y Margin) y Sant Joan Despí. Varias son gratis solo para uso personal y no se pueden subir al repositorio público, así que el código trae letras libres parecidas (por ejemplo Fredoka o Baloo 2 para títulos y Nunito o Quicksand para el texto), y en Ajustes ella puede cargar su propia letra desde el celular. Sant Joan Despí (la de la O en forma de corazón) queda linda en títulos y botones; para párrafos largos conviene una letra más fácil de leer, y para párrafos largos aplica una fuente así tierna y que parezca manuscrita pero fácil de leer y que no se vea tan delgadita. Busca fuentes bonitas.
- **Tarjetas grandes de receta** con ilustración propia y las calorías y la proteína a la vista como etiquetas.
- **Barra de navegación abajo** con 5 secciones: Hoy, Cocina, Antojos, Entreno y Progreso.
- **Sonidos tiernos:** un sonidito suave y crujiente (tipo burbuja o ASMR) al tocar botones y opciones, y una música de fondo tierna opcional, en el estilo de los juegos cozy como Animal Crossing. Con botón de silencio y control de volumen; la música arranca después del primer toque y nunca suena si ella la apagó.
- **Celebraciones:** animación corta al completar el día, una semana o una fase. Respeta la opción del celular de reducir movimiento.
- **Tono:** español colombiano, de tú, cálido y sin culpa. Ejemplos: "¡Eso! Ya llevas 95 g de proteína", "Un extra no daña nada: mañana sigues normal". Nunca "te pasaste", "fallaste" ni comparaciones.
- **Hecha para celular:** funciona desde 360 px de ancho, sin scroll de lado, botones de mínimo 44 px, letra de mínimo 14 px y contraste AA.
- **Dinámica y llena de opciones:** además del plan diario, un recetario de antojos para cualquier momento, con ingredientes que se pueden comprar con su presupuesto. Le encantan los postres lácteos (cheesecake, galletas, mousses, flanes), así que deben abundar.

## Pantallas y funciones

La app tiene 5 secciones en la barra de abajo. Lo más importante es **Cocina**: con lo que hay en la casa te dice qué puedes preparar, con calorías y proteína.

### 1. Hoy

- **¿Entrenas hoy?:** al abrir la app aparece lo que dice su semana (por ejemplo, "Hoy toca gym A") con tres botones: "Sí, voy", "Hoy en casa" y "Hoy descanso". Lo puede cambiar en cualquier momento, y en la noche marca si entrenó o no. Con eso la app ajusta sola la meta de calorías y el plan de comidas. Descansar por cansancio o por un evento cuenta como descanso, no como falla.
- **Plan del día** armado con lo que hay en la despensa: desayuno, almuerzo, comida de la noche, 2 algos y 1 antojo. Suma la meta del día (al inicio, 2.100, 2.300 o 2.500 kcal según si entrena y cuánto; ver Reglas del plan) y mínimo 110 g de proteína. Si ella está haciendo ayuno, acomoda las comidas dentro de su ventana.
- Botón **Cambiar** en cada comida: muestra opciones de calorías parecidas.
- Botón **Lo comí** para registrar, y **Comí otra cosa** con buscador rápido de alimentos y porciones caseras.
- **Preguntar calorías:** buscador para saber más o menos cuántas calorías tiene cualquier comida, incluidas las de la calle y de restaurante (empanada, buñuelo, arepa de chócolo, salchipapa, hamburguesa, pizza, perro caliente, bandeja paisa, helado…), con porción casera. Si algo no está, ella lo anota a mano y queda guardado. En la v1 funciona con la base de datos de la app, sin IA.
- Anillos de calorías y proteína del día. Si se pasa, un mensaje neutral, nunca un regaño.
- **Me pasé un poquito:** si el día termina más de 300 kcal por encima de la meta, la app ofrece, solo si ella quiere, sumar un poco de cardio en los días siguientes (ver Reglas del plan). Nunca regaña ni sugiere comer menos.
- **Entreno de hoy** según su semana (gym o casa), con sus notas y los videos que guardó.
- **Gasto aproximado del día:** cuántas calorías gasta más o menos con el entreno y las caminatas de hoy (ver Entrenamiento).
- Agua (8 vasos), pasos, reloj del ayuno (si lo usa) y suplementos con su horario.
- Botón grande **Tengo antojo**.

### 2. Cocina

- **Despensa:** catálogo de unos 250 ingredientes por categorías con íconos (proteínas, harinas y granos, verduras, frutas, lácteos, despensa, endulzantes, productos D1, productos Ara y supermercado). Se marca "hay" o "queda poco", con buscador y un modo rápido para marcar todo lo que trajeron del mercado.
- **Mis utensilios:** licuadora, air fryer, horno, microondas, sartenes, olla a presión y sandwichera con placa de waffles. Cada receta dice qué utensilio usa, y se puede filtrar por él.
- **¿Qué puedo hacer ya?:** recetas ordenadas por cuánto coinciden con la despensa y los utensilios. Si falta un solo ingrediente, lo dice y ofrece un reemplazo.
- **Recetas:** más de 150, con filtros (momento del día, dulce o salado, calorías máximas, proteína mínima, tiempo, utensilio y solo con lo que hay), favoritas, "no me gusta" y notas propias.
- **Ficha de receta:** porción, calorías, proteína, carbohidratos y grasa; ingredientes marcando cuáles hay; pasos; reemplazos; botón **Agregar a mi día**.
- **Guía de proteínas:** más de 25 opciones con porción casera, calorías, gramos de proteína, precio aproximado, dónde comprarlas y recetas que las usan. La proteína principal la compra la familia y a veces no alcanza, así que la guía ordena las opciones por **precio por cada 10 g de proteína** y la lista de compras prioriza completarla. Opciones baratas a destacar: huevo, atún y sardinas en lata, soya texturizada, lentejas, fríjoles y garbanzos, leche en polvo descremada, yogur griego, queso campesino, pollo (pechuga y pernil), hígado, cerdo magro y, como opción, proteína en polvo.
- **Compras y presupuesto:**
    - Su presupuesto de comida es de $130.000 al mes. El 15 pone $100.000 ($70.000 para frutas y verduras y $30.000 para lo demás), y en el resto del mes otros $30.000 para lo demás. "Lo demás" ($60.000 al mes) es para antojos, proteína extra y faltantes. El resto de la comida lo compra la familia.
    - Lista sugerida según sus favoritas, lo que falta en la despensa y lo que queda del presupuesto, por tienda (dos supermercados del barrio con nombre editable, D1, Ara y cadenas), con precios editables, casillas para ir marcando mientras compra e historial de meses.
    - Contador del mes, por ejemplo: "Te quedan $18.500 para antojos y proteína".
    - **Compra inicial (una sola vez):** lista aparte con lo que dura meses (endulzante, cocoa, gelatina sin sabor, esencia de vainilla, canela, chía, maíz pira y especias). Ella sabe que, junto con los suplementos, puede salirse del presupuesto ese primer mes; la app la muestra separada para no descuadrar las cuentas.
    - **Suplementos (por fuera del presupuesto):** la app guarda cuántas cápsulas trae cada frasco, cuántas toma al día y cuándo lo abrió; calcula la fecha en que se acaba y avisa 10 días antes, con precio y tienda.

### 3. Antojos

- Más de 60 antojos de volumen con filtros: frío, caliente, chocolate, crujiente, cremoso, frutal, salado, quesoso y lácteo. Cada uno muestra calorías y tamaño (por ejemplo, "una taza grande").
- **Crispetas** con mínimo 10 versiones.
- **Postres lácteos** con mínimo 12 versiones: cheesecakes, mousses, flanes, galletas y helados de yogur.
- **Modo Tengo antojo:** en 2 toques muestra 3 opciones que puede hacer ya con lo que hay.
- **Registro sin culpa:** el primer dulce del día cuenta como el dulce planeado; los demás se anotan sin mensajes negativos.
- **Antojo grande del mes** (una salida a comer en cantidad): ella decide cuál es y lo marca como especial. No cuenta como falla y no pide compensar: ese día no aparece la opción de sumar cardio. Las demás salidas sí pueden usar la compensación suave, si ella quiere.

### 4. Entreno

Su rutina como notas editables (gym, casa, pilates, hipopresivos, elíptica y caminatas), con recomendaciones suaves. El detalle está en la sección **Entrenamiento**.

### 5. Progreso

- **Foto de inicio y una foto al mes**, lado a lado con las medidas, para ver el cambio aunque no haya báscula.
- **Chequeo del domingo (2 minutos):** cintura y cadera con cinta métrica, dolor y pesadez de piernas (0 a 10), antojos, energía, sueño y cómo le fue con el ayuno. Peso solo si tiene báscula a mano.
- **Cada 4 semanas:** todas las medidas (cintura, cadera, muslo y brazo) y la foto del mes.
- **Pesarse:** la app sugiere usar la báscula, pero si no hay manera de pesarse sigue trabajando con las medidas.
- **Medir siempre igual:** en ayunas, con la misma cinta y en los mismos puntos. La app muestra un dibujito de dónde medir.
- **Gráficas:** medidas, peso (si lo hay), dolor y pesadez, y fuerza en los ejercicios principales.
- **Promedio de la semana:** calorías promedio de la semana, para que un día de más se vea como lo que es: un día.
- **Metas de peso:** una intermedia con fecha y una final para mantener siempre. La app muestra cuánto falta y, con los pesajes del gym, el ritmo de los últimos meses. La fecha es una guía: ir más lento no dispara cambios de comida; la app solo muestra el ritmo y, si ella quiere, las opciones de Cuando se estanca. Al llegar a la intermedia, celebra y sigue hacia la final.
- **Fases, logros y opciones cuando se estanca** (ver la sección Fases).


### Ajustes

Perfil del inicio, metas de peso (la intermedia con fecha y la final), metas del día, días de gym, utensilios, horarios de suplementos y ayuno, frutas que no le gustan, sonidos y música, letra propia y copia de seguridad.

### Para la IA

Una ayuda opcional dentro de la app con Gemini, la IA de Google, en su nivel gratis. Viene apagada y ella la activa en Ajustes con su propia clave. Sin clave, sin internet o sin cupo, todo lo demás funciona igual.

**Qué hace:**

- **Recetas con lo que hay:** 3 opciones con lo que está marcado como "hay" en la despensa, sus utensilios, lo que le falta del día en calorías y proteína, y lo que no le gusta.
- **Buscar recetas virales:** ella escribe un tema (por ejemplo, postres con yogur griego o snacks salados en air fryer) y la IA busca por su cuenta en internet recetas virales y bajas en calorías de TikTok, YouTube, Instagram, X, blogs o donde estén. Le muestra las mejores ideas con su fuente y, con un toque, adapta la que elija a lo que tiene y a su meta.
- **Traer una receta de un video o un link:** ella pega el link o lo comparte a Mi plan desde TikTok, YouTube o Instagram. Los videos públicos de YouTube la IA los puede ver directamente; de TikTok, Instagram o X, la app le pide pegar también la descripción o lo que recuerde, porque esos videos no se pueden leer desde el link. Con eso arma una versión más liviana con lo que ella tiene.
- **Calorías de un plato:** si Preguntar calorías no encuentra algo en la tabla, ella le puede preguntar a la IA. La respuesta sale como un rango aproximado y la puede guardar como comida propia.
- **Ideas para un antojo y para la compra del 15:** con lo que hay, las calorías que le quedan, el presupuesto y lo que falta.
- **Otra pregunta de cocina:** ella escribe lo que quiera, por ejemplo cómo reemplazar un ingrediente o cómo hacer más liviana una receta.

**Lo que nunca le manda:** nombre, peso, medidas, fotos, dolor o pesadez, suplementos, notas del chequeo, historial de antojos ni nada de Progreso. En el nivel gratis, Google puede usar lo que recibe para mejorar sus productos y lo pueden revisar personas, y sus términos piden no mandar información personal ni sensible. Antes de enviar, ella ve el texto exacto que va a salir.

**Cómo responde:** la app le da a Gemini estas instrucciones fijas:

- Español colombiano, de tú, corto, cálido y sin culpa. Nada de "prohibido", "pecado" ni "quemar lo que comiste".
- Porciones caseras, con calorías y proteína aproximadas.
- Solo con lo que ella tiene, salvo que pida otra cosa. Nunca frutas verdes o biches ni lo que no le gusta.
- Nunca sugiere comer menos de la meta del día, saltarse comidas, alargar el ayuno ni compensar comiendo menos.
- Nada de consejos médicos ni de suplementos: si le preguntan eso, responde que lo hable con un profesional de salud.
- Las recetas virales las cuenta con sus propias palabras y con el nombre de quien la creó; no copia los textos ni descarga los videos.
- Responde en un formato fijo (JSON) que la app revisa antes de mostrar; si no lo cumple, muestra el texto tal cual.

**Lo que manda la app, no la IA:** metas, piso de 2.000, compensación, fases, ayuno y rutina. La IA solo sugiere. Si los ingredientes están en la tabla, la app recalcula las calorías; si no, las muestra como aproximadas por la IA.

**Guardar:** cualquier receta de la IA se puede guardar en su recetario, marcada como hecha con IA y editable. Lo que llega de una búsqueda en internet se muestra con sus fuentes y no se guarda tal cual: para guardarla, la app pide primero la versión adaptada y guarda esa.

**Clave y cupo:** ella crea la clave gratis en Google AI Studio y la pega en Ajustes → IA. Se guarda solo en el celular, nunca va en el código ni en las copias de seguridad, y se borra con un botón. El nivel gratis tiene un tope de usos por día: cuando se acaba, la app avisa que se renueva al día siguiente.

## Entrenamiento

Esta sección funciona como **notas que ella edita a su antojo**: la rutina cambia según el semestre y las vacaciones, así que la app no la arma ni la cambia sola. Aun así, la app conoce la estructura (qué tipo de día es cada uno y qué incluye) para:

- Mostrar el entreno de hoy.
- Calcular más o menos cuántas calorías gasta cada día con la rutina que tenga en ese momento: si ella cambia días, ejercicios, tiempos o nivel, el cálculo cambia con ella.
- Dar recomendaciones suaves y avisar cuándo podría cambiar la rutina (por tiempo, por resistencia ganada o porque todo se siente fácil).

**La semana:** entrena de lunes a sábado y descansa el domingo. Va al gimnasio mínimo 3 días (A, C y D, una vez cada uno) y los demás días hace el día B en casa. Ella decide qué va cada día, si ese día camina y cuánto, y lo cambia cuando quiera.

### Día A · Gimnasio (glúteo y femoral)

**Cardio**, según de dónde salga:

- Desde la casa: caminata de ida y vuelta al gimnasio (1 h 20 min, con lomas).
- Desde la universidad: 20 minutos de escaladora en el gimnasio o 20 minutos de caminata.

1. Hip thrust con barra o máquina — 4 × 8–10 (pausa de 1 segundo arriba)
2. Peso muerto rumano (barra o mancuernas) — 3 × 10–12
3. Curl femoral en máquina — 3 × 10–12
4. Abducción en máquina (espalda recta) — 4 × 15–20
5. Patada sprinter en polea (desde el pie) — 3 × 12–15 por pierna

### Día B · Casa (rutina completa)

Se repite los días que no va al gimnasio.

**Pilates** ([ver video](https://youtu.be/sZyXraOGavI)):

1. Abdominales: table top con extensión de piernas y bicicleta.
2. Puente: básico, a una pierna y toques de pierna al mat desde el puente.
3. Posición diamante: toques de pies.
4. Posición pilates: estiramiento de piernas, cruce de piernas y grandes círculos de piernas.
5. Cuadrupedia: rebotes con patada a 90°, arcoíris, flexión y extensión, y pulsos.
6. Plancha: flexiones con codos pegados y pulls frontales.
7. Posición lateral: elevación de pierna, extensión y flexión, círculos de rodilla, up & down y pulsos.
8. Estiramientos finales: estiramiento al frente sentada y respiración.

**Hipopresivos** ([ver video](https://youtu.be/4IOVbBkt_zs)): Atenea baja, Atenea media, Atenea alta y Artemisa.

- Con el estómago vacío, unas 2 horas después de comer. Encajan bien en la mañana, antes de la primera comida o durante el ayuno.
- Sirven para el core, la postura y la conciencia del abdomen, pero no queman grasa de la cintura por sí solos.
- No se recomiendan en embarazo ni con presión alta. Si hay mareo, se para.

**Elíptica:** 40 minutos, con dos descansos de 10 minutos.

### Día C · Gimnasio (tren superior: espalda, brazos y abdomen)

**Cardio:** caminata de ida y vuelta al gimnasio, o una caminata más corta.

1. Jalón al pecho cerrado — 3 × 10–12
2. Press de pecho (máquina o mancuernas) — 3 × 10–12
3. Remo cerrado (máquina con apoyo en el pecho o barra) — 3 × 10–12
4. Press de hombro con mancuernas (sentada) — 3 × 10–12
5. Pull over en polea alta — 3 × 12–15
6. Face pull en polea — 3 × 12–15
7. Biserie: curl de bíceps en polea + extensión de tríceps en polea — 3 × 12 de cada uno
8. Crunch en polea o en el suelo — 3 × 15–20 (botando todo el aire al subir)

### Día D · Gimnasio (cuádriceps y glúteo)

**Cardio:** caminata de ida y vuelta al gimnasio, o una caminata corta.

1. Prensa de piernas — 4 × 10–12
2. Hip thrust — 3 × 10–12
3. Extensión de cuádriceps en máquina — 4 × 12–15
4. Patada en polea con pierna recta — 3 × 12–15 por pierna

**Opcional:** sentadilla búlgara apoyando una mano — 2–3 × 8–10 por pierna. Cuando salga bien (3 × 10 por pierna, con buena técnica y sin dolor de rodilla), la app sugiere el siguiente paso: búlgara con mancuernas y apoyo, y después libre.

### Automasaje linfático

Para piernas, brazos y abdomen o cintura, 10–15 minutos por zona. Queda bien después del día B o el domingo.

- Empieza con respiración abdominal y "abriendo" las zonas de ganglios: cuello y clavículas, axilas e ingles.
- Movimientos lentos y muy suaves (presión de caricia), siempre hacia los ganglios: en las piernas, del muslo hacia la ingle y luego desde abajo por tramos; en los brazos, hacia la axila; en el abdomen, círculos suaves con la respiración.
- Al terminar: piernas arriba unos minutos, agua y, si tiene, medias de compresión.
- Puede aliviar la pesadez y el dolor, pero no elimina grasa.
- **No masajear si:** una sola pierna está hinchada, caliente, roja o con dolor (puede ser un coágulo y es motivo para ir a urgencias), hay infección en la piel, fiebre, o problemas del corazón o de los riñones.

Esto lo hará cuando quiera y vea necesario, la prioridad serían hipopresivos, pilates y pesas.

### Cómo progresar

La app lo calcula con un **informe quincenal** que ella llena cada 15 días.

- **Constancia primero:** la app celebra las semanas completas antes que los kilos levantados.
- **Informe quincenal (3 minutos):** por cada ejercicio, el peso y las repeticiones que está haciendo y cómo se sintió (fácil, bien o muy duro), más cómo va con el cardio y los días en casa.
- **Doble progresión:** cuando hace todas las series en el número más alto de repeticiones, la app sugiere subir 2,5–5 kg (o una placa) la siguiente vez.
- **Registro rápido opcional** de peso y repeticiones durante el entreno, con el último valor ya escrito.
- **Semana suave** cada 6–8 semanas: la mitad de las series y el mismo peso.
- **Aviso de cambio de rutina:** cuando lleva 6–8 semanas con la misma, cuando casi todo se siente fácil en 2 informes seguidos o cuando sube de fase. La app solo sugiere; ella decide y edita.

### Calorías que gasta cada día

La app estima el gasto del día así:

- **Gasto base:** metabolismo en reposo con la fórmula de Mifflin–St Jeor (peso, estatura, edad y sexo) × 1,2 por la vida diaria.
- **Más el ejercicio:** (MET − 1) × peso en kg × horas, por cada actividad del día.
- Si no hay un peso reciente, usa el último que ella anotó.

Valores MET aproximados del Compendio de Actividades Físicas (editables):

| Actividad | MET |
| --- | --- |
| Caminata plana a paso moderado | 3,8 |
| Caminata de subida (lomas de 6–10 %) | 7,0 |
| Caminata de bajada | 3,3 |
| Escaladora del gimnasio | 9,3 |
| Pesas, varios ejercicios de 8–15 repeticiones | 3,5 |
| Pesas pesadas (hip thrust, peso muerto, prensa) | 5,0 |
| Elíptica a ritmo moderado | 5,0 |
| Pilates | 2,8 |
| Estiramientos | 2,3 |
| Hipopresivos (no tienen valor propio; se usa el de yoga de respiración) | 2,0 |

Prueba para el código: con 100 kg, 40 minutos de elíptica a 5,0 MET suman (5,0 − 1) × 100 × 40/60 ≈ 267 kcal al gasto base. Son estimaciones que pueden fallar un 10 % o más; por eso la app se ajusta con las medidas reales.

## Reglas del plan

Estas reglas mandan sobre todo lo demás. Los números son los valores por defecto y se pueden cambiar en Ajustes.

- **Calorías, según lo que ella marque en Hoy:**
    - Día sin entreno (descanso, cansancio o un evento): 2.100 kcal.
    - Día con entreno normal (por ahora, casa o gym corto): 2.300 kcal.
    - Día con entreno grande (por ahora, gym más la caminata larga): 2.500 kcal.
    - Estas son las metas del inicio. Como la rutina va cambiando (días, ejercicios, tiempos y nivel), cada día de su semana lleva uno de estos tres tipos: la app lo propone según el gasto estimado del ejercicio de ese día, y ella lo puede cambiar.
    - Cuando ella cambia la rutina o sube de fase, la app recalcula el gasto de cada tipo de día con su rutina y su peso de ese momento, y le propone metas nuevas que guarden la proporción entre meta y gasto que tienen ahora. Ella las acepta o se queda con las que tiene.
    - Nunca menos de 2.000 mientras baja de peso. Si las medidas (o el peso, cuando lo haya) no bajan en 3 semanas, la app hace el cálculo con su rutina y su peso de ese momento y le propone opciones de rutina o de comida, y ella elige (ver Cuando se estanca, en Fases).
    - Si baja muy rápido (más de 1 kg por semana sostenido) o se siente sin energía, propone subir 100–150 kcal.
    - Si un día el gasto estimado supera lo que comió en más de 900 kcal, sugiere un algo extra con proteína.
- **Proteína:** 110–130 g al día, unos 25–35 g por comida.
- **Harinas:** una sola por comida y al final del plato. Poca azúcar y pocas harinas refinadas.
- **Dulce planeado:** uno al día de hasta 150–200 kcal. Los extras se anotan sin culpa.
- **Antojo grande:** una vez al mes, sin compensar antes ni después. Es para disfrutar en cantidad, y está bien.
- **Días en que se come de más (compensación suave y opcional):**
    - Hasta 300 kcal por encima de la meta: no pasa nada y la app no propone nada.
    - Más de 300 kcal: la app pregunta si quiere sumar un poco de cardio desde el día siguiente (caminata, elíptica o escaladora, la que ella prefiera) y le dice cuántos minutos son.
    - Compensa como máximo la mitad de lo que se pasó, repartida en 1 a 3 días, con un tope de 200 kcal extra por día (unos 20–30 minutos). El resto no se compensa: un día no cambia el avance.
    - Nunca sugiere comer menos al día siguiente.
    - Si uno de esos días ella marca descanso por cansancio o porque se siente mal, la sesión extra se corre o se borra, sin problema.
    - Siempre es opcional: botones "Sí, lo sumo" y "Esta vez no", sin consecuencias.
    - Si la usa más de 4 veces en un mes, la app no sube más el cardio: propone revisar el plan (un antojo planeado más, otra meta o más proteína y fibra en las comidas).
    - El antojo grande del mes no entra: ese sigue sin compensar.
    - El tono es tranquilo; nunca dice "quemar lo que comiste", "castigo" ni "reparar el daño". Ejemplo: "¡Qué rico lo de ayer! Si te provoca, suma 25 minutos de elíptica hoy y mañana. Si no, tranqui: un día no cambia nada."
- **Frutas que le gustan:** banano, mango maduro, fresas, moras, manzana, pera, durazno, piña y papaya. Las recetas y las compras se basan en esos gustos.
- **Nunca frutas verdes o biches** (mango biche y similares): le dan sensibilidad. La app no las sugiere en recetas ni compras. Le pueden gustas snacks como zanahoria fina con limón y sal, el casado de limón y sal sí le puede gustar.
- **Ayuno intermitente (opcional y progresivo):**
    - Sirve para ordenar los horarios, no para comer menos: dentro de la ventana come su meta completa de calorías y proteína.
    - Escalones: 12:12 → 13:11 → 14:10 → 16:8 como máximo. Nunca más de 16 horas ni ayunos de días completos.
    - Sube un escalón solo después de 2 semanas bien: llega a su meta de calorías y proteína, tiene energía, duerme bien, sin mareos y sin atracones.
    - Si los antojos o los atracones suben, o se siente mareada o sin fuerza para entrenar, la app propone volver al escalón anterior, sin culpa.
    - Los días de gym con caminata larga puede abrir la ventana más temprano o ampliarla; mejor no entrenar pesado al final de un ayuno largo.
    - Durante el ayuno: agua, café o aromática sin azúcar y bebidas cero calorías.
- **Suplementos**
    - **Picolinato de cromo** (Healthy Chromium Picolinate, frasco de 100 cápsulas blandas, $36.860 en Mis Vitaminas): 1 cápsula en la mañana con la primera comida, para ayudar con los antojos de dulce de la tarde. La evidencia es modesta; sin pasar de 1.000 µg al día. Es una prueba de 4 semanas: la app le pregunta cómo van los antojos y, si no nota cambio, le sugiere dejar de comprarlo.
    - **Glucomanano** (Natural Balance, frasco de 90 cápsulas, $54.288 en iHerb): las cápsulas que indique la etiqueta, 30–60 minutos antes de la cena y con un vaso grande de agua (mínimo 250 ml), para llegar con más saciedad. Nunca justo antes de acostarse. Las demás pastillas van 1 hora antes o 4 horas después de la fibra.
    - **Magnesio glicinato o bisglicinato** (la marca la elige ella; la app deja el campo libre con precio y tienda): la dosis que indique la etiqueta, en la noche antes de dormir, para ayudar con la ansiedad y el sueño, porque dormir mal sube el antojo de dulce. Evitar el citrato en la noche (efecto laxante) y el óxido (cae mal al estómago). Separado al menos 2 horas de la fibra, y sin pasar de 350 mg de magnesio elemental al día en suplementos. La evidencia es modesta.
    - La app avisa si un horario no cumple estas distancias (incluida la del magnesio con la fibra) o choca con la ventana del ayuno, y calcula cuándo se acaba cada frasco.

Prueba para el código: si se pasó 800 kcal, la app ofrece compensar 400 en 2 días de 200 kcal; con 100 kg y elíptica a 5,0 MET son 30 minutos por día ((5,0 − 1) × 100 × 30/60 = 200).

## Fases cada 10 kg

La app sube de fase cada 10 kg menos que el peso inicial, y en cada cambio revisa la rutina, las metas y las recetas. Mientras baja de peso, las calorías nunca bajan de 2.000. Cuando las metas ya llegan a ese piso (suele pasar en los últimos kilos, porque el gasto baja con el peso), las opciones de comida cambian qué come, no cuánto, y el avance viene de la rutina; la app muestra el ritmo sin apurarla. En mantenimiento ya no rige el piso: vale el gasto real.

- **Cómo detecta una meta:**
    - Con báscula (por ejemplo, la del gimnasio una vez al mes): cuando el peso está en la meta o por debajo en dos pesajes seguidos, para no confundirse con el agua.
    - Sin báscula: cada 8 semanas la app propone revisar la fase con las medidas, las fotos y la fuerza, y ella decide si sube.
- **Al subir de fase:** pantalla de celebración con lo que cambia. Ella puede aceptar ya o aplazar una semana. La app recalcula el gasto con su peso y su rutina de ese momento, le propone metas del día nuevas (ver Reglas del plan) y le muestra opciones de rutina, de comida y recetas nuevas; ella elige qué cambiar.
- **Mantenimiento** (cuando llega a su meta final y la sostiene 4 semanas): la meta se calcula con su gasto estimado (Mifflin–St Jeor con la edad, la estatura y el peso de ese momento, por el factor de actividad real) y se afina con 3 o 4 semanas de peso estable: si sube o baja sin querer, la app mueve la meta 100–150 kcal. Las calorías suben poco a poco, +100–150 por semana, hasta que las medidas y el peso se queden quietos.
- **Logros que no son de báscula:** rachas de agua y proteína, récords de peso en el gym, cada nivel nuevo de los ejercicios (la rutina actual es el nivel 1), centímetros menos de cintura y semanas con menos dolor de piernas.


Prueba para el código: mujer, 70 kg, 170 cm, 19 años: reposo ≈ 1.510 kcal; con actividad suave (× 1,375) ≈ 2.070 kcal.

### Cuando se estanca

Si las medidas o el peso no bajan en 3 semanas dentro de una fase, la app hace el cálculo con su rutina y su peso de ese momento, se lo explica en palabras sencillas (cuánto gasta más o menos y cuánto está comiendo) y le da opciones de rutina y de comida. Ella elige hasta una de cada lado, o ninguna; la app las aplica y revisa otra vez a las 3 semanas.

- **Rutina** (escalera de actividad, un escalón a la vez y adaptada a la rutina que tenga: si ya hace lo de un escalón, ofrece el siguiente):
    1. Más pasos al día, según lo que se vea necesario.
    2. Una sesión más de elíptica.
    3. 10 minutos de elíptica al final de cada sesión de gym.
    4. Intervalos 1 vez por semana: 8 subidas fuertes de 30 segundos con 90 segundos suaves.
    5. Llegar a 10.000–12.000 pasos al día.
    6. Agregar más ejercicios o cambiarlos por otros más intensos.
- **Comida:**
    - Poner al día las metas del día con su peso y su rutina de ahora, si están desactualizadas.
    - Bajar 100–150 kcal la meta de los días con entreno.
    - Cambiar recetas por versiones de más volumen y saciedad, con más proteína y fibra.
- **Seguir igual:** a veces el cuerpo tarda (agua, ciclo o estrés) aunque el plan funcione.
- **Límites:** las opciones de comida nunca bajan de 2.000 mientras baja de peso, nunca quitan el dulce planeado y nunca proponen saltarse comidas ni alargar el ayuno. Si después de un cambio de comida suben los antojos o los atracones, o se siente sin energía o sin fuerza para entrenar, la app propone deshacerlo, sin culpa.

Prueba para el código: si un tipo de día tenía meta 2.300 con un gasto de 2.850 y el gasto pasa a 2.600, la meta propuesta es 2.300 × 2.600 / 2.850 ≈ 2.100 (redondeada a 50). Si la cuenta da menos de 2.000 (por ejemplo, 2.100 × 2.000 / 2.250 ≈ 1.867), la meta queda en 2.000. Bajar 150 kcal desde 2.100 también se queda en 2.000.

## Recetario y datos

El recetario es el corazón de la app: mínimo 150 recetas caseras, colombianas e ingeniosas, con las calorías calculadas por la app desde una tabla de ingredientes, nunca escritas a mano. Debe tener muchísimas mezclas y opciones para que nunca se sienta repetido.

**Sopas aguadas:** le encantan las sopas con mucho caldo, porque dan volumen con pocas calorías. Las recetas de sopa se hacen así.

### Cuántas recetas

| Grupo | Mínimo | Ejemplos |
| --- | --- | --- |
| Desayunos | 25 | Arepa con huevo y queso, calentado sin arroz, pancakes de avena y banano, omelette de espinaca, bowl de yogur griego, tostadas de pan multigranos con huevo, waffle de avena en la sandwichera |
| Almuerzos | 30 | Sudado de pollo, carne molida con verduras, lentejas con huevo, fríjoles con carne y ensalada, pescado con papa, arroz con pollo ligero |
| Sopas aguadas | 12 | Sancocho de pollo ligero, sopa de verduras con pollo, consomé con huevo, sopa de lentejas, sopa de pasta con repollo, sopa de arroz con verduras, mondongo ligero, caldo de costilla desgrasado |
| Comidas de la noche | 25 | Wrap en tortilla integral, ensalada de atún, tortilla de verduras, crema de ahuyama con pollo, pizza en tortilla integral |
| Algos | 20 | Bebida de proteína con fruta, yogur con granola casera, huevo duro con fruta, sándwich pequeño |
| Antojos de volumen | 60 | Ver la lista de abajo |

**Antojos de volumen, por tipo:**

- **Crispetas (10):** canela y stevia, cocoa, arequipe sin azúcar, dulce-saladas, limón y pimienta, tipo cine con muy poca mantequilla, con parmesano, en vaso con yogur y fresas, con syrup sin azúcar tipo caramelo, y con Tajín.
- **Helados y paletas (8):** banano con cocoa, mango, fresa con yogur, durazno, mora con yogur, piña con maracuyá, helado de yogur griego con arequipe sin azúcar, y bocaditos de yogur congelado con fresa.
- **Postres lácteos y fríos (12):** mousse de cocoa con yogur griego, mousse de maracuyá, cheesecake en vaso, cheesecake de arequipe sin azúcar, gelatina con yogur, fresas con arequipe sin azúcar, fresas con crema ligera, arroz con leche ligero, flan ligero, tres leches en vaso, merengón ligero con yogur griego y fruta, y pudín de chía.
- **Del horno, air fryer o en taza (12):** mug cake de cocoa y avena, brownie en taza, galletas de avena y banano, waffles de avena, muffins de banano, obleas con arequipe sin azúcar y fresa, galletas de crema de maní, manzana asada, avena horneada (baked oats) de banano y chocolate, chips de manzana con canela, pan de banano, y maduro asado con queso.
- **Gelatinas (4):** con fruta, gomitas sin azúcar, gelatina de yogur y mosaico.
- **Bebidas (5):** chocolate caliente con cocoa, malteada de proteína con banano, avena fría, café frío cremoso con leche de almendras, y kumis o yogur batido con fresa.
- **Salados de volumen (10):** chips de verduras en air fryer, papas a la francesa en air fryer con poco aceite, nachos de tortilla integral con pico de gallo, garbanzos tostados, edamames con sal y limón, pepinillos y tomates cherry con dip de yogur griego, rollitos de jamón de pavo con queso crema light, huevos de codorniz con Tajín, palitos de queso con salsa de tomate, y brócoli o coliflor asados con parmesano.

La IA de la app tendrá que buscar por su cuenta también, es muy importante que entienda y busque acerca de recetas virales de tiktok bajas en calorías o donde guste; YouTube, X, Instagram, etc etc.

### Recetas ingeniosas y virales

Ideas para que nunca se sienta a dieta. La app debe traer muchas más del mismo estilo:

- **Versiones de volumen:** arroz de coliflor (blanco, chino o con pollo), pasta de repollo, calabacín o palmito con salsa boloñesa, burritos y tacos en hoja de lechuga, lasaña de berenjena o calabacín, pizza con base de pollo o de coliflor, puré de coliflor con un poco de papa, arepas de avena y huevo, wraps de huevo y pan nube (de huevo y queso crema).
- **En la air fryer:** chips de calabacín, berenjena, zanahoria, remolacha o champiñón; papas a la francesa y rústicas con poco aceite; nuggets de pollo apanados con avena; garbanzos tostados; empanadas de tortilla integral rellenas de pollo o carne; maduro asado con queso; chips de manzana con canela.
- **En la sandwichera-wafflera:** waffles de avena y banano, waffle de huevo y queso (chaffle) para sánduches, sánduches tostados de pollo desmechado o atún, quesadillas de tortilla integral y arepa rellena tostada.
- **En la licuadora:** helados de fruta congelada, malteadas de proteína, mousses de gelatina y yogur, masa de pancakes de avena y dips de yogur griego.
- **En la olla a presión (para cocinar en cantidad):** fríjoles, lentejas y garbanzos; carne o pollo desmechado para varios días; sancocho y sopas aguadas; sudados.
- **En el microondas:** mug cakes y brownies en taza, huevos revueltos en taza y crispetas en bolsa de papel sin aceite.
- **Postres lácteos virales:** cheesecake de yogur griego (sin horno o en air fryer), mousse de 2 ingredientes (gelatina y yogur griego), yogur griego congelado en placa con fruta y chocolate amargo ("yogurt bark"), avena de la noche (overnight oats) y flan o natilla de proteína.

### Ficha de cada receta

- Nombre, momento del día, dulce o salado, porciones, tiempo, dificultad y utensilio.
- Ingredientes con cantidad en medida casera y en gramos, si es opcional y con qué se puede reemplazar.
- Pocos pasos y cortos (idealmente 6 o menos).
- Etiquetas: alta en proteína, de volumen, una sola harina, viral, sopa aguada, D1, Ara, supermercado, y desde qué fase aparece.
- Ilustración propia en SVG (con un pollito o el perrito cuando quede lindo).
- Calorías, proteína, carbohidratos y grasa por porción, calculadas desde la tabla de ingredientes.

### Tabla de ingredientes

- Por ingrediente: nombre, categoría, calorías y macros por 100 g, medidas caseras en gramos (unidad, cucharada, taza, palma), tiendas y precio aproximado con fecha.
- Fuentes: la Tabla de Composición de Alimentos Colombianos del ICBF para comida local, USDA FoodData Central cuando falte algo, y la etiqueta del empaque para productos de marca.
- Pruebas automáticas que revisen que las calorías de cada receta tengan sentido.
- Ella puede agregar productos nuevos a mano, con las calorías de la etiqueta.
- **Ingredientes para sumar al catálogo:** calabacín, berenjena, coliflor, brócoli, repollo morado, palmitos, espinaca, ahuyama, champiñones, claras de huevo líquidas, leche en polvo descremada, proteína en polvo, kumis o kéfir sin azúcar, salvado y harina de avena, salsa de tomate sin azúcar y, si los consigue, fideos de konjac y levadura nutricional (sabe a queso y queda rica en las crispetas).

### Productos de D1 y Ara para arrancar

Precios del 3 de diciembre de 2026; hay que verificarlos al construir y dejarlos editables.

| Producto | Tienda | Precio |
| --- | --- | --- |
| [Arequipe sin azúcar Natri 250 g](https://domicilios.tiendasd1.com/p/arequipe-sin-azucar-natri-250-gr-12001282) | D1 | $7.990 |
| [Gelatina Line Kedeli 12 g](https://www.d1.com.co/despensa/dulceria) | D1 | $1.750 |
| [Gelatina sin sabor Kedeli 30 g](https://www.d1.com.co/despensa/dulceria) | D1 | $2.400 |
| [Crema de maní Nuthos 227 g](https://www.d1.com.co/despensa/dulceria) | D1 | $5.850 |
| [Snack gelatina light Natri 110 g](https://www.d1.com.co/snack-gelatina-light-natri-110g-12007579/p) | D1 | $2.990 |
| [Bebida láctea de proteína Natri 250 ml](https://www.d1.com.co/bebida-lactea-proteina-250ml-surtida-12005779/p) | D1 | $5.250 |
| [Mermelada sin azúcar Natri 220 g](https://www.d1.com.co/mermelada-sin-azucar-natri-220g-12003536/p) (con maltitol: en cantidad suelta el estómago) | D1 | $5.900 |
| [Paletas de agua Cremato](https://aratiendas.com/nuestras-marcas/congelados-tiendas-ara/cremato/) (limón o fresa) | Ara | Sin precio publicado |

### Catálogo de productos para antojos y snacks

Lista de referencia que ella armó. Las calorías son aproximadas y hay que confirmarlas con la etiqueta al comprar; las tiendas y los precios cambian, así que todo es editable. Las gomitas, chocolates y mermeladas sin azúcar suelen traer maltitol o sorbitol: en cantidad sueltan el estómago.

#### Lo dulce (sin azúcar añadida o bajo en calorías)

**Untables, salsas y siropes**

- Arequipe sin azúcar añadida Natri, 250 g (D1): 71 kcal por 2 cucharadas (30 g).
- Arequipe sin azúcar añadida Bem, 250 g (Ara): 61 kcal por 30 g.
- Mermelada sin azúcar Natri, 220 g (D1): frutos rojos o frutos amarillos, unas 25–35 kcal por cucharada.
- Mermelada sin azúcar añadida Bem (Ara): frutos rojos o frutos amarillos.
- Mermeladas y arequipes sin azúcar Konfyt, Dulces del Valle, TAEQ o Nebraska (Éxito, Jumbo).
- Syrup tipo maple sin azúcar (Ara): menos de 15 kcal por porción.
- Salsas Mrs. Taste cero calorías (Éxito): dulce de leche, chocolate, fresa, caramelo y leche condensada.
- Syrup sin azúcar Seri Foods o Fitcook (Farmatodo, Éxito): tipo maple o caramelo.
- Crema de maní o de almendras sin azúcar (Natri en D1; Bem o De la Cuesta en Ara): tiene muchas calorías, pero 1 cucharadita da mucha saciedad.

**Endulzantes sin calorías**

- Azana (en Ara según inventario; también en Carulla, OXXO, Éxito y Makro):
    - Gotero líquido de 60 ml: el más recomendado, rinde muchísimo. Unos $17.200 en Carulla y OXXO y $19.250 en Éxito; en Ara, parecido o un poco menos.
    - En polvo: caja de sobres de 50 g por unos $13.550 (Makro) o bolsa de 180 g por $17.850 (Éxito). El polvo usa eritritol o stevia; el gotero mezcla alulosa y monk fruit.
- Limpios, sin maltodextrina (Farmatodo, Éxito, Carulla, Jumbo):
    - Alulosa + monk fruit Best4u, 200 g (Farmatodo).
    - Eritritol + stevia Best4u, 250 g (Farmatodo).
    - Monk fruit + stevia líquido Seri Foods, 130 ml (Éxito).
    - Stevia líquida con sabor Fitcook: caramelo, vainilla o canela (Farmatodo).
    - Alulosa + monk fruit Sweetest, Lakanto o Huula (tiendas saludables y cadenas): ideales para hornear.
- Económicos (D1): stevia Natri y sucralosa Natri (Dulcralight), de 180 g. Mejor la versión líquida si la hay, porque el polvo trae maltodextrina.

**Galletas, tortas y bases para untar**

- Wafer sin azúcar Bridge, paquete x 6 (D1).
- Galletas integrales rellenas de fruta Natri (D1).
- Tortas individuales Natri con edulcorante, paquete x 3 (D1): zanahoria, banano o naranja con amapola, unas 167 kcal cada una.
- Galletas Gullón Zero o Diet Nature (Éxito, Carulla): wafer de chocolate y Ronditas sin azúcar.
- Wafer Italo sin azúcar adicionada (supermercados).
- Tosh Wafer multicereal o coco (supermercados).
- Galletas y granolas sin azúcar Diety (Olímpica, Éxito).
- Snacks sin azúcar Vitad (Farmatodo): mini brownies, galletas con chips de chocolate y barras.
- Tostadas de maíz inflado Natri (D1) y galletas de arroz con quinua Bem (Ara): unas 25–35 kcal cada una.

**Gelatinas, helados y postres de nevera**

- Snack gelatina light Natri, 110 g (D1): vasito listo de maracuyá, frambuesa, lychee o manzana verde.
- Gelatina Line Kedeli, sobre de 12 g (D1): en polvo, sin azúcar.
- Gelatina Frutiño Line o 0 % azúcar, sobres de 11,2–14 g (supermercados): unas 10 kcal por porción preparada. Ojo: el sobre de 40 g trae azúcar.
- Flan con caramelo sin azúcar Diety (supermercados): vasito de unas 40–50 kcal.
- Helados bajos en calorías o sin azúcar (supermercados, Farmatodo): Popsy Línea Vital, Percy o Nice Cream sin azúcar (unas 70–110 kcal), Colombina sin azúcar, Freezen sin azúcar, paletas Tok Tok Keto y helado de yogur sin azúcar de Pércimon.

**Chocolates, golosinas y dulces de bolsillo**

- Chocolatinas Jet Lyne sin azúcar (Locatel, farmacias).
- Chocolate amargo de 70 % cacao o más, o chips sin azúcar (Cordillera, Montblanc; Ara y supermercados).
- Bocadillo sin azúcar añadida: Fruit Bites Waba (Éxito) o Konfyt.
- Gomitas y caramelos sin azúcar (Farmatodo, Éxito): Trululu sin azúcar, Colombina Zero, Gummis sin azúcar, caramelos surtidos Diety y mentas Colombina 100 % sin azúcar.

**Lácteos, cacao, bebidas e ingredientes dulces**

- Yogur griego natural sin azúcar añadida: Vita Latti o San Martín (D1); Dejamú o De la Cuesta (Ara).
- Yogur bebible Vita sin azúcar añadida (D1).
- Bebida de almendras sin azúcar, 1 litro: Almondee o Almendri (D1); Almond Valley (Ara).
- Cacao y chocolate de mesa sin azúcar: cacao 100 % Lok, cocoa Casa Real y chocolate CyC Luker (D1); chocolate en polvo Lyne (Ara); Chocolyne (D1 y Ara).
- Despensa: avena en hojuelas o molida (Don Pancho, Bary, Quaker), chía, coco deshidratado sin azúcar, esencia de vainilla, canela en polvo y fruta congelada (Tree Fruts, Frubana, Nevado).
- Bebidas cero calorías: Hatsu Soda, Bretaña de sabores, Coca-Cola o Sprite Zero, té Hatsu sin calorías y Fuze Tea sin azúcar. Confirmar en la etiqueta que sea la versión cero.

#### Lo salado (para picar)

**Proteínas listas para picar**

- Jamón de pechuga de pavo o pollo (Pietrán en cadenas; líneas de pavo o pollo de D1 y Ara): unas 20–30 kcal por tajada.
- Cabanos o salchichas de pavo o pollo light (Pietrán).
- Palitos de cangrejo (kanikama), congelados de D1, Ara o Éxito: unas 80 kcal por 4 barritas.
- Huevos de codorniz (D1, Ara, tiendas): 3 cocidos, unas 45 kcal.
- Atún en agua o lomitos de salmón en lata (Carlo Forte en D1, Van Camp's).
- Barras de queso mozzarella o queso pera bajo en grasa Latti (D1): unas 60–80 kcal por barra.
- Palitos de queso Lara (Ara): unas 62 kcal cada uno.
- Mini quesos Babybel Light (supermercados): 42 kcal cada uno.
- Queso tajado bajo en grasa (D1; Cuesta Slim en Ara; Finesse de Alpina): unas 70 kcal por 2 tajadas.

**Encurtidos y verduras para picar**

- Pepinillos agridulces o en salmuera (D1, Ara, Bick's, Heinz): unas 5–10 kcal por 5 pepinillos.
- Cebollitas perla, alcaparras y jalapeños en rodajas (frasco en D1 y Ara).
- Aceitunas verdes, negras o rellenas de pimentón (D1, Ara): unas 25 kcal por 5.
- Tomates cherry (D1, Ara, fruver): 27 kcal por taza.
- Edamames congelados (Éxito, Jumbo, D1).
- Zanahorias baby en bolsa (D1, Ara, supermercados).
- Champiñones tajados (D1, Ara).
- Pepino cohombro y apio en bastones.

**Untables, cremas y dips salados**

- Yogur griego natural sin azúcar (Vita Latti en D1; Dejamú o De la Cuesta en Ara): base para dips con limón, sal, ajo en polvo y cilantro.
- Queso crema Slight Colanta (supermercados): 41 % menos calorías y 58 % menos grasa que el tradicional.
- Queso crema light Alpina o Finesse (supermercados).
- Queso crema Latti (D1) o De la Cuesta (Ara): unas 35–45 kcal por cucharada rasa.
- Quesito Alpina, queso cottage o ricotta: unas 53 kcal por porción.
- Suero costeño sin azúcar añadida (D1), en porción pequeña.
- Guacamole listo sin conservantes o hummus (Ara, supermercados), en porción pequeña.

**Galletas saladas, horneados y granos tostados**

- Saltín Noel menos sodio o integral: 8 galletas, 102 kcal (unas 13 cada una).
- Saltinas integrales o crackers (D1, Ara).
- Galletas Tosh multicereal o salvado, paquete individual.
- Pan o tostadas integrales (Bimbo Light o marcas de D1 y Ara): unas 35–45 kcal por tostada.
- Garbanzos o habas tostadas saladas (Natri, Del Alba; D1 y Ara).
- Pistachos con cáscara o almendras naturales (Tote en Ara; Natri en D1), en puñado pequeño.
- Snacks horneados de garbanzo, lenteja o quinua (Waba, TAEQ o Kraks; supermercados).
- Papas horneadas o de verduras (Monte Rojo en Ara, Waba, TAEQ).

**Crispetas y maíz**

- Maíz pira para hacer en casa (Bary, Don Pancho; D1 y Ara): menos de 100 kcal por 3 tazas hechas con aire o una gota de aceite.
- Palomitas con sal marina Kythos (D1) y crispetas sal marina Delipop (Ara).
- Crispetas Planet Pop, Popetas Light o sal marina (supermercados).
- Palomitas de microondas Act II 94 % libres de grasa o light.
- Láminas de maíz horneadas Salmas (D1, supermercados): 70 kcal por paquete de 3.

**Condimentos casi sin calorías**

- Mostaza (D1, Ara): menos de 10 kcal por cucharada.
- Salsa soya baja en sodio (D1, Ara): unas 10 kcal por cucharada.
- Salsa picante o Tabasco (D1, Ara): 0 kcal.
- Tajín o sal con limón y pimienta (supermercados).
- Especias para snacks: paprika, ajo en polvo, cebolla en polvo y queso parmesano rallado (en poca cantidad).

Para sugerir frutas y verduras baratas en Compras, sirven los precios mayoristas de Medellín que publica [agronegocios.co](https://www.agronegocios.co/precios/papaya/andina/antioquia/medellin) con datos del SIPSA. En supermercado cuestan más, así que los precios de la app también deben poderse editar.

## Tecnología

Una app web instalable (PWA): se abre desde un ícono en el celular como cualquier app, funciona sin internet y no necesita servidor ni cuentas.

- **Base:** Vite + React + TypeScript.
- **100 % gratis:** sin backend, cuentas, anuncios ni servicios pagos; se publica gratis en GitHub Pages.
- **Datos solo en el celular:** IndexedDB con Dexie. Cada toque se guarda al instante, sin botón de Guardar. Al instalarse, la app pide almacenamiento persistente (`navigator.storage.persist()`) para que Chrome no borre los datos cuando falte espacio, y en Ajustes muestra si quedaron protegidos.
- **Copia de seguridad:** exportar e importar un archivo .json con todo; las fotos van solo si ella lo elige. Con el botón de compartir de Android se manda a WhatsApp, Drive o correo. La app recuerda hacer copia cada 2 semanas.
- **Actualizaciones sin perder nada:** versiones del esquema de Dexie con migraciones. Cuando hay versión nueva aparece "Hay una versión nueva" con un botón para actualizar (vite-plugin-pwa en modo prompt).
- **Sin internet:** un service worker guarda la app y todo el recetario.
- **Sin peticiones externas:** fuentes con licencia libre instaladas en el proyecto (@fontsource), ilustraciones SVG propias, sin analítica ni rastreo. Los videos de YouTube se abren aparte, solo cuando ella toca el link. La única excepción es la IA de la Etapa 4: solo cuando ella la activa con su clave y toca un botón, y solo habla con la API de Gemini.
- **Sonidos y música originales:** hechos con la Web Audio API del navegador o con archivos propios de licencia libre (CC0). Nada de sonidos de juegos ni canciones con derechos.
- **Letra propia:** en Ajustes, ella puede cargar un archivo de letra (.ttf u .otf) desde el celular; se guarda en IndexedDB, se usa en los títulos y nunca se sube al repositorio.
- **Fotos de progreso:** se guardan comprimidas en IndexedDB, solo en el celular.
- **Recordatorios dentro de la app:** como no hay servidor, la v1 no manda notificaciones; los recordatorios aparecen en Hoy a su hora.
- **Recetario en el repositorio:** archivos en `src/data/`, validados con esquemas (zod), y pruebas con Vitest para calorías, meta del día, plan del día, gasto calórico, compensación, ayuno, fases, recálculo de metas, opciones cuando se estanca (con el piso de 2.000), horarios de suplementos, fecha en que se acaba cada frasco y lo que se le manda a la IA (nunca datos personales).
- **Navegación con #** (o pestañas sin rutas) para que GitHub Pages no dé error al recargar.
- **Publicación:** el build sale a la carpeta `/docs` con base `/mi-plan/` y un archivo `docs/.nojekyll`. GitHub Pages publica desde `main` → `/docs`, así que no hace falta configurar GitHub Actions.
- **IA (Etapa 4, opcional):** `src/services/asistente.ts` define la interfaz y `src/services/gemini.ts` la implementa con la API de Gemini (el SDK oficial de Google para JavaScript o la API REST, según la documentación vigente), llamada directo desde el celular con la clave de ella.
    - Modelos en Ajustes, con valores por defecto: uno para texto (un Flash o Flash-Lite con nivel gratis) y otro para buscar en internet (uno con búsqueda de Google en el nivel gratis; en diciembre de 2026, por ejemplo, gemini-2.5-flash-lite, con un tope diario, porque los modelos de texto más nuevos no la traen en el nivel gratis). Los nombres cambian seguido: si Google responde que el modelo no existe o no tiene esa función, la app lo dice en palabras sencillas y ofrece ideas sin búsqueda o traer la receta desde un link.
    - Salida estructurada (JSON) validada con zod.
    - Resultados con búsqueda: mostrarlos como pida la documentación vigente de Google (fuentes y sugerencias de búsqueda) y no guardarlos tal cual.
    - YouTube: el link va como entrada de video (solo videos públicos; el nivel gratis tiene un tope de horas de video al día).
    - Menú Compartir de Android: `share_target` en el manifest, para que Mi plan reciba links desde otras apps.
    - El service worker nunca guarda en caché las llamadas a la IA.
    - Sin clave, sin internet, sin cupo o con el modelo no disponible: un mensaje claro, y la app sigue igual.
- **Privacidad:** con GitHub gratis, el repositorio tiene que ser público para usar GitHub Pages ([GitHub Docs](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)). Por eso el código no lleva nombre, peso, medidas ni fotos: la app los pide al abrirse por primera vez y los guarda solo en el celular. La clave de la IA tampoco va en el código: ella la pega en Ajustes. Tiendas, frutas, presupuesto y días de gym son valores por defecto que se editan en Ajustes.

## Etapas de construcción

Claude Code la construye en 3 etapas, más una cuarta opcional con IA. Al final de cada una, la usuaria la prueba en el celular y da el visto bueno antes de seguir.

**Etapa 1 · Base que ya sirve**

- Diseño pastel, mascotas, letras, sonidos y barra de navegación.
- Primer inicio: nombre, peso aproximado (opcional), metas de peso (opcionales), estatura, medidas, foto de inicio (opcional), días de gym, utensilios, seguimiento de dolor y pesadez de piernas (sí o no) y frutas que no le gustan.
- Almacenamiento persistente y copia de seguridad.
- Tabla de unos 250 ingredientes, despensa y utensilios.
- Mínimo 70 recetas, de ellas 30 antojos con las 10 crispetas y 8 postres lácteos.
- "¿Qué puedo hacer ya?" y Antojos con el modo Tengo antojo.
- Hoy con registro de comidas, Preguntar calorías, anillos de calorías y proteína, y agua.

**Etapa 2 · Plan del día y compras**

- Mínimo 150 recetas, de ellas 60 antojos y 12 sopas aguadas.
- Plan automático del día con el botón Cambiar, y la tarjeta ¿Entrenas hoy? que ajusta la meta (2.100, 2.300 o 2.500 kcal).
- Ayuno intermitente opcional, con sus escalones y reglas.
- Guía de proteínas ordenada por precio por gramo de proteína.
- Compras: presupuesto del mes, compra del 15, compra inicial, tiendas e historial.
- Suplementos: horarios, revisión de distancias y fecha en que se acaba cada frasco.

**Etapa 3 · Entreno y progreso**

- Entreno como notas editables por tipo de día (A, B, C y D), semana editable, videos, informe quincenal, doble progresión, semana suave y aviso de cambio de rutina.
- Gasto calórico aproximado de cada día, compensación suave con cardio después de un día de más y promedio de calorías de la semana.
- Automasaje linfático guiado, con sus señales de alarma.
- Chequeo del domingo, medidas, fotos lado a lado y gráficas.
- Fases con celebración, metas de peso, recálculo de metas del día, opciones cuando se estanca y logros.

**Etapa 4 · IA (opcional)**

- Ajustes → IA: activarla o apagarla, pegar o borrar la clave, aviso del nivel gratis y modelos.
- Recetas con lo que hay, ideas para un antojo y para la compra del 15, calorías de un plato que no esté en la tabla y otras preguntas de cocina.
- Buscar recetas virales y traer recetas desde un video o un link, también desde el menú Compartir de Android.
- Guardar en el recetario lo que le sirva, marcado como hecho con IA.

**Una etapa está lista cuando:**

- Se ve bien desde 360 px de ancho, sin scroll de lado.
- Funciona sin internet después de abrirla una vez.
- Los datos siguen ahí después de cerrar la app, reiniciar el celular y actualizar a una versión nueva.
- Se puede instalar desde Chrome en Android.
- Las calorías salen de la tabla de ingredientes y las pruebas pasan.
- Desde la etapa 2, el plan automático queda a menos de 100 kcal de la meta del día, con mínimo 110 g de proteína, y si el ayuno está activo todas las comidas caen dentro de la ventana.
- La compensación nunca pasa de la mitad de lo que se pasó, ni de 200 kcal extra por día, ni de 3 días, y nunca sugiere comer menos.
- Mientras baja de peso, ninguna meta del día ni opción de comida baja de 2.000.
- Sin la IA activada, la app no hace ninguna petición a internet; con ella, solo habla con Gemini y nunca le manda datos personales.
- Si ella apaga el sonido o la música, se respeta siempre.
- No hay datos personales en el repositorio.
- Todo el texto está en español colombiano, de tú y sin culpa.

## Paso a paso para publicarla

Esta parte es para ti, no para Claude Code. Se hace una sola vez; después, cada cambio es más corto. Para usar Claude Code necesitas un plan pago de Claude (Pro o superior).

1. **Crea tu cuenta de GitHub** en [github.com](https://github.com) desde Chrome. Es gratis. Confirma tu correo cuando te lo pida, porque sin eso la página no se publica. Tu nombre de usuario va a quedar en el link de la app, así que si prefieres, elige uno sin tu nombre completo.
2. **Crea el repositorio**, que es la carpeta del proyecto: abre [github.com/new](https://github.com/new), ponle de nombre `mi-plan`, deja la visibilidad en **Public**, activa la opción de agregar un **README** y toca **Create repository**.
3. **Sube la especificación:** descarga el archivo `SPEC.md` que te mandé en el chat. En tu repositorio toca **Add file** → **Upload files**, elige `SPEC.md` y toca **Commit changes**.
4. **Abre Claude Code:** en la app de Claude, pestaña **Code** (o [claude.ai/code](https://claude.ai/code) en el navegador). Conecta tu cuenta de GitHub cuando te lo pida, acepta los permisos y elige el repositorio `mi-plan`.
5. **Pega el mensaje** de la sección siguiente y envíalo. Claude Code trabaja solo y puede tardar un buen rato.
6. **Acepta los cambios:** cuando termine, toca **Create PR**. Abre ese pull request en GitHub (desde el link que te da Claude Code o en la pestaña **Pull requests** de tu repositorio) y toca **Merge pull request** → **Confirm merge**.
7. **Publica la app (solo la primera vez):** en tu repositorio ve a **Settings** → **Pages**. En *Build and deployment* elige **Deploy from a branch**, la rama **main** y la carpeta **/docs**, y toca **Save**. Puede tardar hasta 10 minutos en aparecer.
8. **Instálala:** abre `https://TU-USUARIO.github.io/mi-plan/` en Chrome → ⋮ → **Instalar app** (o **Agregar a la pantalla principal**). De ahí en adelante, ábrela desde el ícono.
9. **Para seguir con la etapa 2, 3 o 4:** abre una conversación nueva de Claude Code con el mismo repositorio y escribe: "Lee SPEC.md y PROGRESO.md y sigue con la etapa 2". Repite el paso 6. Cuando la app muestre "Hay una versión nueva", toca actualizar. Tus datos no se borran.
10. **Copia de seguridad:** cada 2 semanas, en Ajustes, guarda una copia y mándatela por WhatsApp o Drive. Hazlo siempre antes de borrar datos de Chrome, desinstalar la app o cambiar de celular.
11. **Activa la IA (cuando esté lista la etapa 4):** entra a [aistudio.google.com](https://aistudio.google.com) con tu cuenta de Google, crea una clave (API key) y cópiala. En la app ve a Ajustes → IA, pégala y actívala. No se la compartas a nadie; si se te filtra, bórrala en AI Studio y crea otra.

**Si algo se traba:** si no ves un botón en GitHub, en Chrome toca ⋮ → **Sitio de escritorio**. Si sale un error, cópialo o tómale captura y pégaselo a Claude Code.
