# Actividad evaluable: aplicación «Empresa»

!!! abstract "Enunciado"
    Crear una aplicación Symfony que gestione una base de datos **Empresa** con datos de **empleados** y **oficinas**.
    Los datos se cargarán mediante **fixtures**.

## Requisitos

### 1. Configuración del proyecto

- Crea un nuevo proyecto Symfony.
- Crea una base de datos nueva llamada `Empresa`.
- Configura la conexión a la base de datos en el archivo `.env` (recuerda: credenciales reales en `.env.local`).

### 2. Creación de entidades

- Entidad **Oficina**: `numero`, `nombre`, `direccion` y `ciudad`.
- Entidad **Empleado**: `numero`, `nombre`, `apellidos`, `edad`, `puesto` y `email`, con una relación
  **ManyToOne** con `Oficina`.

### 3. Migraciones

- Genera y ejecuta las migraciones para crear las tablas.

### 4. Creación de fixtures

- Instala el paquete de fixtures.
- Crea una clase de fixtures para cargar datos de prueba en las tablas `Oficina` y `Empleado`.

### 5. Carga de datos

- Define los datos de prueba en **dos clases** (una para Oficina y otra para Empleado) en un directorio llamado `Data`.
- Crea **al menos 5 oficinas y 5 empleados**.
- Ejecuta las fixtures.

### 6. Página de inicio (`/inicio`)

Debe ofrecer las siguientes opciones:

| Opción | Ruta | Descripción |
|---|---|---|
| Listado de oficinas | `/oficinas` | Todos los datos de cada oficina |
| Listado de empleados | `/empleados` | Todos sus datos **y el nombre de la oficina** a la que pertenecen |
| Insertar oficinas | `/crear_oficinas` | Con un **formulario externo** (clase `FormType`) |
| Actualizar empleado | `/update_empleados` | Se pide el número; si no existe → mensaje de error; si existe → formulario con sus datos para modificarlos |

### 7. Estilo CSS

- Añade estilos CSS para mejorar el diseño de la página.

## Criterios de evaluación sugeridos

| Criterio | Puntos |
|---|---|
| Proyecto, BD y conexión correctamente configurados | 1 |
| Entidades con los campos y tipos adecuados + relación ManyToOne | 2 |
| Migraciones generadas y ejecutadas | 1 |
| Fixtures con clases `Data` separadas (≥5 oficinas y ≥5 empleados) | 2 |
| `/inicio`, `/oficinas` y `/empleados` | 1,5 |
| `/crear_oficinas` con formulario externo | 1 |
| `/update_empleados` con control de existencia | 1,5 |
| CSS y presentación | 1 |
| **Total** | **11** *(ajusta a tu rúbrica)* |

---

## Resolución paso a paso

### Paso 1 · Proyecto y base de datos

```bash
symfony new empresa --webapp
cd empresa
```

```dotenv title=".env.local"
DATABASE_URL="mysql://root:@127.0.0.1:3306/Empresa?serverVersion=8.0.32&charset=utf8mb4"
```

```bash
symfony console doctrine:database:create
```

### Paso 2 · Entidades

```bash
symfony console make:entity Oficina
```

| Campo | Tipo | Longitud | Nullable |
|---|---|---|---|
| `numero` | integer | — | no |
| `nombre` | string | 100 | no |
| `direccion` | string | 150 | no |
| `ciudad` | string | 100 | no |

```bash
symfony console make:entity Empleado
```

| Campo | Tipo | Longitud | Nullable |
|---|---|---|---|
| `numero` | integer | — | no |
| `nombre` | string | 50 | no |
| `apellidos` | string | 100 | no |
| `edad` | integer | — | no |
| `puesto` | string | 80 | no |
| `email` | string | 120 | no |
| `oficina` | relation → `Oficina` → **ManyToOne** | — | no |

Cuando pregunte si quieres añadir una propiedad a `Oficina` para acceder a los empleados, responde **no**
(relación unidireccional, como pide el enunciado).

