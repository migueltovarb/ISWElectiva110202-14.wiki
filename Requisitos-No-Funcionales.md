| ID  | RNF001 | LATENCIA | Usabilidad | VERSION | 1.0 |
|-----|---|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Usuario | Interacción con la interfaz gráfica | Sistema | Operación normal |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| La interfaz debe ser intuitiva, permitiendo a pacientes, médicos y administradores navegar fácilmente sin necesidad de capacitación extensa. | Los usuarios deben poder completar las tareas principales en un máximo de **3 clics o 5 segundos** y comprender las opciones sin necesidad de asistencia externa en al menos el **90% de los casos**. |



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



| ID  | RNF009 | LATENCIA | Seguridad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Usuario | Intento de acceder a información restringida | Sistema | Operación normal |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe implementar controles de acceso estrictos para garantizar que los usuarios solo accedan a la información y funcionalidades que les corresponden. | El **100% de los accesos** a datos sensibles deben estar restringidos por roles y permisos, con un tiempo de verificación de acceso **inferior a 2 segundos**. |



| ID  | RNF013 | LATENCIA | Portabilidad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Usuario | Acceso a la plataforma desde diferentes navegadores | Sistema | Diferentes navegadores web |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe ser compatible con los principales navegadores web. | El sistema debe ser funcional en **100% de las versiones estables** de Chrome, Firefox, Safari y Edge, con una tasa de fallos inferior al **2%**. |



| ID  | RNF015 | LATENCIA | Portabilidad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Usuario | Acceso al sistema desde un dispositivo móvil o tableta | Interfaz gráfica | Diferentes tamaños de pantalla |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| La interfaz debe ser responsiva y funcionar correctamente en dispositivos móviles y tabletas. | El sistema debe ajustarse correctamente a pantallas de **4 a 12 pulgadas**, con un **95% de conformidad** en pruebas de responsividad. |


| ID  | RNF016 | LATENCIA | confiabilidad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Usuario | Intento de acceso al sistema en cualquier momento | Sistema | Operación 24/7 |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe tener un tiempo de actividad del 99.9% para garantizar su disponibilidad. | La disponibilidad del sistema debe ser de **99.9% anual**, con tiempos de inactividad programados no mayores a **5 horas por año**. |


  
| ID  | RNF020 | LATENCIA | interoperabilidad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Sistema externo | Solicitud de intercambio de datos | Formato de datos del sistema | Interoperabilidad con otros sistemas |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| Los datos deben ser intercambiables en formatos estándar (como JSON o XML) para facilitar la interoperabilidad. | El **100% de los datos intercambiados** deben cumplir con los formatos **JSON o XML**, asegurando compatibilidad con sistemas de terceros sin necesidad de conversión manual. |


  
| ID  | RNF021 | LATENCIA | escalabilidad | VERSION | 1.0 |
|-----|----|---------|-----------|---------|-----|
| **FUENTE** | **ESTÍMULO** | **ARTEFACTO** | **AMBIENTE** |
| Administrador del sistema | Aumento en el número de usuarios y citas | Infraestructura del sistema | Servidores distribuidos en la nube o on-premise |
| **RESPUESTA** | **MEDIDA DE RESPUESTA** |
| El sistema debe permitir la adición de más servidores para manejar un mayor volumen de usuarios y citas. | Debe ser posible aumentar la capacidad con **mínimo un 90% de eficiencia en la distribución de carga** y garantizar **cero interrupciones** en la disponibilidad del servicio durante la expansión. |


