# Actividades voluntarias

!!! info "Sobre las actividades voluntarias"
    No son obligatorias, pero te ayudarán a consolidar la unidad y a subir nota si el módulo lo contempla.
    Están ordenadas de menor a mayor dificultad (⭐ a ⭐⭐⭐). Las **pistas** y soluciones parciales están
    desplegables: intenta resolverlas antes de mirarlas.

---

## V1 ⭐ · Biblioteca con ManyToOne

!!! example "Enunciado"
    Crea un proyecto `biblioteca` con las entidades:

    - `Autor`: `nombre`, `nacionalidad`.
    - `Libro`: `titulo`, `isbn` (único), `anioPublicacion`, `paginas` y una relación **ManyToOne** con `Autor`.

    Genera la migración, crea fixtures (4 autores y 10 libros) y muestra en `/libros` una tabla con el título
    y el nombre del autor.

??? tip "Pista"
    - `anioPublicacion` puede ser `smallint`.
    - En `LibroFixtures` recuerda implementar `DependentFixtureInterface`.
    - Para asignar autores variados: `$this->getReference('autor_' . ($i % 4), Autor::class)`.

---

## V2 ⭐ · Relación bidireccional

!!! example "Enunciado"
    Convierte la relación de la actividad anterior en **bidireccional** (añade `libros` en `Autor`) y crea la
    ruta `/autores` que muestre cada autor con **el número de libros** y la lista de sus títulos.

??? tip "Pista"
    ```bash
    symfony console make:entity Autor   # propiedad libros, relation, Libro, OneToMany, mappedBy: autor
    ```
    En Twig: `{{ autor.libros|length }}` y `{% for libro in autor.libros %}`.
    No necesita migración nueva si sólo añades el lado inverso (compruébalo con `make:migration`:
    debería decir *No changes detected*).

---

## V3 ⭐⭐ · Borrado seguro con CSRF

!!! example "Enunciado"
    Añade un botón «Borrar» en cada fila del listado de libros. Debe:

    1. Enviarse por **POST**.
    2. Incluir un **token CSRF**.
    3. Pedir confirmación en el navegador con JavaScript (`confirm()`).
    4. Mostrar un mensaje flash tras borrar.

??? success "Solución"
    ```twig
    <form method="post" action="{{ path('libro_borrar', {id: libro.id}) }}"
          onsubmit="return confirm('¿Seguro que quieres borrar «{{ libro.titulo|e('js') }}»?');">
        <input type="hidden" name="_token" value="{{ csrf_token('borrar' ~ libro.id) }}">
        <button type="submit">Borrar</button>
    </form>
    ```

    ```php
    #[Route('/libro/{id}/borrar', name: 'libro_borrar', methods: ['POST'])]
    public function borrar(Request $request, Libro $libro, EntityManagerInterface $em): Response
    {
        if ($this->isCsrfTokenValid('borrar' . $libro->getId(), $request->request->get('_token'))) {
            $em->remove($libro);
            $em->flush();
            $this->addFlash('success', 'Libro eliminado');
        } else {
            $this->addFlash('error', 'Token no válido');
        }

        return $this->redirectToRoute('libro_lista');
    }
    ```

---

## V4 ⭐⭐ · Buscador

!!! example "Enunciado"
    Añade en `/libros` un formulario de búsqueda (método `GET`) con los campos **texto** (busca en título o
    nombre del autor) y **año mínimo**. Implementa la consulta con `QueryBuilder` en `LibroRepository`,
    teniendo en cuenta que **los filtros son opcionales**.

??? tip "Pista"
    Construye la consulta por partes:

    ```php
    public function buscar(?string $texto, ?int $anioMin): array
    {
        $qb = $this->createQueryBuilder('l')
            ->innerJoin('l.autor', 'a')
            ->addSelect('a');

        if ($texto) {
            $qb->andWhere('l.titulo LIKE :t OR a.nombre LIKE :t')
               ->setParameter('t', '%' . $texto . '%');
        }

        if ($anioMin) {
            $qb->andWhere('l.anioPublicacion >= :anio')
               ->setParameter('anio', $anioMin);
        }

        return $qb->orderBy('l.titulo', 'ASC')->getQuery()->getResult();
    }
    ```
    En el controlador: `$request->query->get('texto')` y `$request->query->getInt('anio')`.

---

## V5 ⭐⭐ · ManyToMany: géneros

