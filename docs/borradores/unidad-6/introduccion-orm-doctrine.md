# Introducción a los ORM y a Doctrine

## ¿Qué problema resuelve un ORM?

Las aplicaciones PHP trabajan con **objetos**, pero las bases de datos relacionales almacenan **filas en tablas**.
Esta diferencia se conoce como *desajuste objeto-relacional* (*object-relational impedance mismatch*).

Un **ORM** (*Object-Relational Mapping*) es una capa que traduce entre ambos mundos:

| Mundo PHP (objetos) | Mundo SQL (relacional) |
|---|---|
| Clase `Empleado` | Tabla `empleado` |
| Propiedad `$nombre` | Columna `nombre` |
| Objeto `new Empleado()` | Fila de la tabla |
| Referencia a otro objeto | Clave foránea |
| Colección de objetos | Filas relacionadas (`JOIN`) |

=== "Sin ORM (PDO)"

    ```php
    $stmt = $pdo->prepare('SELECT * FROM empleado WHERE id = :id');
    $stmt->execute(['id' => 3]);
    $fila = $stmt->fetch(PDO::FETCH_ASSOC);
    echo $fila['nombre'];
    ```

=== "Con Doctrine"

    ```php
    $empleado = $empleadoRepository->find(3);
    echo $empleado->getNombre();
    ```

### Ventajas e inconvenientes

| Ventajas | Inconvenientes |
|---|---|
| Menos código repetitivo | Curva de aprendizaje inicial |
| Independencia del gestor de BD (MySQL, PostgreSQL, SQLite…) | Consultas muy complejas pueden ser menos eficientes |
| Protección frente a inyección SQL (consultas parametrizadas) | Hay que entender qué SQL se genera por debajo |
| El esquema se versiona con migraciones | |
| El modelo de datos vive en clases PHP, fáciles de probar | |

## Doctrine

**Doctrine** es el ORM que usa Symfony por defecto. Se compone de varias capas:

```mermaid
graph TD
    A[Tu aplicación Symfony] --> B[Doctrine ORM<br/>entidades, repositorios, DQL]
    B --> C[Doctrine DBAL<br/>abstracción de la conexión y SQL]
    C --> D[PDO]
    D --> E[(MySQL / MariaDB / PostgreSQL / SQLite)]
```

- **DBAL** (*Database Abstraction Layer*): gestiona la conexión y ejecuta SQL de forma portable.
- **ORM**: construye sobre DBAL el mapeo de objetos, el `EntityManager`, los repositorios y el lenguaje **DQL**.
- **DoctrineBundle**: integra Doctrine en Symfony (configuración, comandos de consola, servicios).
- **Doctrine Migrations**: control de versiones del esquema de la BD.
- **Doctrine Fixtures**: carga de datos de prueba.

## Patrón Data Mapper

Doctrine implementa el patrón **Data Mapper**: las entidades son clases PHP normales (POPO, *Plain Old PHP Objects*)
que **no saben nada de la base de datos**. Quien las guarda y recupera es otra pieza: el `EntityManager`.

!!! info "Data Mapper vs Active Record"
    En frameworks como Laravel (Eloquent) se usa **Active Record**: el propio objeto tiene métodos
    `save()`, `delete()`… En Doctrine, en cambio, el objeto no se guarda a sí mismo:
    `$entityManager->persist($objeto)`.

## Conceptos clave

| Concepto | Descripción |
|---|---|
| **Entidad** (*Entity*) | Clase PHP mapeada a una tabla. Cada instancia representa una fila. |
| **EntityManager** | Objeto central: `persist()`, `remove()`, `flush()`, `find()`… |
| **Repositorio** (*Repository*) | Clase especializada en **consultar** una entidad (`find`, `findBy`, consultas propias). |
| **Unit of Work** | Mecanismo interno que registra los cambios en los objetos y los envía a la BD en `flush()`. |
| **Metadatos / Mapeo** | Información que relaciona clase↔tabla y propiedad↔columna (atributos PHP). |
| **DQL** | *Doctrine Query Language*: lenguaje parecido a SQL pero sobre **entidades**, no tablas. |
| **Migración** | Clase PHP que contiene el SQL para pasar de una versión del esquema a la siguiente. |

## Ciclo de vida de una entidad

```mermaid
stateDiagram-v2
    [*] --> Nueva: new Empleado()
    Nueva --> Gestionada: persist()
    Gestionada --> Gestionada: modificar propiedades
    Gestionada --> EnBD: flush() (INSERT / UPDATE)
    EnBD --> Gestionada: find() / findBy()
    Gestionada --> Eliminada: remove()
    Eliminada --> [*]: flush() (DELETE)
```

- **Nueva**: existe sólo en memoria, Doctrine no la conoce.
- **Gestionada** (*managed*): Doctrine vigila sus cambios.
- **Eliminada**: marcada para borrar en el próximo `flush()`.

!!! warning "Importante"
    `persist()` y `remove()` **no tocan la base de datos**. Sólo `flush()` ejecuta las sentencias SQL.
    Olvidar el `flush()` es el error más común de los principiantes.
