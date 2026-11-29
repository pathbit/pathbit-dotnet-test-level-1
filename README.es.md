# Selección de personal de PATHBIT - Desafío de desarrollo .NET nivel 1

[Português (Brasil)](README.md) · [English](README.en.md) · [Español](README.es.md)

## Introducción

Este desafío propone construir una API REST en .NET con C#, con énfasis en las prácticas de desarrollo, el diseño de software y la arquitectura de sistemas. El objetivo es desarrollar un sistema de gestión de clientes y pedidos que aplique conceptos modernos de programación y diseño arquitectónico.

## Requisitos previos

Este repositorio contiene el enunciado. Crea la solución en tu propio repositorio y configura allí su entorno de ejecución.

- **SDK de .NET 8 o posterior.** Instala el SDK y comprueba las versiones disponibles con `dotnet --list-sdks`. Usa una versión que cumpla el enunciado y sea compatible con la versión de Entity Framework Core elegida para tu solución. [Descargar el SDK de .NET](https://dotnet.microsoft.com/download) · [Compatibilidad de EF Core](https://learn.microsoft.com/en-us/ef/core/what-is-new/)
- **PostgreSQL.** Ten una instancia disponible. Para ejecutar la solución en local, puedes instalar la base de datos o ejecutarla en un contenedor. [Descargar PostgreSQL](https://www.postgresql.org/download/) · [Imagen oficial de PostgreSQL](https://hub.docker.com/_/postgres)
- **Docker con Compose.** Instálalo para preparar y comprobar la ejecución en contenedores que se pide en la entrega. Comprueba la instalación con `docker compose version`. [Instalar Docker Compose](https://docs.docker.com/compose/install/)
- **Git y GitHub.** Usa Git para versionar la solución y tu cuenta de GitHub para publicarla en el repositorio personal solicitado. [Descargar Git](https://git-scm.com/downloads) · [GitHub](https://github.com/)
- **Dependencias del proyecto y servicio de códigos postales.** Añade xUnit y Entity Framework Core al proyecto según el enunciado. El registro de pedidos consulta ViaCEP durante la ejecución. [xUnit](https://xunit.net/) · [Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/) · [ViaCEP](https://viacep.com.br/)

## Importante

1. Crea las operaciones CRUD de todas las entidades mencionadas en este proyecto.
2. Respeta las reglas obligatorias y añade las reglas, los endpoints y los demás elementos que hagan falta para entregar las operaciones CRUD del proyecto.
3. Aplica prácticas habituales del sector y propón mejores soluciones al problema. Sé creativo.
4. Las pruebas unitarias son importantes y obligatorias. Buscamos una cobertura mínima de pruebas del 70% para este proyecto.

## Tecnologías y prácticas requeridas

- Usa .NET 8 o posterior con C#.
- Aplica la programación orientada a objetos, los principios SOLID y Clean Code.
- Implementa pruebas unitarias con xUnit.
- Usa PostgreSQL.
- Usa la versión estable más reciente de Entity Framework Core compatible con el .NET de destino de la solución.
- Protege los endpoints de la API con autenticación Basic.
- Documenta la API con Swagger.
- Registra los logs en el archivo de texto `./logs/application.log` y excluye los archivos de log del control de versiones mediante `.gitignore`.

## Estructura del proyecto

Sigue el diseño dirigido por el dominio (DDD) y organiza el proyecto en las siguientes carpetas.

- `./src`
  - `./Api`
  - `./Application`
  - `./Common`
  - `./Domain`
  - `./Infrastructure`
- `./tests/UnitTests`

## Desafío - Sistema de gestión de clientes y pedidos

### Entidades principales

- **User.** ID de usuario (GUID), correo electrónico, nombre de usuario, contraseña y tipo de usuario (`CLIENTE` o `ADMINISTRADOR`).
- **Customer.** ID de cliente (GUID), nombre y correo electrónico.
- **Product.** ID de producto (GUID), nombre, precio y cantidad disponible.
- **Order.** ID de pedido (GUID), fecha del pedido, estado (`ENVIADO`), ID del cliente, ID del producto, cantidad, precio, código postal y dirección de entrega.
- **Nota.** Vincula las entidades Order, Product y Customer mediante relaciones de clave foránea.

### Endpoints y reglas obligatorias

> [1] Genera automáticamente los ID en formato `GUID`.
>
> [2] Crea los demás endpoints y reglas que consideres necesarios.
>
> [3] LAS REGLAS QUE FIGURAN A CONTINUACIÓN SON OBLIGATORIAS. IMPLEMENTA LAS DEMÁS REGLAS Y ENDPOINTS NECESARIOS PARA UN PROYECTO MÁS RESILIENTE Y COMPLETO.

- **POST /signup** registra clientes y usuarios y almacena la contraseña como un hash SHA256.
  - Proporciona los datos que se guardarán en la tabla Customer y una contraseña.
  - Guarda el nombre de usuario (el correo electrónico), el correo y la contraseña en User, y el nombre y el correo en Customer.
  - Almacena la contraseña como un hash mediante SHA256.
  - **Nota.** Este endpoint debe estar disponible sin autorización JWT.

- **POST /login** autentica al usuario y genera un JWT con una validez de una hora.
  - Proporciona el nombre de usuario y la contraseña.
  - Calcula el hash de la contraseña y compara las credenciales proporcionadas con los datos almacenados en la base.
  - Genera un JWT válido por un máximo de una hora para los demás endpoints. Incluye el ID del cliente, el nombre y el correo electrónico.
  - **Nota.** Este endpoint debe estar disponible sin autorización JWT.

- **POST /products** permite a los administradores registrar productos.
  - Solo los usuarios de tipo `ADMINISTRADOR` pueden registrar productos.
  - La cantidad del producto debe ser un número entero mayor que cero.

- **POST /orders** es exclusivo para clientes y valida la dirección de entrega, el producto y la cantidad.
  - Solo los usuarios de tipo `CLIENTE` pueden enviar pedidos.
  - Al enviar el pedido, consulta la dirección de entrega mediante viacep.com.br. Rechaza el pedido si la dirección no existe.
  - Usa el ID del cliente indicado en el token.
  - Comprueba que el producto solicitado exista.
  - Comprueba que la cantidad disponible sea mayor que la cantidad del pedido.
  - Actualiza la cantidad disponible después de guardar un pedido en la base de datos. Usa una transacción para aplicar la regla de forma segura.

### Operaciones específicas

- Detalla las operaciones de gestión de clientes, pedidos y productos.
- Valida y actualiza de forma segura las cantidades disponibles.

### Criterios de entrega

- Aloja el código fuente en GitHub. Documenta en el `README.md` cómo ejecutar el proyecto en local, ejecutarlo con Docker y evaluar la cobertura de pruebas.
- Documenta los endpoints con Swagger.
- Incluye un `Dockerfile` y un `docker-compose.yml` para ejecutar el proyecto con Docker.
- Coloca los scripts de configuración inicial de la base de datos en `./scripts/db`.

### Evaluación

La evaluación se centra en tu estrategia de gestión de pedidos, la cobertura y la calidad de las pruebas unitarias, la calidad del código, la aplicación de los principios SOLID y Clean Code, el diseño y el rendimiento de la base de datos, el uso correcto de los métodos y códigos de estado HTTP y el manejo de errores en la API.

## Cómo verificar tu solución

- Ejecuta la API en local y mediante Docker Compose según el README de tu solución. En ambos casos, comprueba que la API pueda acceder a PostgreSQL y que la documentación de Swagger se abra.
- Recorre el registro, el inicio de sesión y las operaciones de clientes y administradores con datos de prueba. Comprueba la duración del JWT, la consulta a ViaCEP y la actualización del inventario al registrar un pedido válido. Prueba también con un código postal inválido y un pedido cuya cantidad quede fuera de lo permitido.
- Ejecuta las pruebas xUnit desde tu solución con `dotnet test`. Consulta el informe de cobertura de la herramienta elegida para comprobar que se alcanza el 70% solicitado.

## Entrega

Al terminar el desafío, publica el código en un repositorio Git público y personal a tu nombre y envía el enlace al equipo de selección de PATHBIT. Documenta los pasos de ejecución y cualquier otra información que consideres pertinente.

¡Buena suerte!

---

## Configuración de los agentes de código

Usa Node.js 24 o posterior con npm para recrear la configuración de agentes después de clonar el repositorio. [Descargar Node.js](https://nodejs.org/en/download).

```console
node .pbai4devs/scripts/sincronizar-agentes/SCRIPT.mjs
node .pbai4devs/scripts/sincronizar-agentes/SCRIPT.mjs --check
```

La selección se guarda en `.pbai4devs/project.json`. El segundo comando comprueba si los archivos locales de los agentes están actualizados.

---

## Contributing and Branch Protection

Para proponer correcciones al enunciado, abre una [incidencia](https://github.com/pathbit/pathbit-dotnet-test-level-1/issues) o envía una pull request desde tu fork a `master` y espera la revisión. Para presentar tu solución, sigue las instrucciones de [Entrega](#entrega).

---

## 📄 License

Este repositorio carece de archivo de licencia. Si tienes preguntas sobre el uso o la redistribución del enunciado, consulta a Pathbit.

---

Developed with ❤️ by [Pathbit](https://www.pathbit.com.br/)
