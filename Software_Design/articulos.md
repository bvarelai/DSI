# Is Design Dead? 
- ¿Cómo afecta la agilidad al diseño? Fowler y su postura en esta historia. Punto intermedio.
## Diseño Planificado y Evolutivo
- Diseño evolutivo ==> el diseño del sistema crece a medida que el equipo realiza la implementación. En su uso común, un desastre. Sin diseño o con un diseño deficiente. Codificar y corregir es una pesadilla.
- Diseño Planificado ==> diseño inicial. Copiado de otras ramas de la ingeniería. Separación de diseño y codificación. UML. Pensamiento a largo plazo.
- Defecto 1 del diseño Planificado: Imposibilidad de considerar todos los problemas. Codificación en torno al diseño.
- Defecto 2 del diseño Planificado: Requisitos en constante cambio. Dificultad para preparar el diseño para el cambio.
- Fowler prefiere el diseño Planificado, pero comprende sus desafíos y problemas. Un punto intermedio podría ser una buena opción.
## Prácticas facilitadoras de XP
- XP promueve el diseño evolutivo.
- Problema histórico del diseño evolutivo: la curva de cambio.
- Curva de cambio: a medida que el proyecto avanza, se vuelve exponencialmente más costoso realizar cambios.
- XP aplana la curva de cambio con las siguientes prácticas facilitadoras:  
	● Pruebas  
	● Integración continua  
	● Refactorización  
- Por lo tanto, XP (ágil) PERMITE el uso de un diseño más evolutivo.
## El valor de la simplicidad
- XP aboga por el diseño simple (cuarta práctica facilitadora):  
	● "Haz lo más simple que pueda funcionar"   
	● "No lo vas a necesitar" (YAGNI)  
- Construyes/utilizas marcos flexibles la primera vez que necesitas esa funcionalidad, no antes.
- ¿Por qué? Dos razones: (1) Desincentivo económico; y (2) los diseños más simples son más fáciles de modificar.
- ¿Cuándo apostar por la simplicidad? Solo con XP (ágil), si reduces el costo del cambio (prácticas facilitadoras).
## ¿Qué es la simplicidad?
- En XPE, Kent ofrece cuatro criterios para un sistema simple. En orden (el más importante primero):  
	● Ejecuta todas las pruebas  
	● Sin duplicación  
	● Revela toda la intención  
	● Mínima cantidad de clases o métodos  
- Fowler: un punto intermedio entre esto y los diseños muy complejos. La complejidad puede ser útil y, de todos modos, con el tiempo se refactorizarán las cosas y se encontrará un buen equilibrio.
## ¿Refactorizar viola YAGNI?
- Refactorizar es necesario para mantener el diseño lo más simple posible, por lo que deberías refactorizar siempre que te des cuenta de que puedes simplificarlo.
- El diseño simple aprovecha las prácticas de XP y también es una práctica facilitadora (la cuarta para mantener la curva plana).
## Patrones y XP
- El mundo está lleno del legendario programador, recién salido de su primera lectura de GOF, que incluye dieciséis patrones en 32 líneas de código.
- Consejos de Fowler:  
	● Invierte tiempo en aprender sobre patrones.  
	● Concéntrate en cuándo aplicar el patrón (no demasiado pronto, necesitas saber si vale la pena pagar el precio).  
	● Concéntrate primero en cómo implementar el patrón en su forma más simple y luego añade complejidad (introdúcelo gradualmente).  
	● Si implementas un patrón y luego te das cuenta de que no cumple con su función, no tengas miedo de eliminarlo.  
## Desarrollando una Arquitectura
- Para Fowler, el término arquitectura transmite la noción de los elementos centrales del sistema, las piezas difíciles de modificar. Una base sobre la que se debe construir el resto.
- En el diseño evolutivo (XP), algunos creen que no es necesario crear una arquitectura desde el principio. Simplemente se codifican elementos simples y se refactorizan para convertirlos en otros más complejos.
- Fowler cree que se debería intentar identificar algunos aspectos de la arquitectura desde el principio, al menos los más claros, y cuando surjan dudas: YAGNI.
## UML and XP
- Algunos defensores de XP defendieron no usar diagramas.
- Consejos de Fowler:  
	 ● Flexibilidad; no se debe ser dogmático con respecto a los diagramas y UML.  
	 ● Mantenga los diagramas simples y útiles para la comunicación o la documentación.  
	 ● No para todos los casos de uso.  
	 ● Trate el diseño resultante como un boceto, no como un diseño final.  
	 ● Deseche los diagramas si ya no son útiles.  
	 ● Si los conserva, deben estar actualizados.  
