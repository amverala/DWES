# Actividad evaluable: aplicación «Empresa»

!!! abstract "Enunciado"
    Crear una aplicación Symfony que gestione una base de datos **Empresa** con datos de **empleados** y **oficinas**.
    Los datos se cargarán mediante **fixtures**.

## Requisitos

### 1. Configuración del proyecto

- Crea un nuevo proyecto Symfony.
- Crea una base de datos nueva llamada `Empresa`.
- Configura la conexión a la base de datos en el archivo `.env`.

### 2. Creación de entidades

- Crea una entidad **Oficina** con los campos siguientes: `numero`, `nombre`, `direccion` y `ciudad`.
- Crea una entidad **Empleado** con los campos siguientes: `numero`, `nombre`, `apellidos`, `edad`, `puesto` y `email`, y una relación **ManyToOne** con `Oficina`.

### 3. Migraciones

- Genera y ejecuta las migraciones para crear las tablas correspondientes en la base de datos.

### 4. Creación de fixtures

- Instala el paquete de fixtures.
- Crea una clase de fixtures para cargar datos de prueba en las tablas `Oficina` y `Empleado`.

### 5. Carga de datos

- Define los datos de prueba en **dos clases**, una para `Oficina` y otra para `Empleado`, en un directorio llamado `Data`.
- Crea **al menos 5 oficinas y 5 empleados**.
- Ejecuta las fixtures para cargar los datos en la base de datos.

### 6. Página de inicio (`/inicio`)

Crea una página de inicio (operaciones con la base de datos) que ofrezca las siguientes opciones:

| Opción | Ruta | Descripción |
|---|---|---|
| Listado de oficinas | `/oficinas` | Mostrará todos los datos de cada oficina |
| Listado de empleados | `/empleados` | Mostrará todos sus datos y el **nombre de la oficina** a la que pertenecen |
| Insertar nuevas oficinas | `/crear_oficinas` | Se utilizará un **formulario externo** para rellenar los datos de la nueva oficina |
| Actualizar datos de un empleado | `/update_empleados` | Se pedirá el número del empleado y se controlará si existe: si no existe, se mostrará un **mensaje de error**; si existe, se mostrarán sus datos en un **formulario** para poder modificar cualquier dato y, al enviarlo, se actualizarán |

### 7. Estilo CSS

- Añade estilos CSS para mejorar el diseño de la página.

---

## Pistas

!!! info "Las pistas no son la solución"
    Te indican **dónde mirar y qué piezas usar**. Si te atascas, repasa el apartado de teoría que se indica.

??? tip "Configuración y base de datos"
    - Las credenciales propias de tu equipo van en `.env.local`, que tiene prioridad sobre `.env`.
    - Revisa el apartado [Configuración del proyecto y de la base de datos](configuracion-proyecto-base-datos.md).
    - Comando para crear la BD: `doctrine:database:create`.

??? tip "Entidades"
    - Utiliza el asistente `make:entity`. Para la relación, elige el tipo de campo `relation`.
    - Piensa en qué lado de la relación está la clave foránea: ¿en `Empleado` o en `Oficina`?
    - Decide si `numero` debe poder repetirse. Si no, mira la opción `unique` de `#[ORM\Column]`.
    - Comprueba el mapeo con `doctrine:schema:validate`.
    - Teoría: [Entidades y mapeo de campos](entidades.md) y [Relaciones entre entidades](relaciones-entidades.md).

??? tip "Migraciones"
    - Dos comandos: uno **genera** el fichero de migración y otro lo **ejecuta**.
    - Abre el fichero generado y comprueba que crea las dos tablas y la clave foránea antes de ejecutarlo.
    - Teoría: [Migraciones](migraciones.md).

??? tip "Fixtures y directorio `Data`"
    - El paquete se instala con `composer require --dev orm-fixtures`.
    - Estructura sugerida: `src/DataFixtures/Data/` para las clases con los datos, y `src/DataFixtures/` para las clases que los insertan.
    - Las clases `Data` sólo necesitan contener los datos (por ejemplo, una constante con un array).
    - Los empleados necesitan que las oficinas **ya existan**: investiga `addReference()`, `getReference()` y `DependentFixtureInterface`.
    - Para relacionar cada empleado con su oficina, añade a los datos del empleado el número de oficina a la que pertenece.
    - Teoría: [Fixtures: datos de prueba](fixtures.md).

??? tip "Listados"
    - Inyecta el repositorio de cada entidad en el método del controlador y utiliza `findAll()` o `findBy()`.
    - En Twig, el nombre de la oficina de un empleado se obtiene encadenando propiedades (`empleado.oficina...`).
    - Si quieres evitar consultas repetidas al listar empleados, investiga `addSelect()` con un `JOIN` en el repositorio.
    - Teoría: [Persistencia (CRUD) y repositorios](persistencia-repositorios.md) y [Consultas con DQL y QueryBuilder](consultas-dql-querybuilder.md).

??? tip "Formulario externo para crear oficinas"
    - «Externo» significa que el formulario se define en **su propia clase** (`make:form`) y no dentro del controlador.
    - Recuerda la secuencia: `createForm()` → `handleRequest()` → `isSubmitted() && isValid()` → `persist()` + `flush()`.
    - Tras guardar, redirige a otra página (patrón Post/Redirect/Get) y muestra un mensaje flash.
    - Teoría: [Formularios y validación con entidades](formularios-validacion.md).

??? tip "Actualizar empleados"
    - Necesitas **dos fases** en la misma ruta: primero pedir el número y después mostrar el formulario de edición.
    - Para buscar por `numero` (y no por `id`) utiliza `findOneBy()`, que devuelve `null` si no encuentra nada.
    - Un objeto obtenido de la BD ya está gestionado por Doctrine: para guardar los cambios, ¿necesitas `persist()`?
    - El campo de la oficina en el formulario de empleado es un caso típico para `EntityType`.
    - Prueba qué ocurre si cambias el número de un empleado por otro ya existente. ¿Cómo podrías evitarlo con validación?

??? tip "Estilo CSS"
    - Guarda la hoja de estilos en `public/css/` y enlázala en `base.html.twig` con `asset()`.
    - Una plantilla base con menú de navegación y todas las páginas heredando de ella te ahorrará trabajo.

---

## Lista de comprobación antes de entregar

- [ ] `symfony console doctrine:schema:validate` no muestra errores.
- [ ] Desde una base de datos vacía funcionan las migraciones y la carga de fixtures.
- [ ] El directorio `Data` contiene las dos clases con los datos de prueba.
- [ ] Las cuatro opciones de `/inicio` funcionan y enlazan con sus páginas.
- [ ] Al buscar un empleado que no existe se muestra un mensaje de error.
- [ ] Las credenciales de la base de datos no se han subido al repositorio.
- [ ] El proyecto se entrega sin las carpetas `vendor/` ni `var/`.

!!! warning "Entrega"
    Sigue las indicaciones de entrega del aula virtual: formato, plazo y forma de envío.