```php title="src/Entity/Oficina.php"
<?php

namespace App\Entity;

use App\Repository\OficinaRepository;
use Doctrine\ORM\Mapping as ORM;
use Symfony\Bridge\Doctrine\Validator\Constraints\UniqueEntity;
use Symfony\Component\Validator\Constraints as Assert;

#[ORM\Entity(repositoryClass: OficinaRepository::class)]
#[UniqueEntity(fields: ['numero'], message: 'Ya existe una oficina con el número {{ value }}.')]
class Oficina
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column(unique: true)]
    #[Assert\NotBlank(message: 'El número es obligatorio')]
    #[Assert\Positive(message: 'El número debe ser positivo')]
    private ?int $numero = null;

    #[ORM\Column(length: 100)]
    #[Assert\NotBlank(message: 'El nombre es obligatorio')]
    #[Assert\Length(max: 100)]
    private ?string $nombre = null;

    #[ORM\Column(length: 150)]
    #[Assert\NotBlank(message: 'La dirección es obligatoria')]
    private ?string $direccion = null;

    #[ORM\Column(length: 100)]
    #[Assert\NotBlank(message: 'La ciudad es obligatoria')]
    private ?string $ciudad = null;

    public function getId(): ?int
    {
        return $this->id;
    }

    public function getNumero(): ?int
    {
        return $this->numero;
    }

    public function setNumero(int $numero): static
    {
        $this->numero = $numero;

        return $this;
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

    public function getDireccion(): ?string
    {
        return $this->direccion;
    }

    public function setDireccion(string $direccion): static
    {
        $this->direccion = $direccion;

        return $this;
    }

    public function getCiudad(): ?string
    {
        return $this->ciudad;
    }

    public function setCiudad(string $ciudad): static
    {
        $this->ciudad = $ciudad;

        return $this;
    }
}
```

```php title="src/Entity/Empleado.php"
<?php

namespace App\Entity;

use App\Repository\EmpleadoRepository;
use Doctrine\ORM\Mapping as ORM;
use Symfony\Bridge\Doctrine\Validator\Constraints\UniqueEntity;
use Symfony\Component\Validator\Constraints as Assert;

#[ORM\Entity(repositoryClass: EmpleadoRepository::class)]
#[UniqueEntity(fields: ['numero'], message: 'Ya existe un empleado con el número {{ value }}.')]
class Empleado
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column(unique: true)]
    #[Assert\NotBlank(message: 'El número es obligatorio')]
    #[Assert\Positive]
    private ?int $numero = null;

    #[ORM\Column(length: 50)]
    #[Assert\NotBlank(message: 'El nombre es obligatorio')]
    private ?string $nombre = null;

    #[ORM\Column(length: 100)]
    #[Assert\NotBlank(message: 'Los apellidos son obligatorios')]
    private ?string $apellidos = null;

    #[ORM\Column]
    #[Assert\NotNull(message: 'La edad es obligatoria')]
    #[Assert\Range(min: 16, max: 70, notInRangeMessage: 'La edad debe estar entre {{ min }} y {{ max }} años')]
    private ?int $edad = null;

    #[ORM\Column(length: 80)]
    #[Assert\NotBlank(message: 'El puesto es obligatorio')]
    private ?string $puesto = null;

    #[ORM\Column(length: 120)]
    #[Assert\NotBlank(message: 'El email es obligatorio')]
    #[Assert\Email(message: 'El email no es válido')]
    private ?string $email = null;

    #[ORM\ManyToOne(targetEntity: Oficina::class)]
    #[ORM\JoinColumn(nullable: false)]
    #[Assert\NotNull(message: 'Debes elegir una oficina')]
    private ?Oficina $oficina = null;

    public function getId(): ?int
    {
        return $this->id;
    }

    public function getNumero(): ?int
    {
        return $this->numero;
    }

    public function setNumero(int $numero): static
    {
        $this->numero = $numero;

        return $this;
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

    public function getApellidos(): ?string
    {
        return $this->apellidos;
    }

    public function setApellidos(string $apellidos): static
    {
        $this->apellidos = $apellidos;

        return $this;
    }

    public function getEdad(): ?int
    {
        return $this->edad;
    }

    public function setEdad(int $edad): static
    {
        $this->edad = $edad;

        return $this;
    }

    public function getPuesto(): ?string
    {
        return $this->puesto;
    }

    public function setPuesto(string $puesto): static
    {
        $this->puesto = $puesto;

        return $this;
    }

    public function getEmail(): ?string
    {
        return $this->email;
    }

    public function setEmail(string $email): static
    {
        $this->email = $email;

        return $this;
    }

    public function getOficina(): ?Oficina
    {
        return $this->oficina;
    }

    public function setOficina(?Oficina $oficina): static
    {
        $this->oficina = $oficina;

        return $this;
    }
}
```

