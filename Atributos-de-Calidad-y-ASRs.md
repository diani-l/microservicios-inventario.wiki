Atributos de Calidad y ASRs

Atributos de Calidad:
- Desempeño: El sistema debe responder en menos de 1 segundo.
- Mantenibilidad: Los microservicios deben estar separados y ser independientes.
- Escalabilidad: Posibilidad de agregar nuevos servicios en el futuro.
- Seguridad: Los servicios sólo se comunicarán entre sí por HTTP.

ASRs (Architecturally Significant Requirements):
- ASR1: El valor total se calcula fuera del servicio de productos.
- ASR2: Los microservicios deben comunicarse mediante HTTP.
- ASR3: Cada microservicio debe estar contenerizado en Docker.
