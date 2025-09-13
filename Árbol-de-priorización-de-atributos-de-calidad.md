
# Diagrama de Atributos de Calidad del Sistema

```mermaid
graph TD
    A[Calidad del Sistema]
    
    A --> B[Seguridad]
    B --> B1[EC1: Confidencialidad de datos personales (Alto, Bajo)]
    B --> B2[EC2: Integridad de la información en trámites (Alto, Bajo)]
    B --> B3[EC3: Autenticación con bloqueo tras intentos fallidos (Alto, Bajo)]
    
    A --> C[Disponibilidad]
    C --> C1[EC4: Alta disponibilidad en horarios laborales (Alto, Bajo)]
    C --> C2[EC5: Recuperación automática ante fallo de nodo (Alto, Bajo)]
    
    A --> D[Escalabilidad]
    D --> D1[EC6: Soporte a picos de 5000 usuarios concurrentes (Alto, Bajo)]
    D --> D2[EC7: Balanceo de carga en servidores (Alto, Bajo)]
    
    A --> E[Usabilidad]
    E --> E1[EC8: Interfaz intuitiva para ciudadanos no expertos (Alto, Bajo)]
    E --> E2[EC9: Accesibilidad para personas con discapacidad (Alto, Bajo)]
    
    A --> F[Interoperabilidad]
    F --> F1[EC10: Integración con sistemas externos de la alcaldía (Alto, Bajo)]
    F --> F2[EC11: APIs estándar para futuros servicios (Alto, Bajo)]