!!! note "Los setters con tipo `int` y formularios"
    Si un campo del formulario llega vacío, el setter con `int` (no nullable) lanzaría un `TypeError`
    antes de que actúe la validación. Por eso `make:entity` genera setters `int`/`string` y el formulario
    maneja el campo vacío con `NotBlank`. Si te diera ese error, cambia el setter a `?int` / `?string`.

### Paso 3 · Migraciones

```bash
symfony console make:migration
symfony console doctrine:migrations:migrate
symfony console doctrine:schema:validate
```

### Paso 4 · Fixtures y datos (directorio `Data`)

```bash
composer require --dev orm-fixtures
```

```text
src/DataFixtures/
├── Data/
│   ├── OficinaData.php
│   └── EmpleadoData.php
├── OficinaFixtures.php
└── EmpleadoFixtures.php
```

(Si existe `AppFixtures.php`, bórralo para que no cargue datos vacíos.)

```php title="src/DataFixtures/Data/OficinaData.php"
<?php

namespace App\DataFixtures\Data;

class OficinaData
{
    public const OFICINAS = [
        ['numero' => 1, 'nombre' => 'Sede Central',      'direccion' => 'Calle Mayor 10',        'ciudad' => 'Castellón'],
        ['numero' => 2, 'nombre' => 'Delegación Norte',  'direccion' => 'Avenida del Mar 25',    'ciudad' => 'Valencia'],
        ['numero' => 3, 'nombre' => 'Delegación Sur',    'direccion' => 'Calle Alcalá 120',      'ciudad' => 'Alicante'],
        ['numero' => 4, 'nombre' => 'Oficina Madrid',    'direccion' => 'Paseo de la Castellana 80', 'ciudad' => 'Madrid'],
        ['numero' => 5, 'nombre' => 'Oficina Barcelona', 'direccion' => 'Passeig de Gràcia 45',  'ciudad' => 'Barcelona'],
    ];
}
```

```php title="src/DataFixtures/Data/EmpleadoData.php"
<?php

namespace App\DataFixtures\Data;

class EmpleadoData
{
    // 'oficina' es el número de la oficina a la que pertenece el empleado
    public const EMPLEADOS = [
        ['numero' => 101, 'nombre' => 'Ana',    'apellidos' => 'García López',     'edad' => 34, 'puesto' => 'Directora',      'email' => 'ana.garcia@empresa.com',    'oficina' => 1],
        ['numero' => 102, 'nombre' => 'Luis',   'apellidos' => 'Martínez Pérez',   'edad' => 28, 'puesto' => 'Desarrollador',  'email' => 'luis.martinez@empresa.com', 'oficina' => 1],
        ['numero' => 103, 'nombre' => 'Marta',  'apellidos' => 'Sánchez Ruiz',     'edad' => 41, 'puesto' => 'Contable',       'email' => 'marta.sanchez@empresa.com', 'oficina' => 2],
        ['numero' => 104, 'nombre' => 'Pablo',  'apellidos' => 'Fernández Gil',    'edad' => 25, 'puesto' => 'Comercial',      'email' => 'pablo.fernandez@empresa.com', 'oficina' => 3],
        ['numero' => 105, 'nombre' => 'Lucía',  'apellidos' => 'Romero Vidal',     'edad' => 37, 'puesto' => 'Analista',       'email' => 'lucia.romero@empresa.com',  'oficina' => 4],
        ['numero' => 106, 'nombre' => 'Jordi',  'apellidos' => 'Puig Serra',       'edad' => 45, 'puesto' => 'Gerente',        'email' => 'jordi.puig@empresa.com',    'oficina' => 5],
    ];
}
```

```php title="src/DataFixtures/OficinaFixtures.php"
<?php

namespace App\DataFixtures;

use App\DataFixtures\Data\OficinaData;
use App\Entity\Oficina;
use Doctrine\Bundle\FixturesBundle\Fixture;
use Doctrine\Persistence\ObjectManager;

class OficinaFixtures extends Fixture
{
    public function load(ObjectManager $manager): void
    {
        foreach (OficinaData::OFICINAS as $datos) {
            $oficina = new Oficina();
            $oficina->setNumero($datos['numero']);
            $oficina->setNombre($datos['nombre']);
            $oficina->setDireccion($datos['direccion']);
            $oficina->setCiudad($datos['ciudad']);

            $manager->persist($oficina);
            $this->addReference('oficina_' . $datos['numero'], $oficina);
        }

        $manager->flush();
    }
}
```