!!! example "Enunciado"
    Crea la entidad `Genero` y relaciónala con `Libro` mediante **ManyToMany** (un libro puede tener varios
    géneros). Carga datos con fixtures y muestra los géneros de cada libro separados por comas.
    En el formulario de libro usa `EntityType` con `multiple: true` y `expanded: true` (casillas).

??? tip "Pista"
    ```php
    ->add('generos', EntityType::class, [
        'class' => Genero::class,
        'choice_label' => 'nombre',
        'multiple' => true,
        'expanded' => true,
    ])
    ```
    En Twig: `{{ libro.generos|map(g => g.nombre)|join(', ') }}`.
    ¿Cuántas tablas nuevas crea la migración? Compruébalo.

---

## V6 ⭐⭐ · Validaciones y mensajes propios

!!! example "Enunciado"
    Añade a las entidades de la biblioteca:

    - `titulo` obligatorio, entre 2 y 150 caracteres.
    - `isbn` con formato ISBN-13 (`Assert\Isbn`) y único (`UniqueEntity`).
    - `anioPublicacion` entre 1400 y el año actual.
    - Mensajes de error en castellano.

??? tip "Pista"
    ```php
    #[Assert\Isbn(type: Assert\Isbn::ISBN_13, message: 'El ISBN no es válido')]
    #[Assert\Range(min: 1400, max: 2100)]
    ```
    Para el año actual dinámico puedes usar `#[Assert\LessThanOrEqual('now')]` en un campo de tipo fecha,
    o una `Callback` personalizada.

---

## V7 ⭐⭐⭐ · Paginación

!!! example "Enunciado"
    Pagina el listado de libros de 5 en 5 con `/libros/{pagina}`. Muestra enlaces «Anterior», «Siguiente» y
    los números de página. Usa `Doctrine\ORM\Tools\Pagination\Paginator`.

??? tip "Pista"
    Revisa el apartado de [paginación](consultas-dql-querybuilder.md#paginacion-sencilla). El número de páginas es
    `ceil(count($paginator) / $porPagina)`. Controla que `pagina` nunca sea menor que 1 ni mayor que el total.

---

## V8 ⭐⭐⭐ · Entidad intermedia con datos propios

!!! example "Enunciado"
    Crea un sistema de **préstamos**: `Socio` (nombre, email) y `Prestamo` (fechaPrestamo, fechaDevolucion
    nullable) que relacione `Socio` con `Libro`. No uses ManyToMany: `Prestamo` tendrá **dos ManyToOne**.

    Funcionalidades:

    1. Registrar un préstamo (formulario con dos `EntityType`).
    2. Listar los préstamos **pendientes de devolución**.
    3. Marcar un préstamo como devuelto (rellena `fechaDevolucion`).
    4. Impedir prestar un libro que ya está prestado.

??? tip "Pista"
    - Para el punto 4, consulta si existe un `Prestamo` con ese libro y `fechaDevolucion IS NULL` antes de guardar.
    - Una opción elegante es usar una restricción `Callback` o un servicio `PrestamoService`.

---

## V9 ⭐⭐⭐ · Fixtures con Faker y estadísticas

!!! example "Enunciado"
    Instala `fakerphp/faker` y genera **200 empleados** aleatorios para la práctica final. Después crea una
    página `/estadisticas` que muestre, usando consultas con `GROUP BY`:

    - Número de empleados por oficina.
    - Edad media por puesto.
    - Oficina con más empleados.
    - Empleado más joven y más veterano de cada ciudad.

??? tip "Pista"
    Usa `getArrayResult()` y `AVG()`, `COUNT()`, `MIN()`, `MAX()` de DQL. Para «oficina con más empleados» ordena
    por `COUNT` descendente y limita a 1 con `setMaxResults(1)`.

---

## V10 ⭐⭐⭐ · Borrado en cascada y política de integridad

!!! example "Enunciado"
    Experimenta con las tres políticas de borrado de una oficina que tiene empleados y documéntalas en una tabla:

    | Política | Configuración | Resultado al borrar la oficina |
    |---|---|---|
    | Rechazar | `onDelete: 'RESTRICT'` (por defecto) | ? |
    | Cascada | `onDelete: 'CASCADE'` | ? |
    | Poner a nulo | `onDelete: 'SET NULL'` + `nullable: true` | ? |

    Para cada una: modifica la entidad, genera la migración, ejecuta `doctrine:fixtures:load`, borra una oficina
    desde un controlador y captura el resultado (excepción, filas borradas, `oficina_id` a `NULL`).
