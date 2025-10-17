## ⚙️ **Requisitos Funcionales**

En este apartado se presentan los **requisitos funcionales** del proyecto, los cuales describen las **acciones, procesos y comportamientos** que debe realizar el sistema para cumplir con los objetivos planteados y satisfacer las necesidades de los usuarios.

Claro, aquí tienes el texto en formato Markdown.

***

## 1. Registro y Autenticación de Usuarios
- **RF-1.1:** El sistema debe permitir a los usuarios registrarse creando una cuenta con correo electrónico y contraseña.
- **RF-1.2:** El sistema debe permitir a los usuarios iniciar sesión utilizando sus credenciales (correo electrónico y contraseña).
- **RF-1.3:** El sistema debe permitir a los usuarios cerrar sesión de forma segura.
- **RF-1.4:** El sistema debe permitir a los usuarios restablecer su contraseña en caso de olvido.
- **RF-1.5:** El sistema debe permitir a los usuarios ver y editar su perfil.

***

## 2. Exploración de Lugares Turísticos
- **RF-2.1:** El sistema debe permitir a los usuarios ver un listado de lugares turísticos obtenidos de la API.
- **RF-2.2:** El sistema debe permitir a los usuarios filtrar la lista de lugares turísticos por categoría.
- **RF-2.3:** El sistema debe permitir a los usuarios buscar lugares turísticos por nombre o palabras clave.
- **RF-2.4:** El sistema debe permitir a los usuarios ver los detalles completos de un lugar turístico al seleccionarlo en la lista o en el mapa (nombre, descripción completa, fotos, dirección, horarios, categoría, contacto, servicios), obtenidos desde la API.

***

## 3. Gestión de Rutas Turísticas
- **RF-3.1:** El sistema debe permitir a los usuarios seleccionar lugares turísticos para crear una ruta personalizada.
- **RF-3.2:** El sistema debe permitir al usuario seleccionar el orden de los lugares a visitar en una ruta, o permitir que el sistema optimice la ruta.
- **RF-3.3:** El sistema debe generar rutas optimizadas entre los lugares seleccionados, considerando la distancia y el tiempo estimado de viaje.
- **RF-3.4:** El sistema debe permitir a los usuarios ver la ruta trazada en un mapa interactivo.
- **RF-3.5:** El sistema debe mostrar indicaciones paso a paso y el tiempo estimado de llegada para cada lugar en la ruta.
- **RF-3.6:** El sistema debe permitir a los usuarios guardar las rutas creadas.
- **RF-3.7:** El sistema debe permitir a los usuarios ver una lista de sus rutas guardadas.
- **RF-3.8:** El sistema debe permitir a los usuarios editar las rutas guardadas.
- **RF-3.9:** El sistema debe permitir a los usuarios eliminar rutas guardadas.
- **RF-3.10:** El sistema debe proporcionar sugerencias de rutas predefinidas ("Ruta gastronómica", "Ruta histórica").

***

## 4. Listas de Lugares y Favoritos
- **RF-4.1:** El sistema debe permitir a los usuarios agregar lugares turísticos a una lista de "Pendientes".
- **RF-4.2:** El sistema debe permitir a los usuarios marcar lugares turísticos como "Visitados".
- **RF-4.3:** El sistema debe permitir a los usuarios ver listas separadas de lugares turísticos "Pendientes" y "Visitados".
- **RF-4.4:** El sistema debe permitir a los usuarios agregar lugares turísticos a una lista de "Favoritos".
- **RF-4.5:** El sistema debe permitir a los usuarios ver una lista de sus lugares turísticos "Favoritos".

***

## 5. Mapas y Geolocalización
- **RF-5.1:** El sistema debe mostrar los lugares turísticos en un mapa.
- **RF-5.2:** El sistema debe mostrar marcadores claros e informativos en el mapa.
- **RF-5.3:** El sistema debe permitir al usuario conocer y visualizar su ubicación actual en el mapa.
- **RF-5.4:** El sistema debe permitir al usuario obtener indicaciones de cómo llegar a un destino.
- **RF-5.5:** El sistema debe integrarse con sistemas de navegación externos para iniciar la navegación directamente desde la aplicación.
- **RF-5.6:** El sistema debe mostrar lugares turísticos cercanos a la ubicación del usuario.

***

## 6. Modo Offline
- **RF-6.1:** El sistema debe permitir consultar la información básica de los lugares turísticos (nombre, descripción, fotos, dirección, categoría) sin conexión a internet.
- **RF-6.2:** El sistema debe permitir acceder a las rutas guardadas sin conexión a internet.
- **RF-6.3:** El sistema debe sincronizar automáticamente los datos (lugares, categorías, rutas, listas) cuando se restablezca la conexión a internet, obteniendo las últimas actualizaciones desde la API.
- **RF-6.4:** El sistema debe indicar claramente al usuario cuándo está en modo offline y cuándo los datos se están sincronizando.
- **RF-6.5:** El sistema debe tener una estrategia para manejar conflictos en la sincronización de datos.

***

## 7. Integración con API (Django)
- **RF-7.1:** El sistema debe comunicarse con una API para obtener y enviar información de lugares turísticos, categorías, rutas y preferencias del usuario (listas, favoritos).
- **RF-7.2:** La aplicación debe utilizar endpoints específicos de la API para:
    - Obtener listado de lugares turísticos (con paginación y filtrado).
    - Obtener detalles de un lugar turístico.
    - Obtener listado de categorías.
    - Obtener y guardar rutas turísticas.
    - Obtener listado de rutas guardadas por el usuario.
    - Guardar y obtener las listas de lugares pendientes, visitados y favoritos.
    - Realizar el registro, inicio de sesión y gestión de perfiles de usuario.
- **RF-7.3:** La aplicación debe manejar errores de la API de manera adecuada (ej., mostrar mensajes de error amigables al usuario).

