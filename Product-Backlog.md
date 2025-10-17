## 📝 **Product Backlog**

A continuación se presenta el **Product Backlog** del proyecto, donde se detallan las **historias de usuario** o **funcionalidades principales** a desarrollar.  
Cada elemento incluye su nivel de **importancia**, **estimación de esfuerzo**, y la forma en que puede ser **verificado** durante las pruebas.

| ID | Nombre | Importancia (0 - 150) | Estimación (horas) | Cómo Probarlo | Nota Específica |
|:--:|:--------|:---------------------:|:------------------:|:--------------|:----------------|
| **RF-1.1** | Permitir registro de usuario con correo y contraseña | 150 | 24 | Verificar que se crea una cuenta y se guarda la información del usuario correctamente. | Validar que la contraseña se almacene de forma segura (hashing). |
| **RF-1.2** | Permitir inicio de sesión con correo y contraseña | 150 | 16 | Verificar que un usuario registrado pueda iniciar sesión con sus credenciales. | Implementar manejo de errores (ej., credenciales incorrectas). |
| **RF-2.1** | Mostrar listado de lugares turísticos | 150 | 20 | Verificar que se muestre una lista de lugares turísticos obtenidos desde la API. | Implementar paginación. |
| **RF-2.4** | Mostrar detalles de un lugar turístico | 140 | 24 | Verificar que al seleccionar un lugar, se muestren sus detalles (nombre, descripción, fotos, servicios, etc.). | Optimizar la carga de imágenes. |
| **RF-2.2** | Filtrar listado de lugares por categoría | 130 | 20 | Verificar que la lista de lugares se filtre correctamente al seleccionar una categoría. | Obtener categorías desde la API. |
| **RF-5.1** | Mostrar mapa con marcadores de lugares turísticos | 140 | 32 | Verificar que se muestre el mapa con marcadores para cada lugar turístico. | Usar iconos distintos para cada categoría. |
| **RF-6.1** | Permitir consultar información básica de lugares offline | 120 | 40 | Verificar que se puedan ver los detalles de los lugares sin conexión a internet. | Implementar almacenamiento local y sincronización. |
| **RF-7.3** | Manejar errores de la API de manera adecuada | 130 | 16 | Simular errores de la API y verificar que se muestren mensajes de error amigables al usuario. | — |
| **RF-3.1** | Permitir seleccionar lugares para crear una ruta | 120 | 24 | Verificar que el usuario pueda seleccionar lugares desde el listado o el mapa para crear una ruta. | — |
| **RF-3.3** | Generar rutas optimizadas entre los lugares seleccionados | 110 | 32 | Verificar que la ruta generada sea la más eficiente en términos de distancia y tiempo estimado. | Investigar algoritmos de optimización de rutas. |
| **RF-3.5** | Mostrar la ruta trazada en el mapa | 130 | 24 | Verificar que se muestre la ruta trazada entre los lugares seleccionados en el mapa. | — |
| **RF-3.6** | Mostrar indicaciones paso a paso y tiempo estimado de llegada en la ruta | 100 | 40 | Verificar que se muestren las indicaciones y el tiempo estimado para cada lugar en la ruta. | Integrar con un servicio de navegación (ej., Google Directions API). |
| **RF-3.7** | Permitir guardar rutas creadas | 110 | 24 | Verificar que las rutas creadas se guarden correctamente y se puedan recuperar. | — |
| **RF-4.1** | Permitir agregar lugares a lista de "Pendientes" | 90 | 16 | Verificar que los lugares se agreguen correctamente a la lista de "Pendientes" y se puedan visualizar. | — |
| **RF-4.2** | Permitir marcar lugares como "Visitados" | 90 | 16 | Verificar que los lugares se puedan marcar como "Visitados" y se muevan a la lista correspondiente. | — |
| **RF-5.3** | Sincronizar datos cuando se restablece la conexión | 100 | 32 | Simular pérdida de conexión y verificar que los datos se sincronicen correctamente al recuperarla. | Implementar manejo de conflictos de sincronización. |
| **RF-1.6** | Permitir a los usuarios ver y editar su perfil | 80 | 24 | Verificar que el usuario pueda acceder a su perfil y editar su información (nombre, correo electrónico, contraseña). | — |
