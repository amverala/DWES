# Actividades de aprendizaje

!!! abstract "Cómo trabajar estas actividades"
    Son actividades **guiadas y resueltas**. Hazlas en tu ordenador siguiendo los pasos y
    comprueba que obtienes el mismo resultado. Todas forman un proyecto único llamado **`tienda`**.

---

## Actividad 1 · Proyecto y base de datos

!!! example "Enunciado"
    Crea un proyecto Symfony `tienda`, configura la conexión a MySQL y crea la BD `tienda`.

**Solución**

```bash
symfony new tienda --webapp
cd tienda
```

```dotenv title=".env.local"
DATABASE_URL="mysql://root:@127.0.0.1:3306/tienda?serverVersion=8.0.32&charset=utf8mb4"
```

```bash
symfony console doctrine:database:create
symfony server:start
```

**Comprobación**: la web de bienvenida de Symfony carga en `https://127.0.0.1:8000` y el comando de creación
muestra `Created database tienda`.

---

## Actividad 2 · Primera entidad

!!! example "Enunciado"
    Crea la entidad `Producto` con: `nombre` (string 100), `precio` (decimal 8,2), `stock` (integer),
    `descripcion` (text, nullable) y `activo` (boolean).

**Solución**

```bash
symfony console make:entity Producto
```

Responde al asistente campo a campo. El resultado debe ser similar a:

```php title="src/Entity/Producto.php"
#[ORM\Entity(repositoryClass: ProductoRepository::class)]
class Producto
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 100)]
    private ?string $nombre = null;

    #[ORM\Column(type: Types::DECIMAL, precision: 8, scale: 2)]
    private ?string $precio = null;

    #[ORM\Column]
    private ?int $stock = null;

    #[ORM\Column(type: Types::TEXT, nullable: true)]
    private ?string $descripcion = null;

    #[ORM\Column]
    private ?bool $activo = null;
    // getters y setters...
}
```

---

## Actividad 3 · Migración y comprobación en la BD

!!! example "Enunciado"
    Genera la migración, ejecútala y verifica con SQL que la tabla existe.

**Solución**

```bash
symfony console make:migration
symfony console doctrine:migrations:migrate
symfony console dbal:run-sql "DESCRIBE producto"
```

!!! question "Preguntas de comprobación"
    1. ¿Qué tabla nueva aparece además de `producto`? → `doctrine_migration_versions`.
    2. ¿Qué tipo SQL tiene la columna `precio`? → `NUMERIC(8, 2)`.
    3. ¿Qué ocurre si vuelves a ejecutar `migrate`? → «Already at latest version», no hace nada.

---

## Actividad 4 · Modificar una entidad ya migrada

!!! example "Enunciado"
    Añade a `Producto` el campo `referencia` (string 20, único, **nullable**). Genera y ejecuta la migración.
    Después **deshaz** la migración y vuelve a aplicarla.

**Solución**

```bash
symfony console make:entity Producto        # referencia, string, 20, nullable: yes
```

Añade manualmente `unique: true`:

```php
#[ORM\Column(length: 20, nullable: true, unique: true)]
private ?string $referencia = null;
```

```bash
symfony console make:migration
symfony console doctrine:migrations:migrate
symfony console doctrine:migrations:migrate prev     # deshace: ejecuta down()
symfony console doctrine:migrations:migrate          # vuelve a aplicarla
```

---

## Actividad 5 · Insertar y listar productos

!!! example "Enunciado"
    Crea un controlador `ProductoController` con:

    - `/producto/nuevo` → inserta un producto fijo y muestra su `id`.
    - `/productos` → lista todos los productos en una tabla Twig.

**Solución**

```bash
symfony console make:controller ProductoController
```

```php title="src/Controller/ProductoController.php"
<?php

namespace App\Controller;

use App\Entity\Producto;
use App\Repository\ProductoRepository;
use Doctrine\ORM\EntityManagerInterface;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

class ProductoController extends AbstractController
{
    #[Route('/producto/nuevo', name: 'producto_nuevo')]
    public function nuevo(EntityManagerInterface $em): Response
    {
        $producto = new Producto();
        $producto->setNombre('Ratón inalámbrico');
        $producto->setPrecio('19.95');
        $producto->setStock(25);
        $producto->setActivo(true);

        $em->persist($producto);
        $em->flush();

        return new Response('Producto guardado con id ' . $producto->getId());
    }

    #[Route('/productos', name: 'producto_lista')]
    public function lista(ProductoRepository $repo): Response
    {
        return $this->render('producto/lista.html.twig', [
            'productos' => $repo->findAll(),
        ]);
    }
}
```

```twig title="templates/producto/lista.html.twig"
{% extends 'base.html.twig' %}

{% block body %}
<h1>Productos</h1>
<table border="1" cellpadding="6">
    <tr><th>ID</th><th>Nombre</th><th>Precio</th><th>Stock</th></tr>
    {% for p in productos %}
        <tr>
            <td>{{ p.id }}</td>
            <td>{{ p.nombre }}</td>
            <td>{{ p.precio|number_format(2, ',', '.') }} €</td>
            <td>{{ p.stock }}</td>
        </tr>
    {% else %}
        <tr><td colspan="4">No hay productos</td></tr>
    {% endfor %}
</table>
{% endblock %}
```

---

## Actividad 6 · Relación ManyToOne: categorías

