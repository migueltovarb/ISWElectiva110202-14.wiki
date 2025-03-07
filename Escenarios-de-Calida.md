| ID  | RNF001 | LATENCIA | Usabilidad | VERSION | 1.0 |
|-----|---|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Usuario | Interacción con la interfaz gráfica | Sistema | Operación normal |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| La interfaz debe ser intuitiva, permitiendo a pacientes, médicos y administradores navegar fácilmente sin necesidad de capacitación extensa. | Los usuarios deben poder completar las tareas principales en un máximo de **3 clics o 5 segundos** y comprender las opciones sin necesidad de asistencia externa en al menos el **90% de los casos**. |


| ID  | RNF002 | LATENCIA | Usabilidad | VERSION | 1.0 |
|-----|---|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Usuario con discapacidad | Intento de interactuar con el sistema | Sistema | Operación normal |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe ser accesible para personas con discapacidades, cumpliendo con las pautas de accesibilidad web (WCAG). | El sistema debe cumplir con el nivel **AA de WCAG 2.1** y permitir que al menos el **95% de las funciones** sean accesibles mediante **teclado y lector de pantalla**. |


| ID  | RNF003 | LATENCIA | Usabilidad | VERSION | 1.0 |
|-----|---|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Usuario/Administrador | Necesidad de consultar instrucciones | Sistema | Operación normal |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe contar con documentación clara y completa para facilitar el uso a pacientes, médicos y administradores. | El **90% de los usuarios** debe poder resolver dudas básicas en menos de **2 minutos** consultando la documentación sin necesidad de soporte adicional. |


| ID  | RNF004 | LATENCIA | Rendimiento | VERSION | 1.0 |
|-----|---|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Usuario | Solicitud de acción en el sistema | Sistema | Operación normal |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe responder a las solicitudes de los usuarios en un tiempo óptimo para garantizar una experiencia fluida. | El sistema debe procesar y responder a cada solicitud en **menos de 2 segundos** en condiciones normales de carga. |


| ID  | RNF005 | LATENCIA | Rendimiento | VERSION | 1.0 |
|-----|---|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Sistema | Aumento en el número de usuarios y citas médicas | Sistema | Crecimiento progresivo |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe escalar eficientemente para manejar un mayor volumen de usuarios y citas sin afectar el rendimiento. | El sistema debe ser capaz de manejar un **incremento del 100% en la cantidad de usuarios y citas** sin degradar el rendimiento en más de un **10%**. |


| ID  | RNF006 | LATENCIA | Rendimiento | VERSION | 1.0 |
|-----|---|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Múltiples usuarios | Acceso simultáneo al sistema | Sistema | Operación con alta concurrencia |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe ser capaz de manejar múltiples usuarios concurrentes sin afectar el rendimiento. | El sistema debe soportar al menos **100 usuarios concurrentes** manteniendo un tiempo de respuesta **inferior a 3 segundos** en el **95% de los casos**. |

 
| ID  | RNF007 | LATENCIA | Seguridad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Usuario | Intento de inicio de sesión | Sistema | Operación normal |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe garantizar una autenticación segura para proteger las cuentas de los usuarios. | La autenticación multifactor debe activarse en **100% de las cuentas administrativas** y ser opcional para usuarios regulares. El proceso de autenticación no debe superar los **5 segundos** en condiciones normales. |


| ID  | RNF008 | LATENCIA | Seguridad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Atacante | Intento de explotación de vulnerabilidades | Sistema | Entorno controlado y operativo |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe estar protegido contra ataques comunes como inyección SQL, XSS y CSRF. | Se debe realizar una auditoría de seguridad cada **6 meses**, garantizando que el **100% de las pruebas de penetración** contra SQLi, XSS y CSRF sean mitigadas con éxito. |


| ID  | RNF009 | LATENCIA | Seguridad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Usuario | Intento de acceder a información restringida | Sistema | Operación normal |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe implementar controles de acceso estrictos para garantizar que los usuarios solo accedan a la información y funcionalidades que les corresponden. | El **100% de los accesos** a datos sensibles deben estar restringidos por roles y permisos, con un tiempo de verificación de acceso **inferior a 2 segundos**. |


| ID  | RNF010 | LATENCIA | N/A | Mantenibilidad | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Desarrollador | Revisión o modificación del código | Código del sistema | Desarrollo y mantenimiento |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El código debe seguir las mejores prácticas de programación y estar bien documentado para facilitar su mantenimiento. | El código debe cumplir con un **95% de conformidad** en herramientas de análisis estático como SonarQube y mantener una cobertura de documentación mínima del **80%** en funciones y clases. |


| ID  | RNF011 | LATENCIA | Mantenibilidad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Desarrollador | Adición de nuevas funcionalidades | Sistema | Desarrollo y mantenimiento |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe estar diseñado de manera modular para facilitar la adición de nuevas funcionalidades sin afectar el sistema existente. | Las nuevas funcionalidades deben poder integrarse con **menos del 10% de modificaciones** en el código base existente y sin afectar funcionalidades previas en al menos el **95% de los casos**. |