```php title="src/DataFixtures/EmpleadoFixtures.php"
<?php

namespace App\DataFixtures;

use App\DataFixtures\Data\EmpleadoData;
use App\Entity\Empleado;
use App\Entity\Oficina;
use Doctrine\Bundle\FixturesBundle\Fixture;
use Doctrine\Common\DataFixtures\DependentFixtureInterface;
use Doctrine\Persistence\ObjectManager;

class EmpleadoFixtures extends Fixture implements DependentFixtureInterface
{
    public function load(ObjectManager $manager): void
    {
        foreach (EmpleadoData::EMPLEADOS as $datos) {
            $empleado = new Empleado();
            $empleado->setNumero($datos['numero']);
            $empleado->setNombre($datos['nombre']);
            $empleado->setApellidos($datos['apellidos']);
            $empleado->setEdad($datos['edad']);
            $empleado->setPuesto($datos['puesto']);
            $empleado->setEmail($datos['email']);
            $empleado->setOficina(
                $this->getReference('oficina_' . $datos['oficina'], Oficina::class)
            );

            $manager->persist($empleado);
        }

        $manager->flush();
    }

    public function getDependencies(): array
    {
        return [OficinaFixtures::class];
    }
}
```

Cargar los datos:

```bash
symfony console doctrine:fixtures:load
```

Comprobación:

```bash
symfony console dbal:run-sql "SELECT e.numero, e.nombre, o.nombre AS oficina FROM empleado e JOIN oficina o ON e.oficina_id = o.id"
```

### Paso 5 · Formularios (clases externas)

```bash
symfony console make:form OficinaType Oficina
symfony console make:form EmpleadoType Empleado
```

```php title="src/Form/OficinaType.php"
<?php

namespace App\Form;

use App\Entity\Oficina;
use Symfony\Component\Form\AbstractType;
use Symfony\Component\Form\Extension\Core\Type\IntegerType;
use Symfony\Component\Form\Extension\Core\Type\SubmitType;
use Symfony\Component\Form\Extension\Core\Type\TextType;
use Symfony\Component\Form\FormBuilderInterface;
use Symfony\Component\OptionsResolver\OptionsResolver;

class OficinaType extends AbstractType
{
    public function buildForm(FormBuilderInterface $builder, array $options): void
    {
        $builder
            ->add('numero', IntegerType::class, ['label' => 'Número'])
            ->add('nombre', TextType::class, ['label' => 'Nombre'])
            ->add('direccion', TextType::class, ['label' => 'Dirección'])
            ->add('ciudad', TextType::class, ['label' => 'Ciudad'])
            ->add('guardar', SubmitType::class, ['label' => 'Crear oficina']);
    }

    public function configureOptions(OptionsResolver $resolver): void
    {
        $resolver->setDefaults(['data_class' => Oficina::class]);
    }
}
```

```php title="src/Form/EmpleadoType.php"
<?php

namespace App\Form;

use App\Entity\Empleado;
use App\Entity\Oficina;
use Symfony\Bridge\Doctrine\Form\Type\EntityType;
use Symfony\Component\Form\AbstractType;
use Symfony\Component\Form\Extension\Core\Type\EmailType;
use Symfony\Component\Form\Extension\Core\Type\IntegerType;
use Symfony\Component\Form\Extension\Core\Type\SubmitType;
use Symfony\Component\Form\Extension\Core\Type\TextType;
use Symfony\Component\Form\FormBuilderInterface;
use Symfony\Component\OptionsResolver\OptionsResolver;

class EmpleadoType extends AbstractType
{
    public function buildForm(FormBuilderInterface $builder, array $options): void
    {
        $builder
            ->add('numero', IntegerType::class, ['label' => 'Número'])
            ->add('nombre', TextType::class)
            ->add('apellidos', TextType::class)
            ->add('edad', IntegerType::class)
            ->add('puesto', TextType::class)
            ->add('email', EmailType::class)
            ->add('oficina', EntityType::class, [
                'class' => Oficina::class,
                'choice_label' => fn (Oficina $o) => $o->getNumero() . ' · ' . $o->getNombre(),
                'placeholder' => '— Elige una oficina —',
            ])
            ->add('guardar', SubmitType::class, ['label' => 'Actualizar empleado']);
    }

    public function configureOptions(OptionsResolver $resolver): void
    {
        $resolver->setDefaults(['data_class' => Empleado::class]);
    }
}
```

