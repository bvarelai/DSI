# Introducción al Diseño de software
## Por que importa el diseño de sotfware ?
- El software es ambiguo
- Sirve como un camino para mejorar la calidad y corrección
- Desajuste entre importancia y calidad
## Dificultades en el diseño de software
- Complejidad : Se traduce en un desarrollo dificil y una comunicación, mantenimiento y gestión complejas.
- Conformidad : El software debe cumplir con los estandares impuestos por otros componenentes o organismos.
- Variabilidad : El software necesita cambios constantes y periodos de mantenimiento, aunque se percibe como que es facil de cambiar.
- Invisibilidad : Todos es abstracto, la comunicacion es dificil y es dificil lidiar con inconsistencias y ambiguedades.
## Que es el diseño de software ?
- Es la resolución de problemas mediante abstracción, incluyendo el diseño del producto (díseño arquitectónico, alto nivel) y el diseño en detalle e implementación.
- Problemas: Incorrecto, Incosistencias en el diseño, ambiguedad en el diseño, falta de extensibilidad, falta de mantenibilidad.
- El diseño es vital en el desarrollo de software, aunque enseñarlo y aprenderlo es dificil. No existe una solucion correcta.
- Existen modelos de ciclo de vida como el cascada (Requirements -> Analysis -> Design ->Implementation -> Testing) el incremental (que es agil)
- Hay aspectos importantes como el coste limitado, cumplimiento de plazos y la separación del analisis con la codificacion y pruebas
- Afecta las nuevas herramientas basadas en LLM a los desarrolladores
# Principios SOLID
## Resposabilidad única (**S**ingle responsibility)
- Haz una sola cosa, pero hazla bien.
- Una clase solo tiene una razón para cambiar.
 
![alt text](image.png)

![alt text](image-1.png)
## Principio de abierto-cerrado (**O**pen-closed principle)
- Permitir (estar abiertos) la extension, pero (estar cerrados) no la modificación.
 
![alt text](image-2.png)

![alt text](image-3.png)

![alt text](image-4.png)
- No es posible cerrar clases ante ningún tipo de cambio. El diseñador debe elegir los tipos de cambios ante los cuales cerrar. (Los cuadrados deben dibujarse antes que los círculos ==> Política de ordenamiento.)

![alt text](image-5.png)
## Principio de sustitucion de Liskov(**L**iskov substitution principle)
- Una clase debe encajar donde la superclase encaje.
 
![alt text](image-6.png)  

![alt text](image-7.png)
## Segregación de interfaces (**I**nterface segregation)
- Tener varias interfaces especificas, no solamente una.

![alt text](image-8.png)

![alt text](image-9.png)  
## Inversión de dependencia (**D**ependency inversion)
- Depender de abstracciones, no de implementaciones.

![alt text](image-10.png)

![alt text](image-11.png)
