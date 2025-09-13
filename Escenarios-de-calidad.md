**Escalabilidad (rendimiento):**

Estímulo: 5,000 usuarios intentan radicar solicitudes en el primer día de pago de impuestos.

Entorno: Hora pico, infraestructura en la nube.

Respuesta esperada: El sistema procesa las solicitudes sin caídas, con tiempos de respuesta < 2 segundos.

**Seguridad:**

Estímulo: Un usuario intenta acceder con credenciales incorrectas 5 veces seguidas.

Entorno: Sesión de login.

Respuesta esperada: La cuenta se bloquea temporalmente, se genera un log y se notifica al administrador.

**Disponibilidad:**

Estímulo: Se cae un nodo del servidor de aplicaciones en producción.

Entorno: Operación normal durante horario laboral.

Respuesta esperada: El balanceador redirige tráfico a otros nodos, manteniendo la continuidad del servicio.