### Paso 6 · Repositorio (consulta con JOIN)

Para evitar el problema **N+1** al mostrar la oficina de cada empleado:

```php title="src/Repository/EmpleadoRepository.php"
/**
 * @return Empleado[]
 */
public function findAllConOficina(): array
{
    return $this->createQueryBuilder('e')
        ->innerJoin('e.oficina', 'o')
        ->addSelect('o')
        ->orderBy('e.numero', 'ASC')
        ->getQuery()
        ->getResult();
}
```

### Paso 7 · Controlador

```php title="src/Controller/EmpresaController.php"
<?php

namespace App\Controller;

use App\Entity\Oficina;
use App\Form\EmpleadoType;
use App\Form\OficinaType;
use App\Repository\EmpleadoRepository;
use App\Repository\OficinaRepository;
use Doctrine\ORM\EntityManagerInterface;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

class EmpresaController extends AbstractController
{
    #[Route('/inicio', name: 'inicio')]
    public function inicio(): Response
    {
        return $this->render('empresa/inicio.html.twig');
    }

    #[Route('/oficinas', name: 'oficinas')]
    public function oficinas(OficinaRepository $oficinaRepository): Response
    {
        return $this->render('empresa/oficinas.html.twig', [
            'oficinas' => $oficinaRepository->findBy([], ['numero' => 'ASC']),
        ]);
    }

    #[Route('/empleados', name: 'empleados')]
    public function empleados(EmpleadoRepository $empleadoRepository): Response
    {
        return $this->render('empresa/empleados.html.twig', [
            'empleados' => $empleadoRepository->findAllConOficina(),
        ]);
    }

    #[Route('/crear_oficinas', name: 'crear_oficinas')]
    public function crearOficinas(Request $request, EntityManagerInterface $em): Response
    {
        $oficina = new Oficina();
        $form = $this->createForm(OficinaType::class, $oficina);
        $form->handleRequest($request);

        if ($form->isSubmitted() && $form->isValid()) {
            $em->persist($oficina);
            $em->flush();

            $this->addFlash('success', sprintf('Oficina «%s» creada correctamente.', $oficina->getNombre()));

            return $this->redirectToRoute('oficinas');
        }

        return $this->render('empresa/crear_oficina.html.twig', [
            'form' => $form,
        ]);
    }

    #[Route('/update_empleados', name: 'update_empleados')]
    public function updateEmpleados(
        Request $request,
        EmpleadoRepository $empleadoRepository,
        EntityManagerInterface $em
    ): Response {
        $numero = $request->query->get('numero');   // (1)!
        $form = null;
        $empleado = null;

        if ($numero !== null && $numero !== '') {
            $empleado = $empleadoRepository->findOneBy(['numero' => (int) $numero]);

            if ($empleado === null) {                                          // (2)!
                $this->addFlash('error', sprintf('No existe ningún empleado con el número %s.', $numero));
            } else {
                $form = $this->createForm(EmpleadoType::class, $empleado);    // (3)!
                $form->handleRequest($request);

                if ($form->isSubmitted() && $form->isValid()) {
                    $em->flush();                                              // (4)!

                    $this->addFlash('success', 'Empleado actualizado correctamente.');

                    return $this->redirectToRoute('empleados');
                }
            }
        }

        return $this->render('empresa/update_empleados.html.twig', [
            'numero' => $numero,
            'empleado' => $empleado,
            'form' => $form,
        ]);
    }
}
```

1. El número se pide con un formulario `GET` (`?numero=103`). Así la URL puede reutilizarse como *action* del segundo formulario.
2. Si no existe, mensaje de error y se vuelve a mostrar el formulario de búsqueda.
3. Si existe, el formulario se **rellena con los datos del empleado**.
4. El empleado viene de la BD, ya está gestionado: basta con `flush()`.

