# Persistencia (CRUD) y repositorios

## El `EntityManager`

Se inyecta en los métodos del controlador por **autowiring**:

```php
use Doctrine\ORM\EntityManagerInterface;

public function crear(EntityManagerInterface $em): Response
{
    // ...
}
```

| Método | Efecto |
|---|---|
| `persist($obj)` | Pone el objeto bajo gestión de Doctrine (programa un `INSERT`) |
| `remove($obj)` | Programa un `DELETE` |
| `flush()` | **Ejecuta** en la BD todos los cambios pendientes (en una transacción) |
| `find(Clase::class, $id)` | Busca por clave primaria |
| `getRepository(Clase::class)` | Obtiene el repositorio de la entidad |
| `refresh($obj)` | Recarga el objeto desde la BD |
| `clear()` | Olvida todos los objetos gestionados |

## CRUD con Doctrine

=== "Create (INSERT)"

    ```php
    #[Route('/producto/nuevo', name: 'producto_nuevo')]
    public function nuevo(EntityManagerInterface $em): Response
    {
        $producto = new Producto();
        $producto->setNombre('Teclado mecánico');
        $producto->setPrecio('59.90');

        $em->persist($producto);   // lo pone en cola
        $em->flush();              // ejecuta el INSERT

        return new Response('Guardado con id ' . $producto->getId());
    }
    ```

    Tras el `flush()`, el objeto ya tiene su `id` asignado.

=== "Read (SELECT)"

    ```php
    #[Route('/producto/{id}', name: 'producto_ver', requirements: ['id' => '\d+'])]
    public function ver(int $id, ProductoRepository $repo): Response
    {
        $producto = $repo->find($id);

        if (!$producto) {
            throw $this->createNotFoundException("No existe el producto $id");
        }

        return $this->render('producto/ver.html.twig', ['producto' => $producto]);
    }
    ```

=== "Update (UPDATE)"

    ```php
    $producto = $repo->find($id);
    $producto->setPrecio('49.90');

    $em->flush();   // ¡No hace falta persist()! El objeto ya está gestionado
    ```

    Doctrine detecta qué propiedades han cambiado (*Unit of Work*) y genera un `UPDATE` sólo con ellas.

=== "Delete (DELETE)"

    ```php
    $producto = $repo->find($id);

    $em->remove($producto);
    $em->flush();
    ```

!!! tip "`MapEntity`: Symfony busca la entidad por ti"
    ```php
    #[Route('/producto/{id}', name: 'producto_ver')]
    public function ver(Producto $producto): Response   // busca por {id} y lanza 404 si no existe
    {
        return $this->render('producto/ver.html.twig', ['producto' => $producto]);
    }
    ```
    Para buscar por otro campo:
    ```php
    use Symfony\Bridge\Doctrine\Attribute\MapEntity;

    #[Route('/empleado/{numero}', name: 'empleado_ver')]
    public function ver(#[MapEntity(mapping: ['numero' => 'numero'])] Empleado $empleado): Response
    ```

## Repositorios

Cada entidad tiene su repositorio (`src/Repository/XRepository.php`), que hereda de `ServiceEntityRepository`
y se inyecta directamente como servicio:

```php
public function listar(OficinaRepository $oficinaRepository): Response
{
    $oficinas = $oficinaRepository->findAll();
    // ...
}
```

### Métodos de búsqueda incluidos

| Método | Devuelve | Ejemplo |
|---|---|---|
| `find($id)` | Objeto o `null` | `$repo->find(5)` |
| `findAll()` | `array` de objetos | `$repo->findAll()` |
| `findBy($criterios, $orden, $limit, $offset)` | `array` | `$repo->findBy(['ciudad' => 'Valencia'], ['nombre' => 'ASC'], 10)` |
| `findOneBy($criterios)` | Objeto o `null` | `$repo->findOneBy(['numero' => 3])` |
| `count($criterios)` | `int` | `$repo->count(['ciudad' => 'Valencia'])` |

```php
// SELECT * FROM empleado WHERE puesto = 'Analista' AND edad = 30 ORDER BY apellidos ASC
$empleados = $empleadoRepository->findBy(
    ['puesto' => 'Analista', 'edad' => 30],
    ['apellidos' => 'ASC']
);

// Métodos mágicos (equivalentes a findBy / findOneBy)
$empleado  = $empleadoRepository->findOneByEmail('ana@empresa.com');
$analistas = $empleadoRepository->findByPuesto('Analista');
```

!!! warning "Los criterios usan nombres de **propiedades**, no de columnas"
    Se escribe `['fechaAlta' => ...]` (propiedad PHP) y no `['fecha_alta' => ...]` (columna SQL).

### Cuándo devuelve `null`

`find()` y `findOneBy()` devuelven `null` si no hay resultado. **Siempre hay que comprobarlo**:

```php
$empleado = $empleadoRepository->findOneBy(['numero' => $numero]);

if ($empleado === null) {
    $this->addFlash('error', "El empleado nº $numero no existe");
    return $this->redirectToRoute('inicio');
}
```

## Mostrar los datos en Twig

```twig
<table>
    {% for oficina in oficinas %}
        <tr>
            <td>{{ oficina.numero }}</td>
            <td>{{ oficina.nombre }}</td>
            <td>{{ oficina.empleados|length }} empleados</td>
        </tr>
    {% else %}
        <tr><td colspan="3">No hay oficinas.</td></tr>
    {% endfor %}
</table>
```

Twig traduce `oficina.nombre` a `getNombre()` automáticamente.

## Transacciones y control de errores

`flush()` ya se ejecuta en una transacción. Para capturar errores de BD (por ejemplo, un `UNIQUE` duplicado):

```php
use Doctrine\DBAL\Exception\UniqueConstraintViolationException;

try {
    $em->persist($empleado);
    $em->flush();
} catch (UniqueConstraintViolationException $e) {
    $this->addFlash('error', 'Ya existe un empleado con ese número o email.');
}
```

!!! note
    Tras una excepción en `flush()`, el `EntityManager` **se cierra** y no se puede reutilizar en esa petición.
    Lo más cómodo es **validar antes** (ver [Formularios y validación con entidades](formularios-validacion.md), `UniqueEntity`).

## Mensajes flash

Mensajes que se muestran una sola vez tras una redirección:

```php
$this->addFlash('success', 'Oficina creada correctamente');
return $this->redirectToRoute('oficinas');
```

```twig
{% for tipo, mensajes in app.flashes %}
    {% for mensaje in mensajes %}
        <div class="alerta alerta-{{ tipo }}">{{ mensaje }}</div>
    {% endfor %}
{% endfor %}
```
