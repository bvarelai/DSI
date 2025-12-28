# Calidad y métricas en la ingenieria de software
## El significado de la calidad
- Calidad en terminos de categorias tales como fiabilidad, estabilidad, portabilidad.
- Calidad en terminos de cuánto la aplicación cambia el mundo para mejor
- Calidad en términos de cuánto se sigue el proceso o
qué tan bien se prueba el producto
- Necesidad de un significado consistente dentro de una organización o
proyecto
- Definición 1: Cuanto más se ajuste un producto de software a sus requisitos, mayor será su calidad.
- Definición 2: Cuanto más se ajuste un producto de software a sus requisitos, **y estos a los deseos y necesidades de sus clientes**, mayor será su calidad
- **ISO 8402 (1986):** El conjunto de características de un producto o servicio que influyen en su capacidad para satisfacer necesidades, ya sean declaradas o implícitas.
- **Posteriormente, en 1994:** El conjunto de características de una entidad que influyen en su capacidad para satisfacer necesidades, ya sean declaradas o implícitas.
- **Pressman (1997)**: Conformidad con los requisitos funcionales y de rendimiento explícitamente establecidos; los estándares de desarrollo explícitamente documentados; y las características implícitas que se esperan de todo software desarrollado profesionalmente.
## Defectos
- Un defecto es una desviación de los requisitos, independientemente de si estos se han redactado cuidadosamente. Pueden introducirse en cualquier etapa del proceso de desarrollo. Un objetivo fundamental de la ingeniería de software es identificar y eliminar tantos defectos como sea posible, lo antes posible.
## Verficación y validación
- Verificación: cada paso del proceso de desarrollo se realiza correctamente. Por ejemplo: "¿El código implementa completamente el diseño?" (Proceso interno).
- Validación: cada artefacto producido cumple con los requisitos especificados en las fases anteriores (Proceso externo, aceptación de las partes interesadas).
¿Estamos construyendo el producto correctamente o estamos construyendo el producto correcto?
## Planificación de la calidad
- Los procesos de software ágiles priorizan el logro de la calidad mediante la interacción continua con el cliente en persona, la implementación temprana y las pruebas continuas y acumulativas.
- Estándares para procesos de software y calidad (p. ej., el Plan de Garantía de Calidad del Software, IEEE).
## Métricas de calidad
- Métricas: medidas numéricas que cuantifican el grado en que un software o un proceso posee un atributo determinado.
- Ejemplos: "defectos por cada mil líneas de código", "tamaño promedio del módulo de software", "tiempo medio hasta el fallo", "número total de problemas del cliente", "satisfacción del cliente en una escala del 1 al 5".
- Se pueden recopilar y analizar a lo largo del ciclo de vida del software y ayudan a determinar el nivel de calidad. (Otras métricas se relacionan con los plazos, los costes, el progreso, la mejora de procesos, el tamaño y la complejidad, etc.).
## Las metas del diseño de software
- Suficiencia: Cumple con los requisitos
- Comprensibilidad: Comprensión del público objetivo
- Modularidad: División en partes bien definidas
- Cohesión: Agrupación de elementos con ideas afines
- Acoplamiento: Organización para minimizar la dependencia entre elementos
- Robustez: Admite diversas entradas
- Flexibilidad: Soporta cambios
- Reutilizabilidad: Permite reutilizar parte del diseño e implementación
- Ocultación de información: Oculta los componentes internos del módulo
- Eficiencia: Se ejecuta en un tiempo y espacio aceptables
- Fiabilidad: Se ejecuta con una tasa de fallos aceptable
## Calidad del diseño y métricas
- Un conjunto de requisitos puede ser satisfecho por varios diseños posibles.
- Deberíamos poder comparar la calidad de los diseños candidatos.
## Grado de comprensibilidad, cohesión y acoplamiento
- Los tres conceptos están muy relacionados.
- Si el diseño es una herramienta de comunicación, debe ser simple y comprensible.
- Ejemplos de métricas:
    - Fan-in de un componente: número de componentes que lo referencian.
    - Fan-out de un componente: número de componentes a los que hace referencia.
## Grado de suficiencia
- Mide la facilidad con la que un diseño se adapta a estos requisitos.
- Métrica: % de requisitos detallados claramente adaptados por el diseño.
- Se requiere una descripción y clasificación detallada de los requisitos. 
## Grado de robustez
- Los requisitos explícitos de robustez se miden con la métrica de calidad de suficiencia.
- Una métrica más genérica de robustez puede definirse como la frecuencia con la que la aplicación reacciona de forma ideal a entradas anómalas y su capacidad de recuperación ante entradas erróneas o imprevistas.       
- Las pruebas de usuario y las pruebas de funcionalidad automáticas pueden ser una herramienta para aumentar la robustez.
## Grado de flexibilidad
- La flexibilidad puede tener un precio en términos de tiempo de diseño, desarrollo y mantenimiento.
- La programación ágil busca diseños que satisfagan los requisitos y nada más.
- Para medir la flexibilidad, se puede contar el número de niveles de herencia de clases y patrones de diseño.
- La extensibilidad es una faceta de la flexibilidad: podemos definir requisitos hipotéticos y ver cómo el diseño los gestionaría.
## Grado de reutilización
- Compensación entre la reutilización y las prioridades del proyecto actual
- Características de una clase o componente reutilizable:
    - Suficientemente abstracto para una amplia cobertura
    - Suficientemente específico para ser útil
    - Interfaces parametrizadas (pero limitadas)
- Las métricas para estas tres características se pueden definir y medir a lo largo del ciclo de vida del proyecto.
## Grado de eficiencia
- Eficiencia temporal vs. espacial
- Tiempo: pruebas de rendimiento, evaluación comparativa, seguimiento con medidas (diagramas de secuencia temporizada).
- Espacio (memoria, uso del disco): análisis de operaciones de escritura, creación de perfiles, revisión de diseños para archivado o purga periódica.
## Grado de fiabilidad
- Buscamos los puntos donde la aplicación tiene mayor probabilidad de fallar.
- Puede investigarse a nivel de diseño abstracto (clase que se relaciona con muchas otras clases, varios niveles de jerarquía, diagrama de estados con cuellos de botella) o a nivel de código (centrado en probar el sistema intensivamente).