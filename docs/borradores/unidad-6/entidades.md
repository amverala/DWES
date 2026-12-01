# Entidades y mapeo de campos

Una **entidad** es una clase PHP en `src/Entity/` cuyos atributos (`#[ORM\...]`) indican a Doctrine
cómo se almacena en la base de datos.

## Crear una entidad con el asistente

```bash
symfony console make:entity Producto
```

El asistente pregunta nombre, tipo, longitud y si admite `null` de cada campo. Para terminar, pulsa
**Enter** con el nombre del campo vacío.

```text
 New property name (press <return> to stop adding fields):
 > nombre

 Field type (enter ? to see all types) [string]:
 >

 Field length [255]:
 > 100

 Can this field be null in the database (nullable) (yes/no) [no]:
 >
```

Genera dos clases:

- `src/Entity/Producto.php` → la entidad.
- `src/Repository/ProductoRepository.php` → su repositorio.

Para **añadir campos** a una entidad que ya existe, ejecuta de nuevo `make:entity Producto`.

## Anatomía de una entidad

```php title="src/Entity/Producto.php"
<?php

namespace App\Entity;

use App\Repository\ProductoRepository;
use Doctrine\DBAL\Types\Types;
use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity(repositoryClass: ProductoRepository::class)]   // (1)!
#[ORM\Table(name: 'productos')]                              // (2)!
class Producto
{
    #[ORM\Id]                                                // (3)!
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 100)]                               // (4)!
    private ?string $nombre = null;

    #[ORM\Column(type: Types::DECIMAL, precision: 8, scale: 2)]
    private ?string $precio = null;

    #[ORM\Column(type: Types::TEXT, nullable: true)]         // (5)!
    private ?string $descripcion = null;

    #[ORM\Column]
    private ?bool $activo = true;

    #[ORM\Column(type: Types::DATETIME_IMMUTABLE)]
    private ?\DateTimeImmutable $creadoEn = null;

    public function getId(): ?int
    {
        return $this->id;
    }

    public function getNombre(): ?string
    {
        return $this->nombre;
    }

    public function setNombre(string $nombre): static
    {
        $this->nombre = $nombre;

        return $this;
    }

    // ... resto de getters y setters
}
```

1. Marca la clase como entidad y la asocia con su repositorio.
2. Opcional. Si se omite, la tabla se llama como la clase en *snake_case* (`producto`).
3. Clave primaria autoincremental. **No tiene setter**: la genera la BD.
4. `length` define el `VARCHAR(100)`. Si se omite, es 255.
5. `nullable: true` permite `NULL` en la columna.

!!! note "Propiedades nullable en PHP"
    Las propiedades se declaran `?string` y con valor inicial `null` porque, al hacer `new Producto()`,
    todavía no tienen valor. No significa que la columna sea nullable: eso lo decide `nullable: true`.

## Tipos de datos

| Tipo Doctrine | Constante `Types::` | Tipo PHP | Tipo SQL (MySQL) |
|---|---|---|---|
| `string` | `Types::STRING` | `string` | `VARCHAR(n)` |
| `text` | `Types::TEXT` | `string` | `LONGTEXT` |
| `integer` | `Types::INTEGER` | `int` | `INT` |
| `smallint` | `Types::SMALLINT` | `int` | `SMALLINT` |
| `bigint` | `Types::BIGINT` | `string` | `BIGINT` |
| `boolean` | `Types::BOOLEAN` | `bool` | `TINYINT(1)` |
| `decimal` | `Types::DECIMAL` | `string` | `NUMERIC(p,s)` |
| `float` | `Types::FLOAT` | `float` | `DOUBLE` |
| `date_immutable` | `Types::DATE_IMMUTABLE` | `DateTimeImmutable` | `DATE` |
| `datetime_immutable` | `Types::DATETIME_IMMUTABLE` | `DateTimeImmutable` | `DATETIME` |
| `time_immutable` | `Types::TIME_IMMUTABLE` | `DateTimeImmutable` | `TIME` |
| `json` | `Types::JSON` | `array` | `JSON` |
| `uuid` | `'uuid'` | `Symfony\Component\Uid\Uuid` | `CHAR(36)` / `BINARY(16)` |

