**Escalabilidad (rendimiento):**

Fuente: 5,000 ciudadanos

Estímulo: Intentan radicar solicitudes simultáneamente el primer día de pago de impuestos

Artefacto: Sistema de atención ciudadana

Respuesta: El sistema procesa las solicitudes sin caídas

Medida de la Respuesta: Tiempo de respuesta menor a 2 segundos

Ambiente: En horario pico de operación

**Seguridad:**

Fuente: Usuario no autorizado

Estímulo: Intenta acceder al sistema con credenciales incorrectas más de 5 veces

Artefacto: Módulo de autenticación

Respuesta: La cuenta se bloquea temporalmente y se registra el intento fallido

Medida de la Respuesta: Bloqueo inmediato tras el quinto intento

Ambiente: En operación normal

**Disponibilidad:**

Fuente: Nodo de servidor de aplicaciones

Estímulo: Falla inesperada en uno de los nodos de producción

Artefacto: Infraestructura de la nube / balanceador de carga

Respuesta: El balanceador redirige automáticamente el tráfico a otros nodos disponibles

Medida de la Respuesta: Recuperación en menos de 30 segundos, sin afectar al usuario final

Ambiente: En horario laboral