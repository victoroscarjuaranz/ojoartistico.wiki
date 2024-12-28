Welcome to the ojoartistico wiki!
El script SQL que has proporcionado crea una base de datos llamada `artistas_db` y establece las siguientes tablas con sus respectivas relaciones y datos iniciales:

1. **Tabla `categorias`**:
   - `id`: Identificador único de la categoría.
   - `nombre`: Nombre de la categoría, que debe ser único y no nulo.

2. **Tabla `artistas`**:
   - `id`: Identificador único del artista.
   - `nombre_completo`: Nombre completo del artista, que no puede ser nulo.
   - `email`: Correo electrónico del artista, que debe ser único y no nulo.
   - `identificacion`: Identificación del artista, que debe ser única y no nula.
   - `curriculum`: Texto con el currículo del artista.
   - `categoria_id`: Identificador de la categoría a la que pertenece el artista, que no puede ser nulo y que tiene una referencia a la tabla `categorias` con eliminación en cascada.

3. **Tabla `material`**:
   - `id`: Identificador único del material.
   - `artista_id`: Identificador del artista, que no puede ser nulo y que tiene una referencia a la tabla `artistas` con eliminación en cascada.
   - `tipo`: Tipo de material (puede ser 'video' o 'foto'), que no puede ser nulo.
   - `url`: URL del material.
   - `archivo`: Contenido binario del archivo.
   - `descripcion`: Descripción del material.

4. **Datos iniciales en la tabla `categorias`**:
   - Se insertan las categorías: 'Bailarines', 'Acróbatas', 'Cantantes', 'Magos', 'Músicos' y 'Animadores'.

Si necesitas ayuda adicional con la implementación de este script o tienes alguna otra consulta, por favor házmelo saber.