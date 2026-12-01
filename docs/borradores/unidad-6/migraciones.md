# Migraciones

Una vez definidas las entidades, la BD **todavía no tiene las tablas**. Las **migraciones** son clases PHP
que contienen el SQL necesario para llevar el esquema de un estado al siguiente, y permiten:

- Reproducir el esquema en cualquier máquina (compañeros, servidor de producción).
- Mantener un **historial versionado** (se guardan en Git).
- **Deshacer** cambios (`down()`).

## Flujo de trabajo

```mermaid
graph LR
    A[Modificar entidad] --> B[make:migration]
    B --> C[Revisar el fichero generado]
    C --> D[doctrine:migrations:migrate]
    D --> E[(BD actualizada)]
```

### 1. Generar la migración

```bash
symfony console make:migration
```

Doctrine **compara** las entidades con el estado actual de la BD y escribe sólo la diferencia:

```php title="migrations/Version20261201101530.php"
<?php

declare(strict_types=1);

namespace DoctrineMigrations;

use Doctrine\DBAL\Schema\Schema;
use Doctrine\Migrations\AbstractMigration;

final class Version20261201101530 extends AbstractMigration
{
    public function getDescription(): string
    {
        return 'Crea las tablas oficina y empleado';
    }

    public function up(Schema $schema): void
    {
        $this->addSql('CREATE TABLE oficina (id INT AUTO_INCREMENT NOT NULL, numero INT NOT NULL, nombre VARCHAR(100) NOT NULL, direccion VARCHAR(150) NOT NULL, ciudad VARCHAR(100) NOT NULL, UNIQUE INDEX UNIQ_... (numero), PRIMARY KEY(id)) DEFAULT CHARACTER SET utf8mb4');
        $this->addSql('CREATE TABLE empleado (...)');
        $this->addSql('ALTER TABLE empleado ADD CONSTRAINT FK_... FOREIGN KEY (oficina_id) REFERENCES oficina (id)');
    }

    public function down(Schema $schema): void
    {
        $this->addSql('ALTER TABLE empleado DROP FOREIGN KEY FK_...');
        $this->addSql('DROP TABLE empleado');
        $this->addSql('DROP TABLE oficina');
    }
}
```

!!! warning "Revisa siempre la migración antes de ejecutarla"
    Doctrine puede interpretar un *renombrado* de propiedad como «borrar columna + crear columna nueva»,
    **perdiendo los datos**. Si renombras, edita el SQL a mano con `ALTER TABLE ... CHANGE`.

### 2. Ejecutar la migración

```bash
symfony console doctrine:migrations:migrate
```

Pide confirmación (`yes`). Para omitirla (scripts, despliegues): añade `--no-interaction` (`-n`).

### 3. Comprobar

```bash
symfony console doctrine:migrations:status
symfony console doctrine:schema:validate
```

`schema:validate` indica si el **mapeo** es correcto y si la **BD está sincronizada** con las entidades.

## Comandos de migraciones

| Comando | Descripción |
|---|---|
| `make:migration` | Genera una migración con las diferencias detectadas |
| `doctrine:migrations:migrate` | Ejecuta todas las migraciones pendientes |
| `doctrine:migrations:migrate prev` | **Deshace** la última migración (ejecuta `down()`) |
| `doctrine:migrations:migrate first` | Vuelve al estado inicial (sin tablas) |
| `doctrine:migrations:migrate latest` | Avanza a la última versión |
| `doctrine:migrations:status` | Estado actual y migraciones pendientes |
| `doctrine:migrations:list` | Lista todas las migraciones y si están aplicadas |
| `doctrine:migrations:diff` | Equivalente a `make:migration` (sin asistente) |
| `doctrine:migrations:execute --up Version...` | Ejecuta una migración concreta |

La BD guarda qué migraciones se han aplicado en la tabla `doctrine_migration_versions`.

## Cambiar una entidad ya migrada

Ejemplo: añadimos el campo `telefono` a `Oficina`.

```bash
symfony console make:entity Oficina       # añadir el campo telefono (string, nullable)
symfony console make:migration            # genera sólo ALTER TABLE oficina ADD telefono ...
symfony console doctrine:migrations:migrate
```

!!! tip "Regla de oro"
    **Nunca edites una migración que ya se haya ejecutado** (o subido a Git y la tengan tus compañeros).
    Crea una migración nueva con el cambio.

!!! tip "Campo obligatorio en tabla con datos"
    Si añades una columna `NOT NULL` a una tabla que ya tiene filas, la migración fallará.
    Soluciones: hacerla `nullable: true` al principio, o editar la migración para añadir `DEFAULT`.

## Alternativa rápida (sólo desarrollo)

```bash
symfony console doctrine:schema:update --force
```

Sincroniza la BD con las entidades **sin crear migración**. Es útil para experimentar, pero:

!!! danger "No usar en producción ni en trabajo en equipo"
    No deja historial ni permite deshacer. En esta unidad usaremos **siempre migraciones**.

## Empezar de cero en desarrollo

```bash
symfony console doctrine:database:drop --force
symfony console doctrine:database:create
symfony console doctrine:migrations:migrate -n
symfony console doctrine:fixtures:load -n
```

## Errores frecuentes

| Error | Causa probable | Solución |
|---|---|---|
| `Table 'x' already exists` | La tabla se creó con `schema:update` o a mano | Borrar la BD y repetir, o sincronizar con `migrations:version --add` |
| `No changes detected` | Entidad sin cambios o mapeo no detectado | Comprobar `src/Entity` y el namespace |
| `Unknown database` | No se ha ejecutado `database:create` | Crear la BD |
| `Access denied for user` | Usuario/clave incorrectos en `.env.local` | Revisar `DATABASE_URL` |
| `Cannot add foreign key constraint` | Tipos distintos o datos huérfanos | Revisar el tipo de la columna y los datos |
