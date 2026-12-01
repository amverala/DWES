# Fixtures: datos de prueba

Las **fixtures** son clases que insertan datos de ejemplo en la BD. Sirven para:

- Tener datos con los que trabajar en desarrollo sin introducirlos a mano.
- Que **todo el equipo** parta de los mismos datos.
- Reiniciar la BD a un estado conocido en cualquier momento.

## Instalación

```bash
composer require --dev orm-fixtures
```

Se instala `doctrine/doctrine-fixtures-bundle` y se crea `src/DataFixtures/AppFixtures.php`.

!!! note "`--dev`"
    Las fixtures sólo se usan en desarrollo, por eso se instalan como dependencia de desarrollo.

## Una clase de fixtures

```php title="src/DataFixtures/ProductoFixtures.php"
<?php

namespace App\DataFixtures;

use App\Entity\Producto;
use Doctrine\Bundle\FixturesBundle\Fixture;
use Doctrine\Persistence\ObjectManager;

class ProductoFixtures extends Fixture
{
    public function load(ObjectManager $manager): void
    {
        for ($i = 1; $i <= 10; $i++) {
            $producto = new Producto();
            $producto->setNombre("Producto $i");
            $producto->setPrecio((string) (10 * $i));
            $manager->persist($producto);
        }

        $manager->flush();   // un único flush al final
    }
}
```

## Cargar los datos

```bash
symfony console doctrine:fixtures:load
```

!!! danger "Atención: **borra** la base de datos antes de cargar"
    Por defecto el comando **vacía todas las tablas** (`TRUNCATE`/`DELETE`) y luego inserta las fixtures.
    Para **añadir** sin borrar: `--append`. Para cargar sólo ciertos grupos: `--group=oficinas`.

| Opción | Efecto |
|---|---|
| `--append` | No purga la BD, añade los datos |
| `--group=nombre` | Carga sólo las fixtures de ese grupo |
| `-n` / `--no-interaction` | No pide confirmación |

## Separar datos y lógica: el directorio `Data`

Una buena práctica es **separar los datos de la clase que los inserta**. Los datos se guardan en clases
sencillas dentro de `src/DataFixtures/Data/`:

```text
src/
└── DataFixtures/
    ├── Data/
    │   ├── OficinaData.php       ← sólo contiene el array de datos
    │   └── EmpleadoData.php
    ├── OficinaFixtures.php        ← recorre los datos y persiste
    └── EmpleadoFixtures.php
```

```php title="src/DataFixtures/Data/OficinaData.php"
<?php

namespace App\DataFixtures\Data;

class OficinaData
{
    public const OFICINAS = [
        ['numero' => 1, 'nombre' => 'Sede Central', 'direccion' => 'Calle Mayor 10', 'ciudad' => 'Castellón'],
        ['numero' => 2, 'nombre' => 'Delegación Norte', 'direccion' => 'Av. del Mar 25', 'ciudad' => 'Valencia'],
    ];
}
```

## Relaciones entre fixtures: `addReference` y `getReference`

Un empleado necesita una oficina **ya existente**. Para pasarse objetos entre fixtures se usan **referencias**.

```php title="src/DataFixtures/OficinaFixtures.php (fragmento)"
$manager->persist($oficina);
$this->addReference('oficina_' . $datos['numero'], $oficina);   // guardamos la referencia
```

```php title="src/DataFixtures/EmpleadoFixtures.php (fragmento)"
$oficina = $this->getReference('oficina_' . $datos['oficina'], Oficina::class);
$empleado->setOficina($oficina);
```

Y hay que indicar **el orden**: las oficinas deben cargarse antes que los empleados.

```php
use Doctrine\Common\DataFixtures\DependentFixtureInterface;

class EmpleadoFixtures extends Fixture implements DependentFixtureInterface
{
    public function getDependencies(): array
    {
        return [OficinaFixtures::class];   // se ejecuta DESPUÉS de OficinaFixtures
    }
}
```

## Grupos de fixtures

```php
use Doctrine\Bundle\FixturesBundle\FixtureGroupInterface;

class OficinaFixtures extends Fixture implements FixtureGroupInterface
{
    public static function getGroups(): array
    {
        return ['oficinas'];
    }
}
```

```bash
symfony console doctrine:fixtures:load --group=oficinas --append
```

## Generar datos aleatorios con Faker (opcional)

```bash
composer require --dev fakerphp/faker
```

```php
use Faker\Factory;

public function load(ObjectManager $manager): void
{
    $faker = Factory::create('es_ES');

    for ($i = 1; $i <= 50; $i++) {
        $empleado = new Empleado();
        $empleado->setNumero($i);
        $empleado->setNombre($faker->firstName());
        $empleado->setApellidos($faker->lastName() . ' ' . $faker->lastName());
        $empleado->setEdad($faker->numberBetween(20, 64));
        $empleado->setEmail($faker->unique()->safeEmail());
        // ...
    }
}
```

## Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| `Reference to "x" does not exist` | `OficinaFixtures` no se ha cargado antes | Implementar `DependentFixtureInterface` |
| `Duplicate entry ... for key numero` | Dos filas con el mismo valor `unique` | Revisar los datos |
| `Integrity constraint violation: 1048 ... cannot be null` | Falta un campo obligatorio | Rellenar todos los `setX()` |
| `Class "...Fixture" not found` | Namespace incorrecto | Comprobar `namespace` y nombre del fichero |
