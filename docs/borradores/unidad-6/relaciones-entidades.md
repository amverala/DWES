# Relaciones entre entidades

En una BD relacional, las tablas se relacionan mediante **claves foráneas**. En Doctrine, las relaciones se
expresan entre **objetos**: una propiedad de `Empleado` contiene un objeto `Oficina`, no un número.

## Tipos de relación

| Relación | Ejemplo | Implementación SQL |
|---|---|---|
| **ManyToOne** | Muchos empleados → una oficina | Clave foránea en la tabla «muchos» |
| **OneToMany** | Una oficina → muchos empleados | (lado inverso de ManyToOne) |
| **ManyToMany** | Alumnos ↔ cursos | Tabla intermedia |
| **OneToOne** | Usuario ↔ perfil | Clave foránea única |

```mermaid
erDiagram
    OFICINA ||--o{ EMPLEADO : "tiene"
    OFICINA {
        int id PK
        int numero
        string nombre
        string direccion
        string ciudad
    }
    EMPLEADO {
        int id PK
        int numero
        string nombre
        string apellidos
        int edad
        string puesto
        string email
        int oficina_id FK
    }
```

## Lado propietario y lado inverso

!!! info "Concepto fundamental"
    - **Lado propietario** (*owning side*): el que tiene la **clave foránea** en la BD. Es el único
      que Doctrine mira para guardar la relación. En `ManyToOne` es siempre el lado «Many».
    - **Lado inverso** (*inverse side*): es opcional, sirve para **navegar** en sentido contrario
      (`$oficina->getEmpleados()`). Se enlaza con `mappedBy`.

Por eso, para **guardar** una relación hay que rellenar siempre el lado propietario:

```php
$empleado->setOficina($oficina);   // ✔ esto es lo que se guarda en la BD
```

## ManyToOne (unidireccional)

La más habitual. Sólo `Empleado` conoce a `Oficina`.

```bash
symfony console make:entity Empleado
# New property name: oficina
# Field type: relation
# What class should this entity be related to?: Oficina
# Relationship type: ManyToOne
# Is the Empleado.oficina property allowed to be null? no
# Do you want to add a new property to Oficina so that you can access/update Empleado objects from it? (yes/no): no
```

```php title="src/Entity/Empleado.php"
#[ORM\ManyToOne(targetEntity: Oficina::class)]
#[ORM\JoinColumn(nullable: false)]
private ?Oficina $oficina = null;

public function getOficina(): ?Oficina
{
    return $this->oficina;
}

public function setOficina(?Oficina $oficina): static
{
    $this->oficina = $oficina;

    return $this;
}
```

Se crea la columna `oficina_id` con su clave foránea. En Twig: `{{ empleado.oficina.nombre }}`.

## OneToMany / ManyToOne (bidireccional)

Si respondemos **yes** a la última pregunta del asistente, se añade el lado inverso en `Oficina`:

=== "Oficina (lado inverso)"

    ```php
    #[ORM\OneToMany(targetEntity: Empleado::class, mappedBy: 'oficina')]
    private Collection $empleados;

    public function __construct()
    {
        $this->empleados = new ArrayCollection();
    }

    /** @return Collection<int, Empleado> */
    public function getEmpleados(): Collection
    {
        return $this->empleados;
    }

    public function addEmpleado(Empleado $empleado): static
    {
        if (!$this->empleados->contains($empleado)) {
            $this->empleados->add($empleado);
            $empleado->setOficina($this);   // mantiene sincronizado el lado propietario
        }

        return $this;
    }

    public function removeEmpleado(Empleado $empleado): static
    {
        if ($this->empleados->removeElement($empleado)) {
            if ($empleado->getOficina() === $this) {
                $empleado->setOficina(null);
            }
        }

        return $this;
    }
    ```

=== "Empleado (lado propietario)"

    ```php
    #[ORM\ManyToOne(targetEntity: Oficina::class, inversedBy: 'empleados')]
    #[ORM\JoinColumn(nullable: false)]
    private ?Oficina $oficina = null;
    ```

Uso:

```php
foreach ($oficina->getEmpleados() as $empleado) {
    echo $empleado->getNombre();
}
echo count($oficina->getEmpleados());
```

