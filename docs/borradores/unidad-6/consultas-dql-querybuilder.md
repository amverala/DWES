# Consultas con DQL y QueryBuilder

Cuando `findBy()` no es suficiente (`LIKE`, rangos, `JOIN`, agrupaciones…), escribimos **consultas propias en
el repositorio**. Doctrine ofrece tres formas:

| Opción | Cuándo usarla |
|---|---|
| **QueryBuilder** | Consultas dinámicas o construidas por partes (la más habitual) |
| **DQL** | Consultas fijas, escritas como texto |
| **SQL nativo** | Casos extremos (funciones propias del SGBD) |

!!! info "DQL consulta entidades, no tablas"
    En DQL se escribe `FROM App\Entity\Empleado e` y `e.nombre` (propiedades), no `FROM empleado` ni columnas.

## QueryBuilder

```php title="src/Repository/EmpleadoRepository.php"
/**
 * @return Empleado[]
 */
public function findMayoresDe(int $edad): array
{
    return $this->createQueryBuilder('e')       // 'e' es el alias de Empleado
        ->andWhere('e.edad > :edad')
        ->setParameter('edad', $edad)
        ->orderBy('e.apellidos', 'ASC')
        ->getQuery()
        ->getResult();
}
```

Uso desde el controlador:

```php
$empleados = $empleadoRepository->findMayoresDe(40);
```

!!! danger "Nunca concatenes variables en la consulta"
    ```php
    ->andWhere("e.edad > $edad")          // ✘ inyección SQL
    ->andWhere('e.edad > :edad')->setParameter('edad', $edad)   // ✔
    ```

### Métodos de resultado

| Método | Devuelve |
|---|---|
| `getResult()` | `array` de objetos |
| `getOneOrNullResult()` | Un objeto o `null` (lanza excepción si hay más de uno) |
| `getSingleScalarResult()` | Un valor escalar (por ejemplo, un `COUNT`) |
| `getArrayResult()` | `array` de arrays (sin hidratar objetos) |

### Condiciones habituales

```php
->andWhere('e.nombre LIKE :txt')->setParameter('txt', '%' . $texto . '%')   // contiene
->andWhere('e.edad BETWEEN :min AND :max')->setParameter('min', 25)->setParameter('max', 40)
->andWhere('e.puesto IN (:puestos)')->setParameter('puestos', ['Analista', 'Gerente'])
->andWhere('e.email IS NOT NULL')
->orWhere('e.puesto = :p')->setParameter('p', 'Director')
->setMaxResults(10)->setFirstResult(20)       // LIMIT 10 OFFSET 20
```

### JOIN y solución al problema N+1

```php
public function findAllConOficina(): array
{
    return $this->createQueryBuilder('e')
        ->innerJoin('e.oficina', 'o')
        ->addSelect('o')                 // (1)!
        ->orderBy('e.numero', 'ASC')
        ->getQuery()
        ->getResult();
}
```

1. `addSelect('o')` **carga también la oficina en la misma consulta**. Sin él, haría un `JOIN` pero seguiría
   lanzando consultas adicionales al usar `$empleado->getOficina()`.

### Filtrar por la relación

```php
public function findPorCiudad(string $ciudad): array
{
    return $this->createQueryBuilder('e')
        ->innerJoin('e.oficina', 'o')
        ->andWhere('o.ciudad = :ciudad')
        ->setParameter('ciudad', $ciudad)
        ->getQuery()
        ->getResult();
}
```

### Agregaciones y agrupaciones

```php
// Empleados por oficina
public function contarPorOficina(): array
{
    return $this->createQueryBuilder('e')
        ->select('o.nombre AS oficina, COUNT(e.id) AS total, AVG(e.edad) AS edadMedia')
        ->innerJoin('e.oficina', 'o')
        ->groupBy('o.id')
        ->orderBy('total', 'DESC')
        ->getQuery()
        ->getArrayResult();
}
```

```php
// Un solo valor
$total = $this->createQueryBuilder('e')
    ->select('COUNT(e.id)')
    ->getQuery()
    ->getSingleScalarResult();
```

## DQL

```php
public function findMayoresDe(int $edad): array
{
    $em = $this->getEntityManager();

    $query = $em->createQuery(
        'SELECT e
         FROM App\Entity\Empleado e
         WHERE e.edad > :edad
         ORDER BY e.apellidos ASC'
    )->setParameter('edad', $edad);

    return $query->getResult();
}
```

## SQL nativo (DBAL)

```php
$conn = $this->getEntityManager()->getConnection();

$sql = 'SELECT puesto, COUNT(*) AS total FROM empleado GROUP BY puesto';
$resultado = $conn->executeQuery($sql)->fetchAllAssociative();
```

Con parámetros:

```php
$conn->executeQuery('SELECT * FROM empleado WHERE edad > :edad', ['edad' => 30])->fetchAllAssociative();
```

## Paginación sencilla

```php
public function paginar(int $pagina, int $porPagina = 10): array
{
    return $this->createQueryBuilder('e')
        ->orderBy('e.numero', 'ASC')
        ->setFirstResult(($pagina - 1) * $porPagina)
        ->setMaxResults($porPagina)
        ->getQuery()
        ->getResult();
}
```

Para obtener también el total y trabajar con `JOIN`, usa `Doctrine\ORM\Tools\Pagination\Paginator`:

```php
use Doctrine\ORM\Tools\Pagination\Paginator;

$query = $this->createQueryBuilder('e')
    ->orderBy('e.numero', 'ASC')
    ->setFirstResult(($pagina - 1) * $porPagina)
    ->setMaxResults($porPagina)
    ->getQuery();

$paginator = new Paginator($query);
$total = count($paginator);
$paginas = (int) ceil($total / $porPagina);
```

## Depurar consultas

- **Symfony Profiler** (barra inferior en `dev`): icono de la BD → muestra todas las consultas, su tiempo y avisa de duplicadas.
- En consola: `$query->getSQL()` y `$query->getDQL()`.

```php
dump($qb->getQuery()->getSQL());
```
