# Formularios y validación con entidades

Symfony puede **vincular un formulario a una entidad**: al enviarlo, los datos rellenan el objeto
automáticamente y sólo queda guardarlo con `persist()` y `flush()`.

## Crear una clase de formulario («formulario externo»)

En lugar de construir el formulario dentro del controlador, se define en su propia clase, reutilizable
para crear **y** para editar.

```bash
symfony console make:form OficinaType Oficina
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
            ->add('nombre', TextType::class)
            ->add('direccion', TextType::class, ['label' => 'Dirección'])
            ->add('ciudad', TextType::class)
            ->add('guardar', SubmitType::class, ['label' => 'Guardar oficina']);
    }

    public function configureOptions(OptionsResolver $resolver): void
    {
        $resolver->setDefaults([
            'data_class' => Oficina::class,   // (1)!
        ]);
    }
}
```

1. Vincula el formulario con la entidad: los campos se leen y escriben en el objeto `Oficina`.

## Tipos de campo más usados

| Tipo | Uso | Campo HTML |
|---|---|---|
| `TextType` | Texto corto | `<input type="text">` |
| `TextareaType` | Texto largo | `<textarea>` |
| `IntegerType` / `NumberType` | Números | `<input type="number">` |
| `EmailType` | Correo | `<input type="email">` |
| `PasswordType` | Contraseña | `<input type="password">` |
| `DateType` | Fecha | `<input type="date">` |
| `CheckboxType` | Sí/no | `<input type="checkbox">` |
| `ChoiceType` | Lista fija de opciones | `<select>` / radios |
| `EntityType` | Opciones **procedentes de la BD** | `<select>` |
| `SubmitType` | Botón | `<button>` |

### `EntityType`: seleccionar una entidad relacionada

```php
use Symfony\Bridge\Doctrine\Form\Type\EntityType;

->add('oficina', EntityType::class, [
    'class' => Oficina::class,
    'choice_label' => 'nombre',          // propiedad que se muestra
    'placeholder' => '— Elige oficina —',
])
```

También puede mostrarse una expresión más rica con una función:

```php
'choice_label' => fn (Oficina $o) => $o->getNombre() . ' (' . $o->getCiudad() . ')',
```

## Controlador: crear

```php
#[Route('/crear_oficinas', name: 'crear_oficinas')]
public function crear(Request $request, EntityManagerInterface $em): Response
{
    $oficina = new Oficina();
    $form = $this->createForm(OficinaType::class, $oficina);   // (1)!
    $form->handleRequest($request);                           // (2)!

    if ($form->isSubmitted() && $form->isValid()) {           // (3)!
        $em->persist($oficina);
        $em->flush();

        $this->addFlash('success', 'Oficina creada correctamente');
        return $this->redirectToRoute('oficinas');            // (4)!
    }

    return $this->render('empresa/crear_oficina.html.twig', [
        'form' => $form,
    ]);
}
```

1. Se crea el formulario asociado a un objeto vacío.
2. Si la petición es `POST`, vuelca los datos en `$oficina`.
3. Se procesa sólo si se ha enviado **y** supera las validaciones.
4. Patrón **Post/Redirect/Get**: evita reenviar el formulario al recargar la página.

## Controlador: editar

Es igual, pero el objeto **viene de la BD** (y por tanto ya está gestionado; no hace falta `persist()`):

```php
$empleado = $empleadoRepository->findOneBy(['numero' => $numero]);
$form = $this->createForm(EmpleadoType::class, $empleado);
$form->handleRequest($request);

if ($form->isSubmitted() && $form->isValid()) {
    $em->flush();
}
```

## Plantilla Twig

```twig title="templates/empresa/crear_oficina.html.twig"
{% extends 'base.html.twig' %}

{% block title %}Nueva oficina{% endblock %}

{% block body %}
    <h1>Nueva oficina</h1>

    {{ form_start(form) }}
        {{ form_widget(form) }}
    {{ form_end(form) }}
{% endblock %}
```

Si quieres controlar el diseño de cada campo:

```twig
{{ form_start(form, {'attr': {'class': 'formulario'}}) }}
    <div class="campo">
        {{ form_label(form.nombre) }}
        {{ form_widget(form.nombre) }}
        {{ form_errors(form.nombre) }}
    </div>
    {{ form_row(form.ciudad) }}
    {{ form_row(form.guardar) }}
{{ form_end(form) }}
```

!!! tip "Tema de formulario"
    Para que los formularios salgan con estilos (por ejemplo Bootstrap), en `config/packages/twig.yaml`:
    ```yaml
    twig:
        form_themes: ['bootstrap_5_layout.html.twig']
    ```

## Validación con `Assert`

Las reglas se declaran en la **entidad**, con atributos. Se aplican al formulario y también a cualquier otro
uso del *Validator*.

```php title="src/Entity/Empleado.php"
use Symfony\Component\Validator\Constraints as Assert;
use Symfony\Bridge\Doctrine\Validator\Constraints\UniqueEntity;

#[UniqueEntity(fields: ['numero'], message: 'Ya existe un empleado con el número {{ value }}.')]
#[UniqueEntity(fields: ['email'], message: 'Ese email ya está registrado.')]
class Empleado
{
    #[Assert\NotBlank(message: 'El nombre es obligatorio')]
    #[Assert\Length(min: 2, max: 50)]
    #[ORM\Column(length: 50)]
    private ?string $nombre = null;

    #[Assert\NotNull]
    #[Assert\Range(min: 16, max: 70, notInRangeMessage: 'La edad debe estar entre {{ min }} y {{ max }}')]
    #[ORM\Column]
    private ?int $edad = null;

    #[Assert\NotBlank]
    #[Assert\Email(message: 'El email no es válido')]
    #[ORM\Column(length: 120, unique: true)]
    private ?string $email = null;
}
```

| Restricción | Comprueba |
|---|---|
| `NotBlank` | No vacío (ni `null` ni `''`) |
| `NotNull` | No `null` |
| `Length(min, max)` | Longitud del texto |
| `Range(min, max)` | Rango numérico |
| `Positive`, `PositiveOrZero` | Números positivos |
| `Email` | Formato de email |
| `Regex` | Expresión regular |
| `Choice` | Valor dentro de una lista |
| `Valid` | Valida también los objetos relacionados |
| `UniqueEntity` | **Valor único en la BD** (consulta antes de guardar) |

!!! info "`NotBlank` vs `nullable`"
    `Assert\NotBlank` valida el **formulario** (mensaje amigable). `nullable: false` en `Column` protege la
    **base de datos**. Conviene usar ambos.

### Desactivar la validación HTML5 del navegador (para probar las de Symfony)

```twig
{{ form_start(form, {'attr': {'novalidate': 'novalidate'}}) }}
```
