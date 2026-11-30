# alvapardave_exa2: CRUD de facultades

Aplicación web Java (Servlets y JSP) para gestionar el registro de facultades: listar, buscar por ID, crear, actualizar y eliminar. Los datos se guardan en Oracle, y la interfaz usa jQuery y Bootstrap para llamar a los servlets.

Proyecto del examen 2 (Eclipse Dynamic Web Project). El código está dentro de la carpeta `alva_exa22/`.

## Tecnologías

- Java 21
- Servlets y JSP (`web.xml` versión 4.0 con el espacio de nombres `javaee`)
- Oracle Database con el driver `ojdbc8` (incluido en `WEB-INF/lib`)
- Gson 2.8.4 (serialización JSON)
- jQuery 3.7.1 y Bootstrap 5.3.6 (desde CDN)
- Font Awesome 6.7.2 (desde CDN)

## Endpoints

### `GET /menu?opc=1`

Redirige a la página `facultad.jsp`.

### `/facultad` (servlet `FacultadController`)

Operación indicada con el parámetro `opc`. Responde en JSON (Gson).

| `opc` | Acción | Parámetros |
| --- | --- | --- |
| 1 | Listar todas las facultades | — |
| 2 | Obtener una facultad | `id` |
| 3 | Crear una facultad | `nombre` |
| 4 | Actualizar una facultad | `id`, `nombre` |
| 5 | Eliminar una facultad | `id` |

## Estructura de carpetas

```text
alvapardave_exa2/
└── alva_exa22/
    ├── .settings/                 # Preferencias de Eclipse (Java 21)
    ├── src/main/java/pe/edu/upeu/
    │   ├── config/Conexion.java          # Conexión JDBC a Oracle
    │   ├── controller/                   # FacultadController (/facultad), MenuController (/menu)
    │   ├── dao/FacultadDao.java          # Interfaz de acceso a datos
    │   ├── daoimpl/FacultadDaoImpl.java  # Consultas SQL (INSERT, UPDATE, DELETE, SELECT)
    │   ├── entity/Facultad.java          # Entidad: idfacultad, nombre
    │   └── general/Generic.java
    └── src/main/webapp/
        ├── index.jsp, facultad.jsp
        ├── js/facu.js                    # Llamadas AJAX al servlet /facultad
        ├── jspf/                         # Encabezado, pie y cabecera compartidos
        └── WEB-INF/web.xml, lib/
```

## Requisitos

- JDK 21
- Servidor de aplicaciones con soporte de Servlets (por completar: el repositorio no indica el servidor usado; el proyecto de Eclipse es compatible con Apache Tomcat)
- Oracle Database con una tabla `facultad` (columnas `idfacultad` y `nombre`). El script de creación no está en el repositorio: por completar.

## Configuración

La conexión está en `alva_exa22/src/main/java/pe/edu/upeu/config/Conexion.java`:

- URL: `jdbc:oracle:thin:@localhost:1521:XE`
- Usuario y contraseña: definidos como constantes en la clase.

Variables de entorno: no se usan. Por completar: sacar usuario y contraseña de `Conexion.java` y leerlos desde variables de entorno o un archivo de configuración fuera del repositorio.

## Cómo ejecutarlo

1. Crear la tabla `facultad` en Oracle.
2. Importar el proyecto en Eclipse como **Dynamic Web Project** (o desplegar `alva_exa22` en un servidor compatible con Servlets).
3. Ajustar la conexión en `Conexion.java` si cambian la URL o las credenciales.
4. Iniciar el servidor y abrir `/menu?opc=1` (o la raíz de la aplicación, que muestra `index.jsp`).

## Autor

**Pardave03**
