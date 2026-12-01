# Unidad 6 · Modelización de datos con Doctrine

### Presentación

En la unidad anterior aprendiste a crear aplicaciones Symfony con controladores, rutas, plantillas Twig y formularios básicos. Hasta ahora la información que mostraban tus páginas procedía del propio código o de lo que escribía el usuario en un formulario, pero no se almacenaba de forma permanente. Las aplicaciones web profesionales necesitan guardar, consultar y modificar datos en una base de datos, y esa es la base de esta unidad.

A lo largo de la unidad aprenderás qué es un ORM y cómo Doctrine, el ORM que utiliza Symfony, permite trabajar con bases de datos relacionales utilizando objetos PHP en lugar de escribir consultas SQL a mano. Configurarás la conexión a la base de datos, crearás entidades que representan las tablas de tu aplicación y utilizarás migraciones para mantener el esquema de la base de datos versionado y sincronizado.

También definirás relaciones entre entidades, realizarás operaciones de inserción, consulta, modificación y borrado mediante el `EntityManager` y los repositorios, y escribirás consultas más avanzadas con DQL y QueryBuilder. Para disponer de datos con los que trabajar utilizarás fixtures, y finalmente integrarás todo lo aprendido con formularios vinculados a entidades y validación de datos.

Los conocimientos adquiridos en esta unidad te permitirán desarrollar aplicaciones web completas con persistencia de información, y servirán de base para las siguientes unidades, en las que incorporarás autenticación, seguridad y funcionalidades más avanzadas.

#### Objetivos de la unidad

Al finalizar esta unidad serás capaz de:

- Comprender qué es un ORM y el papel que desempeña Doctrine en una aplicación Symfony.
- Configurar la conexión a una base de datos y crearla desde la consola.
- Crear entidades con atributos PHP y conocer los principales tipos de columna.
- Generar y ejecutar migraciones para mantener sincronizado el esquema de la base de datos.
- Definir relaciones entre entidades: `ManyToOne`, `OneToMany`, `ManyToMany` y `OneToOne`.
- Insertar, consultar, modificar y eliminar datos mediante el `EntityManager` y los repositorios.
- Construir consultas personalizadas con DQL y QueryBuilder.
- Cargar datos de prueba mediante fixtures.
- Crear formularios vinculados a entidades y validar los datos introducidos.

#### Contenidos

La unidad se organiza en los siguientes apartados:

- Introducción a los ORM y a Doctrine.
- Configuración del proyecto y de la base de datos.
- Entidades y mapeo de campos.
- Migraciones.
- Relaciones entre entidades.
- Persistencia (CRUD) y repositorios.
- Consultas con DQL y QueryBuilder.
- Fixtures: datos de prueba.
- Formularios y validación con entidades.
- Actividades de aprendizaje.
- Actividades voluntarias.
- Actividad evaluable de la unidad.

#### Temporalización

La dedicación estimada para esta unidad es de **18 horas** (3 semanas a razón de 6 horas semanales) distribuidas entre el estudio de los contenidos, el desarrollo de ejemplos prácticos, la realización de las actividades de aprendizaje y la elaboración de la actividad evaluable.

#### Recomendaciones de estudio

Para aprovechar mejor la unidad se recomienda:

- Tener instalado y en funcionamiento un servidor MySQL o MariaDB antes de comenzar los ejercicios.
- Seguir los contenidos en el orden propuesto, ya que los conceptos se construyen de forma progresiva.
- Crear y ejecutar cada ejemplo práctico mientras se estudian los contenidos.
- Revisar siempre el fichero de migración generado antes de ejecutarlo.
- Consultar las tablas de la base de datos tras cada migración y cada carga de fixtures para comprobar el resultado.
- Utilizar el Profiler de Symfony para observar las consultas SQL que genera Doctrine.
- Practicar modificando las entidades de los ejemplos y generando nuevas migraciones.
- Consultar regularmente la documentación oficial de Doctrine y Symfony.

!!! tip "Consejo"

    Doctrine puede parecer complejo al principio. Céntrate en comprender el flujo básico: **entidad → migración → persistencia (`persist` + `flush`) → consulta con repositorio**. Si dominas este ciclo y recuerdas que `persist()` por sí solo no guarda nada hasta ejecutar `flush()`, el resto de conceptos de la unidad resultarán mucho más sencillos.

#### Navegación de la unidad

A continuación puedes acceder a los distintos apartados de la unidad:

- [Introducción a los ORM y a Doctrine](introduccion-orm-doctrine.md)
- [Configuración del proyecto y de la base de datos](configuracion-proyecto-base-datos.md)
- [Entidades y mapeo de campos](entidades.md)
- [Migraciones](migraciones.md)
- [Relaciones entre entidades](relaciones-entidades.md)
- [Persistencia (CRUD) y repositorios](persistencia-repositorios.md)
- [Consultas con DQL y QueryBuilder](consultas-dql-querybuilder.md)
- [Fixtures: datos de prueba](fixtures.md)
- [Formularios y validación con entidades](formularios-validacion.md)
- [Actividades de aprendizaje](actividades-aprendizaje.md)
- [Actividades voluntarias](actividades-voluntarias.md)
- [Actividad evaluable: aplicación «Empresa»](actividades-evaluables.md)

¡Comencemos a trabajar con bases de datos en Symfony!
