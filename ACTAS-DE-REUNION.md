ACTA DE REUNIÓN #1

Planeación y definición del proyecto

Fecha: 6 de abril
Modalidad: Presencial
Duración: 2 horas

Objetivo

Definir el problema a resolver, el enfoque del sistema IoT y organizar el desarrollo del proyecto.

Desarrollo

Durante esta reunión se analizaron los requerimientos del reto IoT, estableciendo como objetivo el desarrollo de un sistema de monitoreo ambiental basado en ESP32 con visualización en tiempo real mediante una interfaz web.

Se discutió la arquitectura general del sistema, incluyendo el uso de sensores (simulados o reales), la implementación de una red WLAN local y el desarrollo de un dashboard accesible desde dispositivos móviles.

Adicionalmente, se realizó la distribución de roles entre los integrantes del equipo, asignando responsabilidades en programación, diseño de interfaz, documentación y pruebas. Finalmente, se definió un cronograma de trabajo con fechas clave para el cumplimiento del proyecto.

Resultados
• Enfoque del proyecto definido
• Arquitectura inicial establecida
• Roles asignados
• Cronograma de trabajo definido

⸻

ACTA DE REUNIÓN #2

Desarrollo del sistema y configuración del ESP32

Fecha: 10 de abril
Modalidad: Presencial
Duración: 3 horas

Objetivo

Implementar la base del sistema en Arduino y configurar la conectividad WiFi del ESP32.

Desarrollo

Se inició la programación del sistema en el entorno de Arduino IDE, configurando correctamente el ESP32 como punto de acceso (WLAN). Se desarrollaron funciones para la lectura de variables (simuladas o sensores reales) y se implementó la lógica de fusión para determinar condiciones de alerta.

Se realizaron pruebas de comunicación entre el ESP32 y el navegador web mediante endpoints HTTP, verificando la correcta transmisión de datos en formato JSON.

Durante el proceso se presentaron inconvenientes relacionados con la conexión WiFi y configuración del entorno, los cuales fueron solucionados mediante ajustes en el código y validaciones técnicas.

Resultados
• Código base funcional
• Conectividad WiFi establecida
• Lectura de datos operativa
• API básica implementada

⸻

ACTA DE REUNIÓN #3

Desarrollo del dashboard web e integración del sistema

Fecha: 15 de abril
Modalidad: Presencial
Duración: 4 horas

Objetivo

Diseñar e integrar la interfaz web del sistema y completar la comunicación con el ESP32.

Desarrollo

Se desarrolló la interfaz web (dashboard) utilizando HTML, CSS y JavaScript, enfocándose en un diseño moderno, responsive y accesible desde dispositivos móviles. Se implementó la actualización en tiempo real mediante peticiones AJAX al endpoint /data.

Se integró la visualización de variables como calidad del aire y estado del sistema, incluyendo indicadores visuales (colores) y alertas. Además, se añadió funcionalidad para desactivar la alarma desde la interfaz, implementando restricciones de acceso mediante autenticación de usuario.

Se realizaron pruebas completas del flujo de datos entre el hardware y la interfaz web.

Resultados
• Dashboard funcional y estético
• Comunicación en tiempo real implementada
• Control de alarma desde la web
• Sistema integrado correctamente

⸻

ACTA DE REUNIÓN #4

Validación final y entrega del proyecto

Fecha: 20 de abril
Modalidad: Virtual
Duración: 1 hora

Objetivo

Realizar la validación final del sistema y preparar la entrega del proyecto.

Desarrollo

Se llevó a cabo la revisión completa del sistema, verificando el correcto funcionamiento del monitoreo, la activación de alertas y la interacción con el dashboard web. Se validó la estabilidad de la conexión WLAN y la respuesta en tiempo real.

Se revisó la documentación en formato Wiki, asegurando que todas las secciones requeridas estuvieran completas (arquitectura, diseño, validación, uso de IA, etc.).

Finalmente, se organizó la presentación del proyecto y se realizó la entrega formal dentro de los tiempos establecidos.

Resultados
• Sistema validado correctamente
• Documentación completa
• Proyecto listo para entrega
• Cumplimiento del cronograma