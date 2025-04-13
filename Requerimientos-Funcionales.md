# Requerimientos Funcionales

1. **RF1:** El sistema debe permitir **registrar** nuevos productos.
2. **RF2:** El sistema debe permitir **consultar** todos los productos registrados.
3. **RF3:** El sistema debe permitir **actualizar** el precio y/o la cantidad de un producto.
4. **RF4:** El sistema debe almacenar los productos en un **archivo JSON** como persistencia simulada.
5. **RF5:** El sistema debe **enviar** los datos de precio y cantidad al servicio de cálculo para obtener el valor total.
6. **RF6:** El servicio de cálculo debe **responder** con el valor total (precio unitario × cantidad) y devolverlo al servicio de productos.
7. **RF7:** El sistema debe **actualizar automáticamente** el valor total al modificar el precio o la cantidad.
8. **RF8:** El sistema debe exponer al menos una **ruta HTTP de prueba** por servicio para verificar su funcionamiento.
