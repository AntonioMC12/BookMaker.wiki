## 5.1. Diseño general
Para resolver el problema planteado crearemos una herramienta en Java y JavaFX que permitirá a los usuarios redactar desde capítulos a personajes de sus libros.

Estos libros y todos los datos que suponen este serán recogidos por una base de datos.

## 5.2. Diseño detallado

### Los usuarios pueden registrarse e iniciar sesión
Los usuarios tienen a su disposición un sistema de inicio de sesión con el que podrán organizar y proteger su trabajo con una contraseña.

### Los usuarios pueden crear proyectos (libros) y manipularlos
Una vez inician sesión, pueden optar por crear un nuevo libro, editar uno ya existente o eliminarlos. Lo mismo ocurre dentro de cada libro con los actos, los capítulos, los personajes, las anotaciones y los recordatorios.

### Los usuarios pueden crear actos, capítulos, personajes, notas y recordatorios dentro de los libros
Los usuarios tienen diversas herramientas para realizar su trabajo y tenerlo organizado de forma eficaz gracias a una selección de actos y capítulos sencillos. El usuario también dispone de un sistema de creación de recordatorios y notas para que pueda almacenar todas sus ideas antes de plasmarlas en el libro. A su vez dispone de lo mismo para la creación de sus personajes, y así tener un control exhaustivo del _Lore_ que desea formar en su libro.

### Sistema anti-pérdida de datos
Todos los libros y sus cambios se almacenan en una BD local, a su vez que se almacena en otra en la nube para realizar copias de seguridad. También se añadió un sistema de autoguardado para evitar despistes.

### Modo nocturno
Botón que cambia los colores de la vista a colores más oscuros para disminuir el brillo de esta y facilitar la visión de la misma en lugares con poca luz.

### Base de datos
- Tabla Usuario
Registra los usuarios de nuestro programa.

- Tabla Libro
Recoge todas los libros (o proyectos) que pertenecen a usuarios.

- Tabla Personaje
Los personajes que pertenecen a la historia que se narra en el libro, así como su nombre, rol...

- Tabla Acto
Recoge todas las partes o actos en las que se dividen los libros.

- Tabla Capítulo
Los capítulos son las subdivisiones de los actos.

- Tabla Nota (Capítulo)
Las anotaciones o apuntes del usuario en relación al capítulo en cuestión.

- Tabla Nota (Libro)
Las anotaciones o apuntes globales del usuario en relación al libro en cuestión.

- Tabla Recordatorio
Almacena los recordatorios que desea el usuario, para que nuestro programa le avise en determinados momentos.

### Diseño de pantallas
- Pantalla de registro/inicio de sesión
Es la primera vista que aparece al desplegar el proyecto. En ella se encuentra la pantalla de inicio de sesión y la de registro de usuario, en el caso de que visite el programa por primera vez y desee registrarse.

- Pantalla de selección de libro
Esta vista muestra:
1. Logo de BookMaker.
2. Una tabla con los libros del usuario en cuestión.
3. Botones con las opciones de crear un nuevo libro, borrar un libro, exportar libros en formato PDF y seguir editando libros.
4. Sección en la que se muestra los datos del usuario, así como su imagen, correo electrónico y opciones de configuración de usuario (Borrar usuario, Editar usuario, Salir).

- Pantalla de edición de libro
La vista de edición y escritura de los libros consta de:
1. Logo de BookMaker.
2. Selección de libro a editar.
3. Selección de acto a editar.
4. Tabla de capítulos.
5. Botón para crear nuevo capítulo.
6. Botón para crear un nuevo recordatorio.
7. Botón para crear un nuevo acto.
8. Título del capítulo seleccionado.
9. Buscador de cadenas de texto.
10. Zona de escritura de texto en el que se redacta el capítulo.
11. Botón que activa el modo nocturno o noche.
12. Icono que muestra si hay recordatorios pendientes de revisar.
13. Botones para guardar los cambios, cancelarlos o retroceder a la vista anterior.
14. Zona de escritura de texto en el que se redactan notas.
15. Tabla que muestra las notas existentes.
16. Botones para guardar y borrar notas.