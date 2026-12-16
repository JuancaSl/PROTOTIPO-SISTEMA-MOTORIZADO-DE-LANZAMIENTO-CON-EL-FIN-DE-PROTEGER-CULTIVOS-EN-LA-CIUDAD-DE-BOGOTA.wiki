# 1. Problemática

Los mecanismos de lanzamiento convencionales requieren, generalmente, intervención manual para realizar cada operación, lo que limita la posibilidad de automatizar y controlar de manera precisa sus movimientos. Además, la repetición manual de los ciclos puede generar variaciones en la ejecución y dificultar el seguimiento de los lanzamientos realizados.

Ante esta situación, surge la necesidad de desarrollar un sistema automatizado que permita controlar los movimientos de una catapulta mediante componentes electrónicos y mecánicos, reduciendo la intervención del usuario y facilitando la ejecución de ciclos de lanzamiento de manera controlada.

# 2. Objetivos

## Objetivo general

Diseñar e implementar una catapulta automatizada mediante un microcontrolador ESP32 y servomotores, incorporando una interfaz web que permita controlar su funcionamiento de forma inalámbrica y supervisar los ciclos de lanzamiento.

## Objetivos específicos

- Diseñar y construir la estructura mecánica de la catapulta.
- Implementar un sistema electrónico basado en el microcontrolador ESP32.
- Integrar y controlar los servomotores encargados de ejecutar los movimientos del mecanismo.
- Desarrollar una interfaz web para controlar el sistema mediante comandos de inicio y detención.
- Implementar un contador que registre la cantidad de lanzamientos realizados.
- Programar la secuencia de movimientos de los actuadores para automatizar el proceso de lanzamiento.
- Realizar pruebas de funcionamiento para verificar la estabilidad y repetibilidad del sistema.

# 3. Alcance

El proyecto contempla el desarrollo de un prototipo funcional de catapulta automatizada, integrando componentes electrónicos, mecánicos y de programación.

El sistema incluye:

- **Controlador ESP32:** encargado de procesar las instrucciones y coordinar el funcionamiento del dispositivo.
- **Servomotores:** responsables de ejecutar los movimientos mecánicos necesarios para realizar el ciclo de lanzamiento.
- **Interfaz web:** permite controlar el funcionamiento de la catapulta de manera inalámbrica.
- **Control de operación:** incorpora botones para iniciar y detener el mecanismo.
- **Contador de lanzamientos:** permite visualizar la cantidad de ciclos ejecutados durante el funcionamiento.
- **Sistema automatizado:** coordina los movimientos de los servomotores mediante una secuencia programada.

El alcance se limita al diseño, construcción, programación e implementación del prototipo, así como a las pruebas necesarias para comprobar su funcionamiento. No contempla, por el momento, la implementación de sistemas industriales ni mecanismos de lanzamiento de gran escala.

# 4. Roadmap (Hoja de ruta)

El desarrollo del proyecto se organiza en las siguientes etapas:

- [x] **Fase 1. Planeación y diseño:** definición del funcionamiento general de la catapulta, selección de componentes electrónicos y planteamiento del sistema mecánico.
- [x] **Fase 2. Configuración del ESP32:** instalación del entorno de desarrollo y configuración del microcontrolador para controlar los servomotores.
- [x] **Fase 3. Control de servomotores:** programación de los movimientos individuales y configuración de las secuencias de operación.
- [x] **Fase 4. Desarrollo de la interfaz web:** creación de una página web para controlar el dispositivo de forma inalámbrica.
- [x] **Fase 5. Integración del sistema:** conexión del controlador, los servomotores y la interfaz web.
- [x] **Fase 6. Control de operación:** implementación de las funciones de inicio, detención y contador de lanzamientos.
- [ ] **Fase 7. Pruebas y ajustes:** evaluación del funcionamiento general, corrección de errores y optimización de los movimientos.
- [ ] **Fase 8. Documentación final:** elaboración de la documentación técnica, registro de resultados y presentación del proyecto.