!!! warning "Edición del número"
    Si el usuario cambia el `numero` por otro ya existente, `UniqueEntity` lo detecta y muestra el error
    en el formulario (sin llegar a la BD).

### Paso 8 · Plantillas Twig

```twig title="templates/base.html.twig"
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{% block title %}Empresa{% endblock %}</title>
    <link rel="stylesheet" href="{{ asset('css/estilos.css') }}">
</head>
<body>
    <header class="cabecera">
        <a class="logo" href="{{ path('inicio') }}">🏢 Empresa</a>
        <nav>
            <a href="{{ path('inicio') }}">Inicio</a>
            <a href="{{ path('oficinas') }}">Oficinas</a>
            <a href="{{ path('empleados') }}">Empleados</a>
            <a href="{{ path('crear_oficinas') }}">Nueva oficina</a>
            <a href="{{ path('update_empleados') }}">Actualizar empleado</a>
        </nav>
    </header>

    <main class="contenedor">
        {% for tipo, mensajes in app.flashes %}
            {% for mensaje in mensajes %}
                <div class="alerta alerta-{{ tipo }}">{{ mensaje }}</div>
            {% endfor %}
        {% endfor %}

        {% block body %}{% endblock %}
    </main>

    <footer class="pie">DWES · UD6 · Doctrine</footer>
</body>
</html>
```

```twig title="templates/empresa/inicio.html.twig"
{% extends 'base.html.twig' %}

{% block title %}Inicio · Empresa{% endblock %}

{% block body %}
    <h1>Gestión de la empresa</h1>
    <p class="subtitulo">Selecciona una operación:</p>

    <div class="tarjetas">
        <a class="tarjeta" href="{{ path('oficinas') }}">
            <span class="icono">🏢</span>
            <h2>Ver oficinas</h2>
            <p>Listado completo de oficinas.</p>
        </a>
        <a class="tarjeta" href="{{ path('empleados') }}">
            <span class="icono">👥</span>
            <h2>Ver empleados</h2>
            <p>Listado de empleados con su oficina.</p>
        </a>
        <a class="tarjeta" href="{{ path('crear_oficinas') }}">
            <span class="icono">➕</span>
            <h2>Nueva oficina</h2>
            <p>Dar de alta una oficina.</p>
        </a>
        <a class="tarjeta" href="{{ path('update_empleados') }}">
            <span class="icono">✏️</span>
            <h2>Actualizar empleado</h2>
            <p>Modificar los datos de un empleado.</p>
        </a>
    </div>
{% endblock %}
```

```twig title="templates/empresa/oficinas.html.twig"
{% extends 'base.html.twig' %}

{% block title %}Oficinas{% endblock %}

{% block body %}
    <h1>Oficinas</h1>

    <table class="tabla">
        <thead>
            <tr><th>Nº</th><th>Nombre</th><th>Dirección</th><th>Ciudad</th></tr>
        </thead>
        <tbody>
            {% for oficina in oficinas %}
                <tr>
                    <td>{{ oficina.numero }}</td>
                    <td>{{ oficina.nombre }}</td>
                    <td>{{ oficina.direccion }}</td>
                    <td>{{ oficina.ciudad }}</td>
                </tr>
            {% else %}
                <tr><td colspan="4" class="vacio">No hay oficinas registradas.</td></tr>
            {% endfor %}
        </tbody>
    </table>

    <a class="boton" href="{{ path('crear_oficinas') }}">➕ Nueva oficina</a>
    <a class="boton boton-secundario" href="{{ path('inicio') }}">Volver</a>
{% endblock %}
```

```twig title="templates/empresa/empleados.html.twig"
{% extends 'base.html.twig' %}

{% block title %}Empleados{% endblock %}

{% block body %}
    <h1>Empleados</h1>

    <table class="tabla">
        <thead>
            <tr>
                <th>Nº</th><th>Nombre</th><th>Apellidos</th><th>Edad</th>
                <th>Puesto</th><th>Email</th><th>Oficina</th>
            </tr>
        </thead>
        <tbody>
            {% for empleado in empleados %}
                <tr>
                    <td>{{ empleado.numero }}</td>
                    <td>{{ empleado.nombre }}</td>
                    <td>{{ empleado.apellidos }}</td>
                    <td>{{ empleado.edad }}</td>
                    <td>{{ empleado.puesto }}</td>
                    <td>{{ empleado.email }}</td>
                    <td>{{ empleado.oficina.nombre }}</td>
                </tr>
            {% else %}
                <tr><td colspan="7" class="vacio">No hay empleados registrados.</td></tr>
            {% endfor %}
        </tbody>
    </table>

    <a class="boton boton-secundario" href="{{ path('inicio') }}">Volver</a>
{% endblock %}
```