| ID  | RNF012 | LATENCIA | Mantenibilidad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Sistema de pruebas | Ejecución de pruebas automatizadas | Sistema | Desarrollo y mantenimiento |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| Deben implementarse pruebas automatizadas para asegurar que las funcionalidades existentes no se vean afectadas por cambios futuros. | Se debe mantener una cobertura de pruebas automatizadas del **85%** en código crítico y garantizar que al menos el **95% de las pruebas regresen resultados exitosos** en cada ejecución. |


| ID  | RNF013 | LATENCIA | N/A | Portabilidad | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Usuario | Acceso a la plataforma desde diferentes navegadores | Sistema | Diferentes navegadores web |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe ser compatible con los principales navegadores web. | El sistema debe ser funcional en **100% de las versiones estables** de Chrome, Firefox, Safari y Edge, con una tasa de fallos inferior al **2%**. |


| ID  | RNF014 | LATENCIA | Portabilidad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Administrador del sistema | Instalación y configuración del sistema en la nube | Sistema | Plataformas en la nube |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe ser capaz de ser desplegado en plataformas de nube como AWS, Azure o Google Cloud. | El despliegue en la nube debe completarse en **menos de 30 minutos**, con una disponibilidad garantizada del **99.5%** en producción. |


| ID  | RNF015 | LATENCIA | Portabilidad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Usuario | Acceso al sistema desde un dispositivo móvil o tableta | Interfaz gráfica | Diferentes tamaños de pantalla |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| La interfaz debe ser responsiva y funcionar correctamente en dispositivos móviles y tabletas. | El sistema debe ajustarse correctamente a pantallas de **4 a 12 pulgadas**, con un **95% de conformidad** en pruebas de responsividad según Google Lighthouse. |


| ID  | RNF016 | LATENCIA | confiabilidad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Usuario | Intento de acceso al sistema en cualquier momento | Sistema | Operación 24/7 |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe tener un tiempo de actividad del 99.9% para garantizar su disponibilidad. | La disponibilidad del sistema debe ser de **99.9% anual**, con tiempos de inactividad programados no mayores a **5 horas por año**. |


 
| ID  | RNF017 | LATENCIA | confiabilidad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Administrador del sistema | Fallo crítico del sistema | Sistema y base de datos | Escenario de desastre (fallo de hardware, ciberataque, error humano) |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| Debe existir un plan de recuperación ante desastres que permita restaurar el sistema y los datos en caso de fallos. | El sistema debe ser restaurado en **menos de 30 minutos** en caso de fallos críticos, con copias de seguridad automáticas cada **12 horas** y una retención de datos de **30 días**. |


| ID  | RNF018 | LATENCIA | confiabilidad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Usuario/Sistema | Transacción de datos o actualización de información | Base de datos | Operación normal y eventos inesperados |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe garantizar la integridad de los datos, evitando la pérdida o corrupción de información. | La tasa de errores en la integridad de datos debe ser menor al **0.01%**, con auditorías automáticas ejecutadas cada **24 horas** para verificar la consistencia de la base de datos. |


| ID  | RNF019 | LATENCIA | interoperabilidad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Sistema externo | Solicitud de integración con el sistema de salud | API del sistema | Comunicación con sistemas de terceros |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe ser capaz de integrarse con otros sistemas de salud o bases de datos mediante APIs. | Las API deben cumplir con estándares **RESTful** o **SOAP**, con un **tiempo de respuesta menor a 2 segundos** y una tasa de éxito en integraciones de al menos **98%**. |

  
| ID  | RNF020 | LATENCIA | interoperabilidad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Sistema externo | Solicitud de intercambio de datos | Formato de datos del sistema | Interoperabilidad con otros sistemas |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| Los datos deben ser intercambiables en formatos estándar (como JSON o XML) para facilitar la interoperabilidad. | El **100% de los datos intercambiados** deben cumplir con los formatos **JSON o XML**, asegurando compatibilidad con sistemas de terceros sin necesidad de conversión manual. |


### Escalabilidad Horizontal  
| ID  | RNF021 | LATENCIA | escalabilidad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Administrador del sistema | Aumento en el número de usuarios y citas | Infraestructura del sistema | Servidores distribuidos en la nube o on-premise |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe permitir la adición de más servidores para manejar un mayor volumen de usuarios y citas. | Debe ser posible aumentar la capacidad con **mínimo un 90% de eficiencia en la distribución de carga** y garantizar **cero interrupciones** en la disponibilidad del servicio durante la expansión. |

  
| ID  | RNF022 | LATENCIA | escalabilidad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Administrador del sistema | Necesidad de mejorar el rendimiento del sistema | Infraestructura del servidor | Aumento de recursos de hardware |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| Debe ser posible aumentar los recursos de hardware (CPU, RAM) en los servidores existentes para mejorar el rendimiento. | El sistema debe soportar incrementos de **CPU y RAM en un 50% sin afectar la disponibilidad**, con una mejora del rendimiento de al menos **30% en tiempos de respuesta** tras la ampliación. |