!!! warning "`decimal` y `bigint` llegan como `string`"
    Para no perder precisión, Doctrine devuelve los `decimal` como cadena. Si necesitas operar con
    ellos, convierte (`(float) $producto->getPrecio()`) o usa `bcmath`. **Para dinero, nunca `float`.**

## Opciones de `#[ORM\Column]`

| Opción | Ejemplo | Efecto |
|---|---|---|
| `type` | `type: Types::TEXT` | Tipo de dato |
| `length` | `length: 100` | Longitud (sólo `string`) |
| `nullable` | `nullable: true` | Admite `NULL` |
| `unique` | `unique: true` | Restricción `UNIQUE` |
| `name` | `name: 'fecha_alta'` | Nombre de la columna |
| `precision` / `scale` | `precision: 8, scale: 2` | Dígitos totales / decimales |
| `options` | `options: ['default' => 0]` | Opciones específicas del SGBD (valor por defecto…) |
| `enumType` | `enumType: Estado::class` | Mapea un `enum` de PHP |

## Clave primaria

=== "Autoincremental (por defecto)"

    ```php
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;
    ```

=== "UUID"

    ```php
    use Symfony\Bridge\Doctrine\IdGenerator\UuidGenerator;
    use Symfony\Component\Uid\Uuid;

    #[ORM\Id]
    #[ORM\Column(type: 'uuid', unique: true)]
    #[ORM\GeneratedValue(strategy: 'CUSTOM')]
    #[ORM\CustomIdGenerator(class: UuidGenerator::class)]
    private ?Uuid $id = null;
    ```

=== "Asignada por nosotros"

    ```php
    #[ORM\Id]
    #[ORM\Column(length: 9)]
    private ?string $dni = null;   // sin GeneratedValue: la fijamos nosotros
    ```

!!! tip "¿Y el campo `numero` de la práctica?"
    Aunque `numero` identifique al empleado u oficina para el usuario, lo habitual es mantener un `id`
    autoincremental como clave primaria técnica y declarar `numero` como columna **`unique: true`**.
    Así las relaciones usan una clave estable, y `numero` se puede cambiar si hace falta.

## Enumerados de PHP

```php title="src/Enum/Estado.php"
<?php

namespace App\Enum;

enum Estado: string
{
    case Activo = 'activo';
    case Baja = 'baja';
}
```

```php
#[ORM\Column(enumType: Estado::class)]
private Estado $estado = Estado::Activo;
```

## Índices y restricciones a nivel de tabla

```php
use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
#[ORM\Table(name: 'empleado')]
#[ORM\Index(columns: ['apellidos', 'nombre'], name: 'idx_nombre_completo')]
#[ORM\UniqueConstraint(name: 'uniq_email', columns: ['email'])]
class Empleado { /* ... */ }
```

## Callbacks de ciclo de vida

Permiten ejecutar código automáticamente cuando la entidad se guarda o actualiza.

```php
#[ORM\Entity]
#[ORM\HasLifecycleCallbacks]
class Producto
{
    #[ORM\PrePersist]
    public function alCrear(): void
    {
        $this->creadoEn = new \DateTimeImmutable();
    }
}
```

Eventos disponibles: `PrePersist`, `PostPersist`, `PreUpdate`, `PostUpdate`, `PreRemove`, `PostRemove`, `PostLoad`.

## Buenas prácticas

- **Nombres de clases en singular** (`Empleado`, no `Empleados`) y propiedades en `camelCase`.
- Usa `DateTimeImmutable` en lugar de `DateTime`.
- No pongas lógica de consultas en la entidad: va en el **repositorio**.
- Revisa el mapeo con `symfony console doctrine:schema:validate`.
- Muestra el mapeo de una entidad con `symfony console doctrine:mapping:info`.