```twig title="templates/empresa/crear_oficina.html.twig"
{% extends 'base.html.twig' %}

{% block title %}Nueva oficina{% endblock %}

{% block body %}
    <h1>Nueva oficina</h1>

    <div class="formulario">
        {{ form_start(form, {'attr': {'novalidate': 'novalidate'}}) }}
            {{ form_widget(form) }}
        {{ form_end(form) }}
    </div>

    <a class="boton boton-secundario" href="{{ path('inicio') }}">Volver</a>
{% endblock %}
```

```twig title="templates/empresa/update_empleados.html.twig"
{% extends 'base.html.twig' %}

{% block title %}Actualizar empleado{% endblock %}

{% block body %}
    <h1>Actualizar empleado</h1>

    {# Paso 1: pedir el número (formulario GET) #}
    <form class="formulario formulario-buscar" method="get" action="{{ path('update_empleados') }}">
        <div>
            <label for="numero">Número de empleado</label>
            <input type="number" id="numero" name="numero" value="{{ numero }}" min="1" required>
        </div>
        <button type="submit">Buscar</button>
    </form>

    {# Paso 2: si existe, mostrar sus datos en un formulario editable #}
    {% if form %}
        <h2>Datos del empleado nº {{ empleado.numero }}</h2>
        <div class="formulario">
            {{ form_start(form, {'attr': {'novalidate': 'novalidate'}}) }}
                {{ form_widget(form) }}
            {{ form_end(form) }}
        </div>
    {% endif %}

    <a class="boton boton-secundario" href="{{ path('inicio') }}">Volver</a>
{% endblock %}
```

### Paso 9 · CSS

