-------------------------
Diagrama tecnológico
-------------------------
<img width="2720" height="2160" alt="Modelo Canva" src="https://github.com/user-attachments/assets/989e0493-1dd0-486f-a443-b19a68e5e460" />
# 5. Flujo general del proyecto

El funcionamiento de la catapulta automatizada se desarrolla mediante una secuencia de etapas coordinadas por el microcontrolador ESP32. El proceso inicia cuando el usuario accede a la interfaz web y envía la instrucción de inicio. Posteriormente, el ESP32 procesa la orden y activa los servomotores de acuerdo con la secuencia de movimientos programada.

El sistema coordina los movimientos de los actuadores para ejecutar el mecanismo de lanzamiento. Una vez completado el ciclo, los servomotores regresan a sus posiciones iniciales y se incrementa el contador de lanzamientos en la interfaz web. Este proceso puede repetirse mientras el usuario mantenga el sistema en funcionamiento.

En caso de recibir una instrucción de detención, el sistema interrumpe la secuencia de operación y ejecuta el retorno de los servomotores a sus posiciones iniciales.

### Secuencia de funcionamiento

1. Encendido y alimentación del sistema.
2. Inicialización del microcontrolador ESP32.
3. Conexión y acceso a la interfaz web.
4. Envío de la instrucción de inicio.
5. Activación y movimiento coordinado de los servomotores.
6. Ejecución del mecanismo de lanzamiento.
7. Retorno de los servomotores a sus posiciones iniciales.
8. Actualización del contador de lanzamientos.
9. Repetición del ciclo o detención del sistema.

# 6. Primera experiencia: Control individual de servomotores

Durante la primera experiencia se realizó la familiarización con el microcontrolador ESP32 y los servomotores, con el propósito de comprender su funcionamiento y establecer una comunicación adecuada entre los componentes electrónicos.

Se desarrollaron diferentes pruebas de programación para controlar individualmente los servomotores, modificando sus ángulos de posición y evaluando sus movimientos. Se trabajó con instrucciones para establecer posiciones específicas, realizar desplazamientos progresivos y ejecutar secuencias de movimiento.

Esta etapa permitió identificar las características de funcionamiento de los actuadores, comprender la configuración de sus pines de conexión y reconocer la importancia de una alimentación eléctrica adecuada para garantizar su estabilidad.

Como resultado, se logró establecer una base funcional para controlar los servomotores desde el ESP32, lo que permitió avanzar hacia la integración de varios actuadores en un mismo sistema.

# 7. Segunda experiencia: Automatización y control mediante interfaz web

En la segunda experiencia se avanzó hacia la integración de los componentes electrónicos y el desarrollo de un sistema automatizado de control para la catapulta.

Se implementó una programación capaz de coordinar los movimientos de varios servomotores, estableciendo una secuencia de funcionamiento que permite ejecutar los diferentes movimientos necesarios para realizar un lanzamiento.

Adicionalmente, se desarrolló una interfaz web que permite al usuario interactuar con el sistema de manera inalámbrica. Esta interfaz incorpora botones de inicio y detención, así como un contador denominado "Número de lanzamientos", encargado de registrar los ciclos ejecutados.

Durante esta etapa se realizaron ajustes en la programación para mejorar la sincronización de los servomotores, controlar el retorno a las posiciones iniciales y optimizar la respuesta del sistema ante las instrucciones enviadas desde la interfaz.

Esta experiencia permitió integrar conocimientos de programación, electrónica, comunicación inalámbrica y automatización en el desarrollo de un prototipo funcional.

# 8. Impacto ambiental

El desarrollo de la catapulta automatizada presenta un impacto ambiental asociado principalmente al uso de componentes electrónicos, materiales para la construcción de la estructura mecánica y consumo de energía eléctrica durante su funcionamiento.

Entre los principales aspectos ambientales identificados se encuentran:

- **Consumo energético:** el funcionamiento del ESP32 y los servomotores requiere energía eléctrica.
- **Residuos electrónicos:** los componentes electrónicos, cables y conexiones pueden convertirse en residuos al finalizar su vida útil.
- **Uso de materiales:** la fabricación de la estructura mecánica implica el consumo de materiales que pueden generar residuos durante su construcción.
- **Desgaste de componentes:** el uso repetitivo de los servomotores y elementos mecánicos puede ocasionar la necesidad de reemplazar piezas.

Aunque se trata de un prototipo de pequeña escala, es importante considerar prácticas responsables durante su construcción, utilización y disposición final.

# 9. Acciones de mitigación ambiental

Con el propósito de reducir los posibles impactos ambientales derivados del desarrollo y funcionamiento del proyecto, se plantean las siguientes acciones:

- **Optimización del consumo energético:** utilizar fuentes de alimentación adecuadas y evitar mantener el sistema encendido cuando no se encuentre en funcionamiento.
- **Reutilización de materiales:** aprovechar materiales disponibles y reutilizables para la construcción de la estructura mecánica.
- **Gestión de residuos electrónicos:** separar y disponer adecuadamente los componentes electrónicos que hayan cumplido su vida útil, evitando desecharlos junto con los residuos ordinarios.
- **Mantenimiento preventivo:** realizar revisiones periódicas de los servomotores, conexiones y elementos mecánicos para prolongar su vida útil.
- **Reducción de desperdicios:** planificar los materiales y componentes necesarios antes de realizar modificaciones o construir nuevas piezas.
- **Uso responsable de los componentes:** evitar sobrecargas eléctricas y condiciones de funcionamiento que puedan ocasionar daños prematuros en los dispositivos.

Estas medidas buscan promover el desarrollo de proyectos electrónicos bajo principios de eficiencia energética, aprovechamiento de recursos y responsabilidad ambiental.