## Pros y contras de las herramientas utilizadas 
## Kraken

### Ventajas:
- Sintaxis de las pruebas clara y fácil de entender.
- Lenguaje natural que permite una mayor accesibilidad y entendimiento.
- Facilita la colaboración entre equipos al ser entendible para personas con y sin experiencia técnica.
- Permite la automatización de pruebas, lo que puede mejorar la eficiencia a largo plazo.
- Capacidad para realizar pruebas tanto en aplicaciones web como móviles, asegurando una amplia compatibilidad.

### Desventajas:
- Requiere una inversión significativa de tiempo para la instalación y la configuración inicial.
- Los tiempos de ejecución de las pruebas es en algunos casos bastante demorados.
- Posee poca documentación, lo que puede dificultar el aprendizaje y la resolución de problemas.
- Puede requerir conocimientos adicionales o herramientas complementarias para una integración completa con otros sistemas.
- La comunidad de usuarios puede ser pequeña, lo que a veces resulta en menos apoyo y recursos compartidos por otros usuarios.

## Playwright

### Ventajas:
- Permite el soporte multi-navegador ya que es compatible con varios navegadores, incluyendo Chromium, Firefox y WebKit, lo que permite realizar pruebas de compatibilidad en diferentes entornos de navegador.
- Ofrece un conjunto amplio de funciones para interactuar con elementos de la página.
- Permite ejecutar las pruebas en segundo plano, lo que facilita la integración con sistemas de CI/CD y la automatización en entornos de desarrollo.

### Desventajas:
- Para usuarios nuevos, puede haber una curva de aprendizaje al principio, especialmente si no están familiarizados con conceptos de automatización de pruebas y JavaScript.
- Puede requerir más recursos en comparación con herramientas más ligeras, lo que podría ser un problema en sistemas con limitaciones de recursos.
- Aunque Playwright es robusto, aún puede haber problemas de compatibilidad con algunos sitios web o inestabilidades, especialmente cuando se trabaja con versiones tempranas de la herramienta.
- Puede haber algunos pasos adicionales en la instalación y configuración, dependiendo del entorno y las necesidades específicas del proyecto.
Documentación en desarrollo.

## ResembleJs

### Ventajas:
- API muy sencilla de entender.
- Fácil de utilizar.
- Configuración completa con diversa variedad de opciones.
- Fácil de integrar con otras herramientas/frameworks.

### Desventajas:
- Autor del proyecto, no es muy activo por lo que se lanzan fixes muy pocas veces en el año.
- No provee una interfaz gráfica para visualizar los resultados de la comparación de las imágenes.
- No provee de una documentación detallada.


## BackstopJS

### Ventajas:
- Proporciona visualizaciones detalladas de las diferencias encontradas, ayudando a los equipos a comprender y abordar los problemas visuales
- Ofrece un buen informe en línea de comandos y en el navegador.
- Permite a los desarrolladores simular interacciones en las pruebas con Puppeteer.
- Activamente mantenido y de código abierto.

### Desventajas:
- La configuración inicial suele complejizarse, ya que está cuenta con una curva de aprendizaje algo elevada.
- Puede ser sensible a cambios visuales que no son necesariamente problemas, lo que puede generar falsos positivos.