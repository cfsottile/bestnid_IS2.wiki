# Gestión de riesgos - BestNid

## ToDo
- Generar tabla de riesgos

## Identificación de riesgos
#### Mediante el machete
**- Los desarrolladores no tienen el conjunto adecuado de habilidades**
**- El equipo no tiene experiencia con la tecnología que se usará**

#### Mediante brainstorming
**- Se enferma un integrante**

**- Un integrante reduce sus horas de dedicación al proyecto por motivos personales.**

**- Un integrante abandona el proyecto**

**- La base de datos pierde datos recientes por un fallo eléctrico**

**- Se pierden datos del software por un fallo de software/hardware**

**- Se pierden documentos del desarrollo del software por un fallo de software/hardware**

**- Se destruyen equipos de hardware por motivos imprevistos.**

**- La empresa cliente se funde**

**- Las tecnologías utilizadas se vuelven obsoletas durante el desarrollo**

**- El diseño de software resulta poco flexible y/o extensible.**

**- La GUI es rechazada por el cliente.**

**- La empresa cliente decide que no es rentable continuar con el proyecto.**

**- No alcanzan las reuniones con los clientes**


#### Basándose en la experiencia
**- Mala comunicación con el cliente**

**- Cambios en los requerimientos de parte del cliente**

#### Analizando categorías

#### Analizando clasificación según secciones
- Tecnología
	- Los recursos no son suficientes para realizar las pruebas necesarias (testeo) 
- Herramientas
- Personas

	**- Un integrante abandona el proyecto**
- Requerimientos
- Organizacionales
- Estimación

	**- La cantidad de usuarios crece más de lo esperado, superando la cantidad máxima de usuarios conectados al mismo tiempo (1000 por segundo)**

    **- El tiempo estimado no alcanza**
    
#### Quitados
- El presupuesto no cubre el proyecto
- Corte de luz

## Análisis
#### Escala de probabilidades

- Muy improbable -> < 10%
- Improbable -> 10% - 25%
- Moderado -> 25% - 50%
- Probable -> 50% - 75%
- Muy probable -> > 75%

#### Escala de impacto

- **1 - Catastrófico**: provocaría la cancelación del proyecto.
- **2 - Serio**: provocaría reducción importante de rendimiento, retrasos en los plazos de entrega y/o gran incremento del costo.
- **3 - Tolerable**: reducción de rendimiento, retrasos en los plazos, incrementos en el costo, pero todos de menor envergadura.
- **4 - Insignificante**: muy poca afectación sobre el proyecto.

***
#### Riesgos Preeliminares

##### Capacitación deficiente
- Probabilidad: 30%
- Impacto: 3
- Encargado: Iron

##### El tiempo estimado no alcanza
- Probabilidad: 0,7
    - Motivo: falta de experiencia al momento de estimar o epoca de parciales
- Impacto: 2
    - Motivo: implicaría importantes retrasos en los plazos de entrega e incrementos en los costos.
- Encargado: Cristian

##### Un integrante reduce sus horas de dedicación al proyecto por motivos personales.
- Probabilidad: 25%
    - Motivo: Los integrantes del equipo al trabajar, se tratan de no llevar problemas personales y trabajar con normalidad
- Impacto: 3
    - Motivo: Puede llevarse adelante con el apoyo del equipo en conjunto 
- Encargado: Aparicio Natalia

##### Un integrante abandona el proyecto
- Probabilidad: %5
    - Motivo: Los integrantes del equipo se conocen y estan comprometidos con el proyecto
- Impacto: 2
    - Motivo: La falta de un integrante baja la velocidad de trabajo, y pone en peligro los plazos del proyecto.
- Encargado: Aparicio Natalia

##### Reducción de Dedicación
- Probabilidad: 50%
    - Motivo: La cantidad de tareas y responsabilidades ajenas al proyecto del los integrantes fluctúa a través del tiempo, pudiendo haber tiempos en que el esfuerzo general sea mas bajo de lo previsto
- Impacto: 2/3
    - Motivo: Debido a la sobrecarga de responsabilidades ajenas al proyecto de los integrantes del equipo, la productividad del mismo se verá afectada, pudiendo impactar en las fechas de entrega y/o en la calidad del producto
- Encargado: Ignacio Nicolas Babbini

##### Inexperiencia con el dominio del Producto
- Probabilidad: 40%
    - Motivo: El equipo no es experimentado con el dominio del producto en desarrollo
- Impacto: 3/4
    - Motivo: Dada la inexperiencia en el dominio, el equipo deberá utilizar tiempo de desarrollo en la investigación del mismo, también dando a lugar a pasar por alto requerimientos o aspectos influyentes en el producto
- Encargado: Ignacio Nicolas Babbini

##### Requerimientos Volátiles
- Probabilidad: 80%
    - Motivo: Dado el modelo de proceso y la naturaleza del producto, los requerimientos del mismo son propensos a cambiar rápidamente con el paso del tiempo
- Impacto: 2
    - Motivo: Dependiendo de la complejidad de dichos cambios, reflejarlos en el código puede llevar un tiempo y esfuerzo considerable, dando lugar a retrasos o incrementos en los gastos
- Encargado: Ignacio Nicolas Babbini

##### Cancelación del Proyecto
- Probabilidad: 5%
    - Motivo: La empresa cliente decide descontinuar el proyecto por alguna inconformidad, ya sea por el presupuesto, los tiempos acordados, el diseño de la aplicación, etc.
- Impacto: 1
    - Motivo: Se termina el proyecto.
- Encargado: Ignacio Nicolas Babbini