## Sobre la metáfora
- Fowler no está de acuerdo con la propuesta de los XPers de usar metáforas para ayudar a modelar un sistema (por ejemplo, una nómina convertida en una cadena de montaje de una fábrica).
## ¿Quieres ser arquitecto de mayor?
- La evolución del término tradicional «arquitecto» hacia el rol más moderno de «coach», con mayor conexión con la programación.
- En lugar de un arquitecto que toma todas las decisiones importantes, tienes un coach que enseña a los desarrolladores a tomar decisiones importantes.
## Reversibilidad
- Si puedes cambiar tus decisiones fácilmente, significa que es menos importante acertar, lo que simplifica mucho tu vida. La consecuencia para el diseño evolutivo es que los diseñadores deben pensar en cómo evitar la irreversibilidad en sus decisiones.
- Importancia de los Sistemas de Control de Código para mitigar esto (¡Git!). Esto podría considerarse una quinta práctica facilitadora.
- Importancia de asegurar que los errores se detecten rápidamente.
- Importancia de probar el diseño para futuros cambios (por ejemplo, experimentando con cambios hipotéticos en los requisitos).
## La voluntad de diseñar
- Para funcionar, el diseño evolutivo necesita a alguien (no necesariamente a todos) en el equipo que tenga la determinación de garantizar que la calidad del diseño se mantenga alta. El/Los guardián(es) del diseño.
## Aspectos difíciles de refactorizar
- ¿Podemos usar la refactorización para abordar todas las decisiones de diseño?
- Ejemplo: internacionalización.
- Esto podría afectar la ordenación de historias e iteraciones. No solo se deben considerar razones comerciales.
## ¿Se está implementando el diseño?
- Si la base de código se vuelve más compleja y difícil de manejar, no se está implementando suficiente diseño (esto es difícil de medir).
- Recomendaciones de Flower:  
	● Escuchar a los técnicos. Si se quejan de la dificultad de realizar cambios.  
	● Vigilar la cantidad de código que se descarta. Un proyecto con una refactorización adecuada eliminará constantemente el código defectuoso.  
## ¿Ha muerto el diseño? 
- En absoluto, pero la naturaleza del diseño ha cambiado. El diseño XP busca las siguientes habilidades:  
	● Un deseo constante de mantener el código lo más claro y simple posible  
	● Habilidades de refactorización para poder realizar mejoras con confianza siempre que sea necesario  
	● Un buen conocimiento de patrones: no solo las soluciones, sino también saber cuándo usarlos y cómo evolucionar hacia ellos  
	● Diseñar con la vista puesta en los cambios futuros, sabiendo que las decisiones que se toman ahora tendrán que cambiarse en el futuro  
	● Saber cómo comunicar el diseño a quienes necesitan entenderlo, usando código, diagramas y, sobre todo, conversación.   
# What Is Software Design?
- Contexto: C++ y las técnicas orientadas a objetos están arrasando en el mundo.
- C++ se ha popularizado porque facilita el diseño de software y la programación simultánea.
- La industria del software ha creado falsos paralelismos con la ingeniería de hardware, pasando por alto algunos paralelismos perfectamente válidos.
- El objetivo final de cualquier actividad de ingeniería es algún tipo de documentación. Una vez finalizado el diseño, la documentación se entrega al equipo de fabricación.
- Comparación tradicional con los campos de la ingeniería:  
	Modelo -----------> Construcción del producto real  
	Arquitecto -------> Obrero de la construcción  
	Arquitecto de software ---> Programador  
- Conclusión habitual: El diseño de software no es tan riguroso como el de otros ingenieros.
- Reeves cambia esta perspectiva:  
	Modelo --------------------> Construcción del producto real  
	Diseño y codificación -----> Construcción y compilación del software (libre y automático)   
	Consecuencia: mejores herramientas para el diseño SON mejores herramientas para la programación o, por ejemplo, para las pruebas.   
	Por lo tanto ==> El diseño de software también es riguroso. Y deberíamos aspirar a herramientas de codificación aún mejores.   
	Por lo tanto ==> Los diferentes roles (arquitecto, diseñador, programador, tester) no tienen sentido.   
- El principal problema del desarrollo de software es que todo forma parte del proceso de diseño. La codificación es diseño, las pruebas y la depuración son parte del diseño, y lo que solemos llamar diseño de software sigue siendo parte del diseño. El software puede ser barato de desarrollar, pero su diseño es increíblemente caro.
- En última instancia, un diseño de software debe representarse en algún lenguaje de programación, y luego validarse y refinarse mediante un ciclo de compilación y prueba. Cualquier pretensión contraria es simplemente una tontería.
- En definitiva, los verdaderos avances en el desarrollo de software dependen de los avances en las técnicas de programación, lo que a su vez implica avances en los lenguajes de programación. C++ es uno de esos avances. Su popularidad se ha disparado porque es un lenguaje de programación convencional que facilita directamente un mejor diseño de software.