!!! example "Enunciado"
    Crea la entidad `Categoria` (`nombre`) y relaciona `Producto` con ella (**muchos productos → una categoría**,
    obligatoria). Migra y comprueba la clave foránea.

**Solución**

```bash
symfony console make:entity Categoria            # nombre (string 50)
symfony console make:entity Producto             # categoria -> relation -> Categoria -> ManyToOne -> not null
                                                 # añadir "productos" en Categoria: yes
symfony console make:migration
symfony console doctrine:migrations:migrate
```

```sql
SHOW CREATE TABLE producto;
-- ... CONSTRAINT FK_... FOREIGN KEY (categoria_id) REFERENCES categoria (id)
```

---

## Actividad 7 · Fixtures con relaciones

!!! example "Enunciado"
    Carga 3 categorías y 9 productos (3 por categoría) con fixtures.

**Solución**

```bash
composer require --dev orm-fixtures
```

```php title="src/DataFixtures/CategoriaFixtures.php"
<?php

namespace App\DataFixtures;

use App\Entity\Categoria;
use Doctrine\Bundle\FixturesBundle\Fixture;
use Doctrine\Persistence\ObjectManager;

class CategoriaFixtures extends Fixture
{
    public const NOMBRES = ['Periféricos', 'Monitores', 'Almacenamiento'];

    public function load(ObjectManager $manager): void
    {
        foreach (self::NOMBRES as $i => $nombre) {
            $categoria = new Categoria();
            $categoria->setNombre($nombre);
            $manager->persist($categoria);
            $this->addReference('categoria_' . $i, $categoria);
        }

        $manager->flush();
    }
}
```

```php title="src/DataFixtures/ProductoFixtures.php"
<?php

namespace App\DataFixtures;

use App\Entity\Categoria;
use App\Entity\Producto;
use Doctrine\Bundle\FixturesBundle\Fixture;
use Doctrine\Common\DataFixtures\DependentFixtureInterface;
use Doctrine\Persistence\ObjectManager;

class ProductoFixtures extends Fixture implements DependentFixtureInterface
{
    public function load(ObjectManager $manager): void
    {
        for ($i = 1; $i <= 9; $i++) {
            $producto = new Producto();
            $producto->setNombre("Producto $i");
            $producto->setPrecio((string) (5 * $i + 0.99));
            $producto->setStock($i * 3);
            $producto->setActivo($i % 4 !== 0);
            $producto->setCategoria($this->getReference('categoria_' . ($i % 3), Categoria::class));
            $manager->persist($producto);
        }

        $manager->flush();
    }

    public function getDependencies(): array
    {
        return [CategoriaFixtures::class];
    }
}
```

```bash
symfony console doctrine:fixtures:load
```

---

## Actividad 8 · Consultas con QueryBuilder

!!! example "Enunciado"
    En `ProductoRepository` crea:

    1. `findActivosPorPrecio(float $max)`: productos activos con precio ≤ `$max`, ordenados de menor a mayor.
    2. `findConCategoria()`: todos los productos cargando su categoría con un `JOIN`.
    3. `contarPorCategoria()`: nombre de la categoría y nº de productos.

**Solución**

```php title="src/Repository/ProductoRepository.php"
public function findActivosPorPrecio(float $max): array
{
    return $this->createQueryBuilder('p')
        ->andWhere('p.activo = true')
        ->andWhere('p.precio <= :max')
        ->setParameter('max', $max)
        ->orderBy('p.precio', 'ASC')
        ->getQuery()
        ->getResult();
}

public function findConCategoria(): array
{
    return $this->createQueryBuilder('p')
        ->innerJoin('p.categoria', 'c')
        ->addSelect('c')
        ->orderBy('c.nombre', 'ASC')
        ->addOrderBy('p.nombre', 'ASC')
        ->getQuery()
        ->getResult();
}

public function contarPorCategoria(): array
{
    return $this->createQueryBuilder('p')
        ->select('c.nombre AS categoria, COUNT(p.id) AS total')
        ->innerJoin('p.categoria', 'c')
        ->groupBy('c.id')
        ->getQuery()
        ->getArrayResult();
}
```

```php title="Uso en el controlador"
#[Route('/productos/baratos/{max}', name: 'producto_baratos', requirements: ['max' => '\d+(\.\d+)?'])]
public function baratos(float $max, ProductoRepository $repo): Response
{
    return $this->render('producto/lista.html.twig', [
        'productos' => $repo->findActivosPorPrecio($max),
    ]);
}
```

---

## Actividad 9 · Editar y borrar con `MapEntity`

!!! example "Enunciado"
    Crea `/producto/{id}/borrar` que elimine un producto y redirija al listado con un mensaje flash.
    Si no existe, debe dar un error 404.

**Solución**

```php
#[Route('/producto/{id}/borrar', name: 'producto_borrar', requirements: ['id' => '\d+'])]
public function borrar(Producto $producto, EntityManagerInterface $em): Response
{
    // Si el id no existe, Symfony ya lanza un 404 automáticamente
    $nombre = $producto->getNombre();

    $em->remove($producto);
    $em->flush();

    $this->addFlash('success', "Producto «$nombre» eliminado");
    return $this->redirectToRoute('producto_lista');
}
```

!!! warning "Borrar con GET no es buena práctica"
    En una aplicación real el borrado se hace con `POST` y un **token CSRF**. Lo veremos en las actividades
    voluntarias.