!!! note "`Collection` y `ArrayCollection`"
    Las relaciones «a muchos» se representan con la interfaz `Doctrine\Common\Collections\Collection`.
    **Hay que inicializarla en el constructor** con `new ArrayCollection()`. Funciona casi como un `array`:
    `count()`, `foreach`, `contains()`, `add()`, `removeElement()`, `filter()`, `map()`...

## ManyToMany

Ejemplo: un alumno se matricula en varios cursos y un curso tiene varios alumnos. Doctrine crea
automáticamente la **tabla intermedia** `alumno_curso`.

```php title="src/Entity/Alumno.php"
#[ORM\ManyToMany(targetEntity: Curso::class, inversedBy: 'alumnos')]
private Collection $cursos;

public function __construct()
{
    $this->cursos = new ArrayCollection();
}

public function addCurso(Curso $curso): static
{
    if (!$this->cursos->contains($curso)) {
        $this->cursos->add($curso);
    }

    return $this;
}
```

```php title="src/Entity/Curso.php"
#[ORM\ManyToMany(targetEntity: Alumno::class, mappedBy: 'cursos')]
private Collection $alumnos;
```

!!! warning "ManyToMany con datos extra"
    Si la relación necesita atributos propios (nota, fecha de matrícula…), **no sirve ManyToMany**.
    Hay que crear una **entidad intermedia** (`Matricula`) con dos relaciones `ManyToOne`.

## OneToOne

```php title="src/Entity/Usuario.php"
#[ORM\OneToOne(targetEntity: Perfil::class, cascade: ['persist', 'remove'])]
#[ORM\JoinColumn(nullable: true)]
private ?Perfil $perfil = null;
```

## Opciones importantes

### `JoinColumn`

| Opción | Efecto |
|---|---|
| `nullable: false` | La clave foránea es obligatoria (todo empleado **debe** tener oficina) |
| `onDelete: 'CASCADE'` | Si se borra la oficina, la BD borra sus empleados |
| `onDelete: 'SET NULL'` | Si se borra la oficina, `oficina_id` pasa a `NULL` (requiere `nullable: true`) |
| `name: 'id_oficina'` | Nombre de la columna |

!!! example "Qué ocurre al borrar una oficina con empleados"
    Sin `onDelete`, MySQL **rechaza** el borrado por la clave foránea (`Integrity constraint violation`).
    Debes decidir la política: prohibirlo, borrar en cascada o poner a `NULL`.

### `cascade` (a nivel de Doctrine, no de BD)

```php
#[ORM\OneToMany(targetEntity: Empleado::class, mappedBy: 'oficina', cascade: ['persist'], orphanRemoval: true)]
private Collection $empleados;
```

| Opción | Efecto |
|---|---|
| `cascade: ['persist']` | Al hacer `persist($oficina)` también se persisten sus empleados nuevos |
| `cascade: ['remove']` | Al borrar la oficina se borran los empleados |
| `orphanRemoval: true` | Un empleado quitado de la colección se borra de la BD |

### Carga perezosa (*lazy loading*)

Por defecto, los objetos relacionados **no se cargan hasta que se usan**: Doctrine devuelve un *proxy* y
ejecuta la consulta al acceder por primera vez.

!!! failure "El problema N+1"
    Si listas 100 empleados y en cada iteración llamas a `$empleado->getOficina()->getNombre()`, Doctrine puede
    lanzar **1 consulta** para los empleados **+ 100 consultas** para las oficinas.
    **Solución**: un `JOIN` con `addSelect` en el repositorio (ver [Consultas con DQL y QueryBuilder](consultas-dql-querybuilder.md)).

## Resumen de atributos

```php
// Muchos empleados -> una oficina (lado propietario, tiene la FK)
#[ORM\ManyToOne(targetEntity: Oficina::class, inversedBy: 'empleados')]
#[ORM\JoinColumn(nullable: false, onDelete: 'RESTRICT')]

// Una oficina -> muchos empleados (lado inverso)
#[ORM\OneToMany(targetEntity: Empleado::class, mappedBy: 'oficina')]

// Muchos a muchos
#[ORM\ManyToMany(targetEntity: Curso::class, inversedBy: 'alumnos')]

// Uno a uno
#[ORM\OneToOne(targetEntity: Perfil::class)]
```
