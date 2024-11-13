### Requerimientos Funcionales del Sistema:

**Clientes (Crítico)**:
   - Permitir el acceso y la gestión de los datos personales de los clientes.
   - El sistema debe garantizar la protección y seguridad de los datos de los clientes.
   
**Pedidos (Semi-crítico)**:
   - Permitir a los clientes realizar pedidos de productos a la empresa.
   - Limitar los intentos de realización de pedidos a un máximo de 3.
   - Gestionar el flujo de procesamiento de pedidos en tres fases: preprocesado, autorización y aceptación. Cada fase debe completarse correctamente antes de pasar a la siguiente.
   - Escalar el sistema para manejar un alto número de pedidos por hora.

**Reparto y rutas (Crítico)**:
   - Gestionar las rutas de los camiones y la asignación de los repartos a los clientes.
   - Desacoplar la funcionalidad de gestión de reparto.
   - Implementar dos algoritmos de optimización para seleccionar rutas, dependiendo de la demora de los camiones.

**Estadísticas (No crítico)**:
   - Proporcionar información en tiempo real sobre el estado de los pedidos.
   - Mostrar la situación actual de los camiones en sus rutas.
   - Ofrecer estadísticas sobre los clientes.

**Incidencias (Semi-crítico)**:
   - Reportar automáticamente incidencias en las rutas de reparto (por ejemplo, averías de camiones o entregas fallidas).
   - Notificar a los gestores de rutas sobre estas incidencias para tomar decisiones rápidas.

**Pagos (Crítico)**:
   - Integrar un sistema de pagos externo a través de la pasarela de pago de MercadoLibre.
   - Garantizar la seguridad de los pagos y la compatibilidad con diferentes sistemas de pago.

**Gestión de Incidencias y Pedidos**:
   - El sistema debe ser capaz de gestionar y registrar las incidencias relacionadas con los pedidos.
   - Ofrecer un sistema centralizado para gestionar todas las solicitudes de los pedidos de los clientes.

**Protocolo HTTP/REST**:
   - Sustituir el acceso a la base de datos monolítica actual por un sistema de microservicios que utilice HTTP/REST para acceder a las bases de datos (Clientes y Pedidos) desde las aplicaciones cliente (PC y móvil).

**Bases de Datos**:
   - Migrar la estructura actual de las dos bases de datos SQL (Clientes y Pedidos) hacia una arquitectura compatible con microservicios.

### Atributos de Calidad del Sistema:

**Escalabilidad**:
   - El sistema debe ser capaz de escalar horizontalmente para manejar un gran número de pedidos por hora sin afectar el rendimiento.
   - Los microservicios deben poder escalar de manera independiente para soportar distintos niveles de carga.

**Seguridad**:
   - El acceso a los datos de clientes y los pagos debe estar protegido por mecanismos de autenticación y autorización.
   - La pasarela de pago externa debe garantizar la seguridad de las transacciones financieras.
   - Protección de datos personales de los clientes conforme a normativas vigentes (por ejemplo, GDPR).

**Disponibilidad**:
   - Los componentes críticos, como el servicio de gestión de clientes, pagos y reparto, deben tener alta disponibilidad para evitar interrupciones.
   - Los servicios menos críticos, como el de estadísticas, pueden tener una menor prioridad en cuanto a la disponibilidad.

**Mantenibilidad**:
   - La arquitectura basada en microservicios debe facilitar el mantenimiento del sistema, permitiendo actualizaciones y mejoras en componentes individuales sin afectar a los demás.
   - El desacoplamiento del sistema debe permitir agregar nuevos módulos y servicios con facilidad.
   - El sistema debe ser resiliente frente a fallos, con mecanismos para recuperar los microservicios en caso de interrupciones.
   - La gestión de incidencias debe estar diseñada para notificar a los gestores de rutas en tiempo real y asegurar una respuesta rápida.

**Desempeño**:
   - El sistema debe garantizar tiempos de respuesta rápidos, especialmente en los componentes de gestión de pedidos y pagos.
   - Optimización del rendimiento en el procesamiento de pedidos y en la selección de rutas de camiones.

**Interoperabilidad**:
   - El sistema debe poder interoperar con la pasarela de pago de MercadoLibre de manera fluida.
   - Los microservicios deben seguir estándares de comunicación HTTP/REST para ser accesibles desde diferentes plataformas (PC y móvil).

**Reusabilidad**:
   - Los microservicios deben ser reutilizables para otras funcionalidades futuras o módulos de la empresa.
   - Cada microservicio debe estar diseñado con responsabilidad única y ser reutilizable en otros contextos.

**Fiabilidad**:
    - Los componentes críticos del sistema (Clientes, Pagos, Reparto) deben ser fiables y garantizar la correcta ejecución de sus procesos sin interrupciones.
    - El sistema de pedidos debe garantizar que no se pierde información durante los flujos de procesamiento.
