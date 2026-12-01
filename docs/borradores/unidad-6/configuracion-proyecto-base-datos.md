# Configuración del proyecto y de la base de datos

## Crear el proyecto

=== "Symfony CLI"

    ```bash
    symfony new empresa --webapp
    cd empresa
    ```

=== "Composer"

    ```bash
    composer create-project symfony/skeleton:"7.*" empresa
    cd empresa
    composer require webapp
    ```

!!! note "¿Qué incluye `--webapp`?"
    El paquete *webapp* instala, entre otros: `symfony/orm-pack` (Doctrine ORM + Migrations + DoctrineBundle),
    Twig, Form, Validator, Security, Mailer, AssetMapper y `maker-bundle`. Si creas un proyecto *skeleton*
    sin él, instala lo necesario:

    ```bash
    composer require symfony/orm-pack
    composer require --dev symfony/maker-bundle
    ```

## Conexión a la base de datos

La conexión se define en la variable `DATABASE_URL`.

!!! danger "No toques `.env` con datos reales"
    El fichero `.env` **se sube al repositorio**. Las credenciales reales (o las propias de tu máquina)
    se escriben en **`.env.local`**, que está en `.gitignore` y tiene prioridad sobre `.env`.

```dotenv title=".env.local"
# MySQL / MariaDB
DATABASE_URL="mysql://root:@127.0.0.1:3306/Empresa?serverVersion=8.0.32&charset=utf8mb4"

# MariaDB (indica la versión con el sufijo -MariaDB)
# DATABASE_URL="mysql://root:@127.0.0.1:3306/Empresa?serverVersion=10.11.2-MariaDB&charset=utf8mb4"

# PostgreSQL
# DATABASE_URL="postgresql://usuario:clave@127.0.0.1:5432/Empresa?serverVersion=16&charset=utf8"

# SQLite
# DATABASE_URL="sqlite:///%kernel.project_dir%/var/data.db"
```

Estructura de la URL:

```text
mysql://  usuario : contraseña @ host : puerto / nombre_bd ? parámetros
```

| Parte | Ejemplo | Comentario |
|---|---|---|
| Driver | `mysql` | `postgresql`, `sqlite`… |
| Usuario / clave | `root:` | Clave vacía en XAMPP por defecto |
| Host y puerto | `127.0.0.1:3306` | |
| Base de datos | `Empresa` | |
| `serverVersion` | `8.0.32` | **Obligatorio ponerlo bien**, afecta al SQL generado |
| `charset` | `utf8mb4` | Soporta emojis y todos los caracteres |

!!! warning "Caracteres especiales en la contraseña"
    Si la clave contiene `@`, `:`, `/`, `#`… hay que codificarla (*url-encode*), por ejemplo `@` → `%40`.

## Crear la base de datos

```bash
symfony console doctrine:database:create
```

Salida esperada:

```text
Created database `Empresa` for connection named default
```

Otros comandos útiles:

| Comando | Para qué sirve |
|---|---|
| `doctrine:database:create` | Crea la BD indicada en `DATABASE_URL` |
| `doctrine:database:drop --force` | Elimina la BD (¡cuidado!) |
| `dbal:run-sql "SELECT 1"` | Ejecuta SQL directamente |
| `debug:config doctrine` | Muestra la configuración activa de Doctrine |

!!! tip "Nombres de BD y mayúsculas"
    En Linux, MySQL distingue mayúsculas en nombres de BD y tablas (`Empresa` ≠ `empresa`). En Windows
    no. Usa siempre el mismo nombre para evitar problemas al desplegar.

## Fichero `config/packages/doctrine.yaml`

Casi nunca hay que tocarlo, pero conviene conocerlo:

```yaml title="config/packages/doctrine.yaml"
doctrine:
    dbal:
        url: '%env(resolve:DATABASE_URL)%'
        profiling_collect_backtrace: '%kernel.debug%'
    orm:
        auto_generate_proxy_classes: true
        enable_lazy_ghost_objects: true
        naming_strategy: doctrine.orm.naming_strategy.underscore_number_aware
        auto_mapping: true
        mappings:
            App:
                type: attribute
                is_bundle: false
                dir: '%kernel.project_dir%/src/Entity'
                prefix: 'App\Entity'
                alias: App
```

Lo importante:

- `mappings.App.type: attribute` → el mapeo se escribe con **atributos PHP** en las entidades.
- `dir` y `prefix` → las entidades viven en `src/Entity` con namespace `App\Entity`.
- `naming_strategy: underscore` → la propiedad `fechaAlta` se convierte en la columna `fecha_alta`.