```css title="public/css/estilos.css"
:root {
    --color-primario: #2563eb;
    --color-primario-oscuro: #1d4ed8;
    --color-fondo: #f3f4f6;
    --color-texto: #1f2937;
    --color-borde: #d1d5db;
    --radio: 8px;
}

* { box-sizing: border-box; }

body {
    margin: 0;
    font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    background: var(--color-fondo);
    color: var(--color-texto);
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}

/* Cabecera y navegación */
.cabecera {
    background: var(--color-primario);
    color: #fff;
    padding: 0.8rem 2rem;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
}
.cabecera a { color: #fff; text-decoration: none; }
.logo { font-size: 1.4rem; font-weight: bold; }
.cabecera nav { display: flex; flex-wrap: wrap; gap: 1.2rem; }
.cabecera nav a { padding: 0.3rem 0; border-bottom: 2px solid transparent; }
.cabecera nav a:hover { border-bottom-color: #fff; }

/* Contenido */
.contenedor { flex: 1; width: min(1100px, 92%); margin: 2rem auto; }
h1 { margin-top: 0; color: var(--color-primario-oscuro); }
.subtitulo { color: #6b7280; }

/* Tarjetas de la página de inicio */
.tarjetas {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1.2rem;
    margin-top: 1.5rem;
}
.tarjeta {
    background: #fff;
    border-radius: var(--radio);
    padding: 1.5rem;
    text-decoration: none;
    color: inherit;
    box-shadow: 0 1px 4px rgba(0, 0, 0, 0.12);
    transition: transform 0.15s, box-shadow 0.15s;
}
.tarjeta:hover { transform: translateY(-4px); box-shadow: 0 6px 14px rgba(0, 0, 0, 0.18); }
.tarjeta .icono { font-size: 2.2rem; }
.tarjeta h2 { margin: 0.5rem 0 0.3rem; font-size: 1.15rem; color: var(--color-primario-oscuro); }
.tarjeta p { margin: 0; color: #6b7280; }

/* Tablas */
.tabla {
    width: 100%;
    border-collapse: collapse;
    background: #fff;
    border-radius: var(--radio);
    overflow: hidden;
    box-shadow: 0 1px 4px rgba(0, 0, 0, 0.12);
    margin-bottom: 1.5rem;
}
.tabla th, .tabla td { padding: 0.7rem 1rem; text-align: left; }
.tabla thead { background: var(--color-primario); color: #fff; }
.tabla tbody tr:nth-child(even) { background: #f9fafb; }
.tabla tbody tr:hover { background: #eff6ff; }
.vacio { text-align: center; color: #9ca3af; font-style: italic; }

/* Formularios */
.formulario {
    background: #fff;
    padding: 1.5rem;
    border-radius: var(--radio);
    box-shadow: 0 1px 4px rgba(0, 0, 0, 0.12);
    max-width: 520px;
    margin-bottom: 1.5rem;
}
.formulario div { margin-bottom: 1rem; }
.formulario label { display: block; margin-bottom: 0.3rem; font-weight: 600; }
.formulario input, .formulario select {
    width: 100%;
    padding: 0.55rem 0.7rem;
    border: 1px solid var(--color-borde);
    border-radius: 6px;
    font-size: 1rem;
}
.formulario input:focus, .formulario select:focus {
    outline: 2px solid var(--color-primario);
    border-color: transparent;
}
.formulario ul { color: #b91c1c; margin: 0.3rem 0 0; padding-left: 1.2rem; font-size: 0.9rem; }
.formulario-buscar { display: flex; align-items: flex-end; gap: 1rem; }
.formulario-buscar div { flex: 1; margin-bottom: 0; }

/* Botones */
button, .boton {
    display: inline-block;
    background: var(--color-primario);
    color: #fff;
    border: none;
    border-radius: 6px;
    padding: 0.6rem 1.2rem;
    font-size: 1rem;
    text-decoration: none;
    cursor: pointer;
    transition: background 0.15s;
}
button:hover, .boton:hover { background: var(--color-primario-oscuro); }
.boton-secundario { background: #6b7280; }
.boton-secundario:hover { background: #4b5563; }

/* Mensajes flash */
.alerta { padding: 0.9rem 1.2rem; border-radius: 6px; margin-bottom: 1.2rem; border-left: 5px solid; }
.alerta-success { background: #dcfce7; color: #166534; border-color: #16a34a; }
.alerta-error   { background: #fee2e2; color: #991b1b; border-color: #dc2626; }

/* Pie */
.pie { text-align: center; padding: 1rem; color: #6b7280; font-size: 0.9rem; }

@media (max-width: 700px) {
    .tabla { display: block; overflow-x: auto; }
    .formulario-buscar { flex-direction: column; align-items: stretch; }
}
```

### Paso 10 · Probar la aplicación

```bash
symfony server:start
```

| URL | Resultado esperado |
|---|---|
| `/inicio` | Cuatro tarjetas con las opciones |
| `/oficinas` | Tabla con las 5 oficinas |
| `/empleados` | Tabla con los 6 empleados y el nombre de su oficina |
| `/crear_oficinas` | Formulario; al guardar → redirige a `/oficinas` con mensaje verde |
| `/update_empleados?numero=999` | Mensaje rojo «No existe ningún empleado con el número 999» |
| `/update_empleados?numero=103` | Formulario relleno con los datos de Marta Sánchez |

!!! success "Lista de comprobación antes de entregar"
    - [ ] `symfony console doctrine:schema:validate` sin errores.
    - [ ] `doctrine:fixtures:load` funciona desde cero (borra la BD, migra y carga).
    - [ ] La carpeta `src/DataFixtures/Data/` contiene `OficinaData.php` y `EmpleadoData.php`.
    - [ ] Se puede crear una oficina con un número ya existente → muestra error, no excepción.
    - [ ] Se puede dejar un campo vacío en el formulario → muestra errores de validación.
    - [ ] Las credenciales de la BD están en `.env.local` (no subir a Git).
    - [ ] Entrega: proyecto sin la carpeta `vendor/` ni `var/` (o repositorio Git).

## Ampliaciones propuestas

1. Mostrar en `/oficinas` el **número de empleados** de cada oficina (relación bidireccional o consulta con `COUNT`).
2. Añadir **borrado** de empleados con confirmación y CSRF.
3. Añadir **filtro por oficina** en `/empleados`.
4. Convertir `/update_empleados` en una página con **lista desplegable** de empleados en vez de pedir el número.
5. Añadir **paginación** al listado de empleados.