##### El uso del producto exede lo previsto
- Probabilidad: 40%
    - Motivo: Dado que el producto es una aplicacion de acceso gratuito y rapido, es de esperar que la aplicacion tenga exito y su base de usuarios incremente rapidamente
- Impacto: 3
    - Motivo: Se debe planifico con cuidado teniendo en cuenta este posible crecimiento, de manera que soporte mas usuario de lo estimado o que el incremento de las capacidades del producto flexible
- Encargado: Ignacio Nicolas Babbini

##### Se enferma gravemente un integrante
- Probabilidad: 5%
    - Motivo: la probabilidad de que se enferme un adulto joven saludable como los integrantes es baja.
- Impacto: 2
    - Motivo: la falta prologanda de un integrante afectaría el ritmo de desarrollo, incrementando el tiempo necesario y generando retrasos en los plazos de entrega
- Encargado: Cristian

##### La empresa cliente se funde
- Probabilidad: 2%
    - Motivo: la situación de la empresa cliente es estable.
- Impacto: 1
    - Motivo: sin un cliente que soporte el desarrollo, el proyecto se cancelaría.
- Encargado: 

##### Se pierden datos del software por un fallo de software/hardware
- Probabilidad: 5%
    - Motivo: El equipo tiene un buen mantenimiento.
- Impacto: 3
    - Motivo: Se puede perder parte de un equipo o informacion
- Encargado: Aparicio Natalia

##### La base de datos pierde datos recientes por un fallo eléctrico
- Probabilidad: 5%
    - Motivo: En la ciudad donde se encuentra la oficina no son recurrentes los cortes de luz
- Impacto: 3
    - Motivo: Se puede manejar estos sucesos para no sean graves
- Encargado: Aparicio Natalia


##### Las tecnologías utilizadas se vuelven obsoletas durante el desarrollo
- Probabilidad: 10%
    - Motivo: el proyecto no es tan largo como para que las tecnologías se vuelvan obsoletas
- Impacto: 2
    - Motivo: implicaría cambiar la tecnología de desarrollo
- Encargado: Cristian

##### Los desarrolladores no tienen el conjunto adecuado de habilidades
- Probabilidad: 50%
    - Motivo: Los desarrolladores son novatos
- Impacto: 3
    - Motivo: Se puede motivar al equipo a aprender, hacer cursos, de nuevos lenguajes, herramientras y plataformas para el crecimiento de la empresa.
- Encargado: Aparicio Natalia

##### No alcanzan las reuniones con los clientes
- Probabilidad: 30%
    - Motivo: Feriados y dias no laborales en medio
- Impacto: 3
    - Motivo: Se puede reorganizar y hacer mas reuniones, sin perder tantos dias
- Encargado: Aparicio Natalia


##### El equipo no tiene experiencia con la tecnología que se usará
- Probabilidad: 100%
    - Motivo: 
- Impacto:
    - Motivo: 
- Encargado: 

##### El diseño de software resulta poco flexible y/o extensible (si lo hacemos con PHP) 
- Probabilidad: 70%
    - Motivo: el equipo desconoce la forma de aplicar los principios del diseño flexible en PHP.
- Impacto: 2
    - Motivo: los cambios solicitados requerirían mucho esfuerzo.
- Encargado: Cristian

##### El diseño de software resulta poco flexible y/o extensible (si lo hacemos con Smalltalk) 
- Probabilidad: 20%
    - Motivo: el equipo se siente familiarizado con la aplicación del diseño flexible en el lenguaje.
- Impacto: 3
    - Motivo: el modelo generado no presentaría grandes inconvenientes frente a los cambios.
- Encargado: Cristian

##### Mala comunicación con el cliente
- Probabilidad: 40%
    - Motivo: Lenguaje ambiguo y no se concreta con un acta lo hablado
- Impacto: 3
    - Motivo: Puede solucionarse hablando mas claro, y siendo mas conciso en el momento de la entrevista. Puede ocacionar una mala elicitacion de requirimientos
- Encargado: Aparicio Natalia

##### La GUI es rechazada por el cliente (si lo hacemos con PHP)
- Probabilidad: 25%
    - Motivo: es probable que el cliente requiera modificaciones, pero no que rechace por completo el modelo.
- Impacto: 3
    - Motivo: si bien el equipo no tiene experiencia en diseño de interfaces, se pueden usar plantillas.
- Encargado: Cristian

##### La GUI es rechazada por el cliente (si lo hacemos con Smalltalk)
- Probabilidad: 60%
    - Motivo: las GUI no son muy estéticas en el lenguaje utilizado.
- Impacto: 2
    - Motivo: el equipo desconoce cómo generar GUI para el lenguaje en cuestión.
- Encargado: Cristian

##### Se pierde una cantidad no muy grande de archivos del desarrollo por fallos de software/hardware
- Probabilidad: 75%
    - Motivo: el software puede fallar.
- Impacto: 3
    - Motivo: generará un retraso, ya que deberá volver a hacerse lo que se perdió, pero no será muy grave ya que no se perdieron tantos datos.
- Encargado: Cristian

##### Se pierde una gran cantidad de archivos del desarrollo por fallos de software/hardware
- Probabilidad: 5%
    - Motivo: las tecnologías y equipos utilizados son confiables.
- Impacto: 2
    - Motivo: una gran parte del proyecto deberá volver a hacerse o documentarse, los tiempos se verán incrementados y los plazos superados.
- Encargado: Cristian

##### Se destruyen equipos de hardware por motivos accidentales y/o ambientales (por ejemplo, incendios, terremotos, inundaciones)
- Categoría: negocio.
- Probabilidad: 10%
    - Motivo: estos accidentes son poco probables.
- Impacto: 2
    - Motivo: habría que gastar en reponer los equipos.
- Encargado: Cristian