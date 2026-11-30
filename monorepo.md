# Monorepo

Objetivo, construir un estándar de monorepo orientado a una capacidad de negocio, con microfrontends multiplataforma y lógica compartida.

 ## Tabla de contenido

- [Propósito y alcance](#Propósito-y-alcance)
- [Scaffolding](#Scaffolding)
- [Naming Convention](#Naming-Convention)
- [Package Boundaries](#Package-Boundaries)
- [Domain Layer](#Domain-Layer)
- [Application Layer](#Application-Layer)
- [Data Layer](#Data-Layer)
- [Presentation Layer](#Presentation-Layer)
- [Dependency Rules](#Dependency-Rules)
- [Public API](#Public-API)
- [Workspace Configuration](#Workspace-Configuration)

## Propósito y alcance

El monorepo constituye una unidad arquitectónica autónoma, responsable de resolver una capacidad específica del negocio, independientemente de la tecnología o plataforma de presentación.

Permite compartir una única implementación de la lógica de negocio entre los microfrontends Web y Mobile.

### Alcance

Dentro del monorepo

- Modelos y reglas de negocio
- Casos de uso
- Acceso a datos
- Microfrontends Web y Mobile
- Pruebas y configuración propia

Fuera del monorepo

- Shell Web y Mobile
- Networking transversal
- Design System corporativo
- Autenticación global
- Infraestructura transversal
- Otras capacidades de negocio

### Principios arquitectónicos

- Business First: la capacidad de negocio define la identidad del monorepo.
- Platform Agnostic: la lógica de negocio es independiente de la plataforma.
- Single Implementation: una única implementación de la lógica de negocio.
- Presentation Isolation: Web y Mobile son mecanismos de presentación independientes.
- Functional Boundary: el monorepo se limita a su propia capacidad de negocio.
- Autonomy: cada monorepo constituye una unidad arquitectónica autónoma.


## Scaffolding

Establecer una estructura de directorios que represente explícitamente la capacidad de negocio, separe la presentación de las capas compartidas y sea independiente de las tecnologías utilizadas.

```code
[business-capability]/
├── microfrontends/
│   ├── web/ # Paquete
│   └── mobile/ # Paquete
│
├── packages/
│   ├── domain/ # Paquete
│   ├── application/ # Paquete
│   └── data/ # Paquete
│   └── composition/ # Paquete
│
├── package.json
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
├── tsconfig.base.json
└── README.md
```

### Composición del monorepo

El monorepo estará compuesto por 5 paquetes de workspace, distribuidos en dos categorías:

| Paquete     | Tipo        | Responsabilidad                    |
|-------------|-------------|------------------------------------|
| web         | Application | Presentación Web.                  |
| mobile      | Application | Presentación Mobile.               |
| domain      | Library     | Modelos y reglas de negocio.       |
| application | Library     | Casos de uso y orquestación.       |
| data        | Library     | Implementación del acceso a datos. |

Cada paquete tendrá su propio package.json, identidad, dependencias y responsabilidades.El package.json raíz será responsable de la gestión del monorepo y no se contabilizará como uno de los cinco paquetes funcionales.

## Naming Convention

Establecer una nomenclatura consistente y semántica que permita identificar la capacidad de negocio y la responsabilidad arquitectónica de cada componente del monorepo.

### Convenciones de nomenclatura

| Elemento                   | Convención           | Ejemplo          |
|----------------------------|----------------------|------------------|
| Repositorio                | capability           | accounts         |
| Directorio de presentación | platform             | web              |
| Directorio de capa         | layer                | domain           |
| Paquete de presentación    | @capability/platform | @accounts/web    |
| Paquete de biblioteca      | @capability/layer    | @accounts/domain |

### Identidad de los paquetes

| Directorio            | Nombre del paquete    |
|-----------------------|-----------------------|
| microfrontends/web    | @accounts/web.        |
| microfrontends/mobile | @accounts/mobile      |
| packages/domain       | @accounts/domain      |
| packages/application  | @accounts/application |
| packages/data         | @accounts/data        |


### Anatomía del nombre

```code
@[capacidad de negocio]\[domain(responsabilidad)]
```

Ejemplo:

```typescript
import { GetAccounts } from '@accounts/application';
```

## Package Boundaries

Cada paquete constituye una unidad arquitectónica independiente con una responsabilidad claramente definida.

### Límites y responsabilidades

| Paquete               | Responsabilidad                                        | Fuera de su responsabilidad                 |
|-----------------------|--------------------------------------------------------|---------------------------------------------|
| @accounts/domain      | Entidades, modelos y reglas de negocio.                | Frameworks, presentación y acceso a datos.  |
| @accounts/application | Casos de uso, orquestación y contratos de aplicación.  | HTTP, persistencia y presentación.          |
| @accounts/data        | Repositorios, fuentes de datos, DTOs, mappers y caché. | Reglas de negocio y networking transversal. |
| @accounts/mfe-web     | Presentación y comportamiento específico de Web.       | Lógica de negocio y acceso directo a datos. |
| @accounts/mfe-mobile  | Presentación y comportamiento específico de Mobile.    | Lógica de negocio y acceso directo a datos. |


## Domain Layer

Encapsular el conocimiento, los conceptos y las reglas de negocio de la capacidad, manteniendo su independencia respecto a las tecnologías, plataformas y mecanismos de infraestructura.

El paquete @accounts/domain representa el núcleo del negocio.

### Estructura

packages/
└── domain/
    ├── src/
    │   ├── account/
    │   └── index.ts
    ├── package.json
    ├── tsconfig.json
    └── README.md

Cada concepto podrá contener sus propias entidades, Value Objects, contratos, reglas y errores, según sus necesidades.

## Application Layer

Encapsular los casos de uso de la capacidad de negocio, coordinando las operaciones del dominio y estableciendo los contratos necesarios para interactuar con otras capas.

El paquete @accounts/application constituye el principal punto de consumo funcional para los microfrontends Web y Mobile.

### Estructura

packages/
└── application/
    ├── src/
    │   ├── get-accounts/
    │   ├── get-account-detail/
    │   └── index.ts
    ├── package.json
    ├── tsconfig.json
    └── README.md

Cada funcionalidad podrá contener sus propios contratos, modelos de entrada y salida y componentes de orquestación, según sus necesidades.

## Data Layer

Encapsular los mecanismos de acceso a datos de la capacidad de negocio, aislando al dominio y a la aplicación de los detalles de infraestructura y de las fuentes de información.

El paquete @accounts/data proporciona las implementaciones concretas necesarias para satisfacer los contratos definidos por las capas internas.

### Estructura

packages/
└── data/
    ├── src/
    │   ├── account/
    │   │   ├── account.repository.ts
    │   │   ├── account.remote-data-source.ts
    │   │   ├── account.dto.ts
    │   │   └── account.mapper.ts
    │   └── index.ts
    ├── package.json
    ├── tsconfig.json
    └── README.md

La capa de datos consumirá la biblioteca transversal de Networking, sin implementar nuevamente sus mecanismos de comunicación.

## Presentation Layer

Definir la organización y las responsabilidades de los microfrontends Web y Mobile, garantizando que la presentación sea independiente de la lógica de negocio compartida.

Cada microfrontend constituye una implementación de presentación específica para su plataforma.

### Estructura

microfrontends/
├── web/
│   ├── src/
│   ├── package.json
│   └── tsconfig.json
└── mobile/
    ├── src/
    ├── package.json
    └── tsconfig.json

Los microfrontends consumirán las funcionalidades de negocio mediante la capa de aplicación y no tendrán dependencias entre sí.

## Dependency Rules

Establecer las dependencias permitidas y prohibidas entre los paquetes del monorepo, garantizando la independencia del dominio, el bajo acoplamiento y el cumplimiento de los límites arquitectónicos.

### Grafo de dependencias

```mermaid
flowchart TD
    Web["@accounts/mfe-web"]
    Mobile["@accounts/mfe-mobile"]
    Application["@accounts/application"]
    Domain["@accounts/domain"]
    Data["@accounts/data"]
    Networking["Networking Cross"]

    Web --> Application
    Mobile --> Application
    Application --> Domain
    Data --> Application
    Data --> Domain
    Data --> Networking

    Web -.-> Data
    Mobile -.-> Data
```

Las flechas continuas representan dependencias permitidas. Las flechas discontinuas representan dependencias restringidas.

| Desde / Hacia | Domain | Application | Data | Web | Mobile |
|---------------|--------|-------------|------|-----|--------|
| Domain        | —      | ❌          | ❌    | ❌  | ❌     |
| Application   | ✅     | —           | ❌    | ❌  | ❌     |
| Data          | ✅     | ✅          | —     | ❌  | ❌     |
| Web           | ⚠️     | ✅          | ⚠️    | —   | ❌     |
| Mobile        | ⚠️     | ✅          | ⚠️    | ❌  | —      |

- ✅ Permitida.
- ❌ Prohibida.
- ⚠️ Restringida.

### Dependencias externas

| Dependencia                            | Ubicación permitida                   |
|----------------------------------------|---------------------------------------|
| Angular                                | MFE Web                               |
| React Native                           | MFE Mobile                            |
| Networking Cross                       | Data                                  |
| APIs del navegador                     | MFE Web                               |
| APIs nativas                           | MFE Mobile                            |
| Bibliotecas agnósticas a la plataforma | Capas compatibles, bajo justificación |

### Reglas arquitectónicas

1. Domain no depende de ninguna otra capa del monorepo.
2. Application no depende de implementaciones de Data.
3. Data implementa los contratos definidos por las capas internas.
4. Los microfrontends consumen las funcionalidades de negocio mediante Application.
5. Los microfrontends no dependen entre sí.
6. Todas las dependencias deben declararse explícitamente en el `package.json` correspondiente.
7. El consumo entre paquetes se realiza mediante sus APIs públicas.
8. Se prohíben las dependencias circulares.
9. Se prohíbe el consumo de dependencias transitivas no declaradas.
10. Se prohíben las importaciones relativas entre paquetes.
11. Se prohíben los aliases que evadan los límites entre paquetes.
12. Las capas compartidas no deben depender de frameworks de presentación ni de APIs específicas de plataforma.

## Public API

### Propósito

Definir qué componentes expone cada paquete del monorepo y cómo
encapsula sus detalles internos de implementación.

Cada paquete deberá proporcionar una API pública explícita,
controlada y consistente con su responsabilidad arquitectónica.

### Responsabilidades de exposición

| Paquete | API pública | Implementación privada |
|---|---|---|
| `@accounts/domain` | Entidades, Value Objects y contratos de dominio necesarios | Reglas y componentes internos |
| `@accounts/application` | Casos de uso, contratos y modelos de entrada y salida | Detalles de orquestación |
| `@accounts/data` | Implementaciones y factories necesarias para la composición | DTOs, mappers y data sources |
| `@accounts/mfe-web` | Puntos de integración con la Shell Web | Componentes y estado de presentación |
| `@accounts/mfe-mobile` | Puntos de integración con la Shell Mobile | Componentes y estado de presentación |

### Entry Point

Cada biblioteca tendrá un archivo `src/index.ts` que definirá
explícitamente su API pública.

```text
packages/
└── application/
    ├── src/
    │   ├── get-accounts/
    │   ├── get-account-detail/
    │   └── index.ts
    └── package.json
```

Ejemplo de `index.ts`:

```typescript
export { GetAccounts } from './get-accounts/get-accounts';
export { GetAccountDetail } from './get-account-detail/get-account-detail';
```

Se priorizarán las exportaciones explícitas sobre `export *`,
evitando exponer accidentalmente componentes internos.

### Package Exports

El atributo `exports` del `package.json` establecerá los puntos
de entrada públicos del paquete.

La configuración concreta de las rutas dependerá de la estrategia
de compilación y consumo que se defina posteriormente.

Los subpath exports únicamente se utilizarán cuando exista una
necesidad arquitectónica justificada.

### Consumo entre paquetes

#### Permitido

```typescript
import { GetAccounts } from '@accounts/application';
```

#### Prohibido

```typescript
import { GetAccounts } from '@accounts/application/src/get-accounts';
```

```typescript
import { GetAccounts } from '../../packages/application/src/get-accounts';
```

Los consumidores deberán conocer el contrato público del paquete,
pero no su estructura interna.

### Reglas arquitectónicas

1. Cada biblioteca deberá definir explícitamente su API pública.
2. Los paquetes se consumirán mediante su nombre de workspace.
3. Se prohíben los deep imports hacia implementaciones internas.
4. Se prohíben las importaciones relativas entre paquetes.
5. Solo se exportarán componentes necesarios para otros consumidores.
6. Los detalles internos permanecerán encapsulados.
7. Data expondrá únicamente los componentes necesarios para
   el ensamblaje de dependencias.
8. La API pública deberá respetar las reglas de dependencia
   establecidas en la etapa 09.

## Composition Root

El problema que resuelve Composition Root no es de negocio, sino de construcción de dependencias.


Tenemos un caso de uso en Application

```typescript
class GetAccounts {
  constructor(private repository: AccountRepository) {}

  execute() {
    return this.repository.findAll();
  }
}
```

GetAccounts necesita un repositorio, pero únicamente conoce su interfaz. No sabe quién la implementa.

Tenemos una implementación en Data

```typescript
class RemoteAccountRepository implements AccountRepository {
  constructor(private httpClient: HttpClient) {}

  // Implementación de findAll()
}
```

Hasta aquí, todo respeta nuestras reglas arquitectónicas.

Pero alguien necesita conectar ambas clases:

```typescript
const repository = new RemoteAccountRepository(httpClient);
const getAccounts = new GetAccounts(repository);
```

`Composition` Simplemente conecta las piezas.

```typescript
export function createAccounts(httpClient: HttpClient) {
  const repository = new RemoteAccountRepository(httpClient);

  return {
    getAccounts: new GetAccounts(repository)
  };
}
```

`web o mobile` lo usarian:

```typescript
import { createAccounts } from '@accounts/composition';

const accounts = createAccounts(httpClient);

accounts.getAccounts.execute();
```

el scaffolding quedaria:

accounts/
├── microfrontends/
│   ├── web/
│   └── mobile/
└── packages/
    ├── domain/
    ├── application/
    ├── data/
    └── composition/

## Workspace Configuration

Configurar pnpm Workspaces para gestionar los proyectos del monorepo, sus dependencias internas y sus comandos desde un único lugar.

El archivo pnpm-workspace.yaml ubicado en la raíz define qué directorios contienen los proyectos del workspace.

```yaml
packages:
  - 'microfrontends/*'
  - 'packages/*'
```

Con esta configuración, pnpm reconoce los seis proyectos:

accounts/
├── microfrontends/
│   ├── web/
│   └── mobile/
├── packages/
│   ├── domain/
│   ├── application/
│   ├── data/
│   └── composition/
├── package.json
├── pnpm-workspace.yaml
└── pnpm-lock.yaml

### Dependencias internas

Los paquetes locales se referencian mediante el protocolo workspace:*.

Por ejemplo, packages/composition/package.json:

```json
{
  "name": "@accounts/composition",
  "private": true,
  "dependencies": {
    "@accounts/application": "workspace:*",
    "@accounts/data": "workspace:*"
  }
}
```
