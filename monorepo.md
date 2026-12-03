# Monorepo

Objetivo, construir un estándar de monorepo orientado a una capacidad de negocio, con microfrontends multiplataforma y lógica compartida.

 ## Tabla de contenido

- [Propósito y alcance](#Propósito-y-alcance)
- [Scaffolding](#Scaffolding)
- [Microfrontend Scaffolding](#Microfrontend-Scaffolding)
- [Naming Convention](#Naming-Convention)
- [Package Boundaries](#Package-Boundaries)
- [Domain Layer](#Domain-Layer)
- [Application Layer](#Application-Layer)
- [Data Layer](#Data-Layer)
- [Presentation Layer](#Presentation-Layer)
- [Sandbox](#sandbox)
- [Dependency Rules](#Dependency-Rules)
- [Public API](#Public-API)
- [Factory](#factory)
- [Workspace Configuration](#Workspace-Configuration)
- [Ejemplo practico](#Ejemplo-practico)

## Propósito y alcance

El monorepo constituye una unidad arquitectónica autónoma, responsable de resolver una capacidad específica del negocio, independientemente de la tecnología o plataforma de presentación.

Permite compartir una única implementación de la lógica de negocio entre los microfrontends Web y Mobile.

### Alcance

Dentro del monorepo

- Modelos y reglas de negocio
- Casos de uso
- Acceso a datos
- Microfrontends Web y Mobile
- Sandbox para pruebas de integración de los microfrontends
- Pruebas y configuración propia

Fuera del monorepo

- Shells Web y Mobile de producción
- Networking transversal
- Design System corporativo
- Autenticación global
- Infraestructura transversal
- Otras capacidades de negocio

## Scaffolding

Establecer una estructura de directorios que represente explícitamente la capacidad de negocio, separe la presentación de las capas compartidas y sea independiente de las tecnologías utilizadas.

```text
[business-capability]/
├── microfrontends/
│   ├── web/ # Paquete
│   └── mobile/ # Paquete
│
├── packages/
│   ├── domain/ # Paquete
│   ├── application/ # Paquete
│   ├── data/ # Paquete
│   └── factory/ # Paquete
│
├── sandbox/ # Shell para pruebas de integración
├── package.json
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
├── tsconfig.base.json
└── README.md
```

### Paquetes del monorepo

El monorepo estará compuesto por 6 paquetes de workspace, distribuidos en dos categorías:

| Paquete     | Tipo        | Responsabilidad                    |
|-------------|-------------|------------------------------------|
| web         | Application | Presentación Web.                  |
| mobile      | Application | Presentación Mobile.               |
| domain      | Library     | Modelos y reglas de negocio.       |
| application | Library     | Casos de uso y orquestación.       |
| data        | Library     | Implementación del acceso a datos. |
| factory     | Library     | Ensamblaje de dependencias.        |

Cada paquete tendrá su propio package.json, identidad, dependencias y responsabilidades. El package.json raíz será responsable de la gestión del monorepo y no se contabilizará entre los seis paquetes del workspace.

## Microfrontend Scaffolding

Los microfrontends son responsables exclusivamente de la presentación. Su estructura interna se organiza por funcionalidades (Feature-based Architecture), independientemente de la tecnología utilizada.

```text
microfrontends/
└── web/
    ├── .../
    │   ├── bootstrap/
    │   ├── navigation/
    │   ├── features/
    │   │   ├── feature-a/
    │   │   │   ├── views/
    │   │   │   ├── components/
    │   │   │   ├── models/
    │   │   │   └── state/
    │   ├── shared/
    │   │   ├── components/
    │   │   ├── models/
    │   │   ├── formatters/
    │   │   └── state/
    │   ├── assets/
    │   └── styles/
    ├── package.json
    └── tsconfig.json
```

### Responsabilidades

| Directorio    | Responsabilidad                                                       |
|---------------|-----------------------------------------------------------------------|
| `bootstrap/`  | Inicialización de los casos de uso mediante Factory.                  |
| `navigation/` | Definición de rutas y navegación interna del microfrontend.           |
| `features/`   | Funcionalidades de presentación independientes y encapsuladas.        |
| `shared/`     | Elementos de presentación reutilizados entre features.                |
| `views/`      | Pantallas o vistas de una funcionalidad.                              |
| `components/` | Componentes visuales locales o compartidos, según su ubicación.       |
| `models/`     | Modelos específicos de presentación.                                  |
| `state/`      | Gestión del estado de presentación local o compartido.                |
| `formatters/` | Formateo de información para su visualización.                        |
| `assets/`     | Recursos estáticos del microfrontend.                                 |
| `styles/`     | Estilos generales del microfrontend.                                  |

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
| packages/factory      | @accounts/factory     |


### Anatomía del nombre

```text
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
| @accounts/factory     | Construcción de casos de uso con sus dependencias.     | Reglas de negocio y presentación.           |
| @accounts/mfe-web     | Presentación y comportamiento específico de Web.       | Lógica de negocio y acceso directo a datos. |
| @accounts/mfe-mobile  | Presentación y comportamiento específico de Mobile.    | Lógica de negocio y acceso directo a datos. |


## Domain Layer

Encapsular el conocimiento, los conceptos y las reglas de negocio de la capacidad, manteniendo su independencia respecto a las tecnologías, plataformas y mecanismos de infraestructura.

El paquete @accounts/domain representa el núcleo del negocio.

### Estructura

```text
packages/
└── domain/
    ├── src/
    │   ├── account/
    │   └── index.ts
    ├── package.json
    ├── tsconfig.json
    └── README.md
```

Cada concepto podrá contener sus propias entidades, Value Objects, contratos, reglas y errores, según sus necesidades.

## Application Layer

Encapsular los casos de uso de la capacidad de negocio, coordinando las operaciones del dominio y estableciendo los contratos necesarios para interactuar con otras capas.

El paquete @accounts/application constituye el principal punto de consumo funcional para los microfrontends Web y Mobile.

### Estructura

```text
packages/
└── application/
    ├── src/
    │   ├── get-accounts/
    │   ├── get-account-detail/
    │   └── index.ts
    ├── package.json
    ├── tsconfig.json
    └── README.md
```

Cada funcionalidad podrá contener sus propios contratos, modelos de entrada y salida y componentes de orquestación, según sus necesidades.

## Data Layer

Encapsular los mecanismos de acceso a datos de la capacidad de negocio, aislando al dominio y a la aplicación de los detalles de infraestructura y de las fuentes de información.

El paquete @accounts/data proporciona las implementaciones concretas necesarias para satisfacer los contratos definidos por las capas internas.

### Estructura

```text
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
```

La capa de datos consumirá la biblioteca transversal de Networking, sin implementar nuevamente sus mecanismos de comunicación.

## Presentation Layer

Definir la organización y las responsabilidades de los microfrontends Web y Mobile, garantizando que la presentación sea independiente de la lógica de negocio compartida.

Cada microfrontend constituye una implementación de presentación específica para su plataforma.

### Estructura

```text
microfrontends/
├── web/
│   ├── src/
│   ├── package.json
│   └── tsconfig.json
└── mobile/
    ├── src/
    ├── package.json
    └── tsconfig.json
```

Los microfrontends consumirán los casos de uso de Application y obtendrán sus instancias a través de Factory. Los microfrontends no tendrán dependencias entre sí.

## Sandbox

El directorio `sandbox/` alojará una shell de prueba para cargar y ejecutar los microfrontends Web y Mobile en un entorno local. Allí se podrá verificar que cada microfrontend se inicialice correctamente y que sus flujos funcionen dentro de la shell.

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
    Factory["@accounts/factory"]
    Networking["Networking Cross"]

    Web --> Application
    Mobile --> Application
    Web --> Factory
    Mobile --> Factory
    Factory --> Application
    Factory --> Data
    Application --> Domain
    Data --> Application
    Data --> Domain
    Data --> Networking

    Web -.-> Data
    Mobile -.-> Data
```

Las flechas continuas representan dependencias permitidas. Las flechas discontinuas representan dependencias restringidas.

| Desde / Hacia | Domain | Application | Data | Factory | Web | Mobile |
|---------------|--------|-------------|------|---------|-----|--------|
| Domain        | —      | ❌          | ❌   | ❌      | ❌  | ❌     |
| Application   | ✅     | —           | ❌   | ❌      | ❌  | ❌     |
| Data          | ✅     | ✅          | —    | ❌      | ❌  | ❌     |
| Factory       | ❌     | ✅          | ✅   | —       | ❌  | ❌     |
| Web           | ⚠️     | ✅          | ⚠️   | ✅      | —   | ❌     |
| Mobile        | ⚠️     | ✅          | ⚠️   | ✅      | ❌  | —      |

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
4. Los microfrontends consumen los casos de uso de Application y obtienen sus instancias a través de Factory, que conecta Application con las implementaciones de Data.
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
| `@accounts/data` | Implementaciones y funciones de creación que utiliza Factory | DTOs, mappers y data sources |
| `@accounts/factory` | Funciones que construyen los casos de uso, como `createAccounts` | Detalles del ensamblaje |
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
7. Data expondrá únicamente los componentes que Factory necesita para
   ensamblar dependencias.
8. La API pública deberá respetar las reglas de dependencia
   establecidas en la etapa 09.

## Factory

El paquete `@accounts/factory` conecta los casos de uso de Application con las implementaciones de Data.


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
  constructor() {}

  // Implementación de findAll()
}
```

Hasta aquí, todo respeta nuestras reglas arquitectónicas.

Pero alguien necesita conectar ambas clases:

```typescript
const repository = new RemoteAccountRepository();
const getAccounts = new GetAccounts(repository);
```

La función `createAccounts` encapsula el ensamblaje.

```typescript
export function createUseCases() {
  const repository = new RemoteAccountRepository();

  return {
    getAccounts: new GetAccounts(repository)
  };
}
```

Web y Mobile usan la factory de la siguiente manera.

```typescript
import { createUseCases } from '@accounts/factory';

const usecases = createUseCases();

usecases.getAccounts.execute();
```

El paquete Factory se ubica en `packages/factory`.

```text
accounts/
├── microfrontends/
│   ├── web/
│   └── mobile/
├── packages/
│   ├── domain/
│   ├── application/
│   ├── data/
│   └── factory/
└── sandbox/
```

## Workspace Configuration

Configurar pnpm Workspaces para gestionar los proyectos del monorepo, sus dependencias internas y sus comandos desde un único lugar.

El archivo pnpm-workspace.yaml ubicado en la raíz define qué directorios contienen los proyectos del workspace.

```yaml
packages:
  - 'microfrontends/*'
  - 'packages/*'
```

Con esta configuración, pnpm reconoce los seis proyectos definidos en `microfrontends/` y `packages/`.

```text
accounts/
├── microfrontends/
│   ├── web/
│   └── mobile/
├── packages/
│   ├── domain/
│   ├── application/
│   ├── data/
│   └── factory/
├── sandbox/
├── package.json
├── pnpm-workspace.yaml
└── pnpm-lock.yaml
```

### Dependencias internas

Los paquetes locales se referencian mediante el protocolo workspace:*.

El archivo `packages/factory/package.json` declara las dependencias de Factory.

```json
{
  "name": "@accounts/factory",
  "private": true,
  "dependencies": {
    "@accounts/application": "workspace:*",
    "@accounts/data": "workspace:*"
  }
}
```

## Ejemplo practico

Vamos a implementar una capacidad de negocio completa que permita registrar y listar cuentas favoritas desde una misma vista, compartiendo toda la funcionalidad entre Angular y React Native.

Reglas de negocio

- El nombre del favorito es obligatorio.
- El número de cuenta debe ser válido.
- No se puede registrar dos veces la misma cuenta.
- Se permite un máximo de 10 favoritos por usuario.

Casos de uso

| Use Case         | Responsabilidad                      |
|------------------|--------------------------------------|
| GetFavorites     | Consultar los favoritos registrados. |
| RegisterFavorite | Validar y registrar un favorito.     |

### Domain @favorites/domain

Scaffolding

```text
domain/
├── src/
│   ├── favorite/
│   │   ├── favorite.ts
│   │   ├── favorite.repository.ts
│   │   ├── favorite.policy.ts
│   │   └── favorite.error.ts
│   └── index.ts
└── package.json
```

`favorite.ts`

```typescript
export class Favorite {
  private constructor(
    public readonly name: string,
    public readonly accountNumber: string
  ) {}

  static create(name: string, accountNumber: string): Favorite {
    name = name.trim();

    if (!name) {
      throw new FavoriteError('NAME_REQUIRED');
    }

    if (!/^\d{10,20}$/.test(accountNumber)) {
      throw new FavoriteError('INVALID_ACCOUNT_NUMBER');
    }

    return new Favorite(name, accountNumber);
  }
}
```

`favorite.policy.ts`

```typescript
import { Favorite } from './favorite';

export class FavoritePolicy {

  static validateRegistration(
    favorite: Favorite,
    existing: readonly Favorite[]
  ): void {

    if (existing.length >= 10) {
      throw new FavoriteError('FAVORITES_LIMIT_EXCEEDED');
    }

    const duplicated = existing.some(
      item => item.accountNumber === favorite.accountNumber
    );

    if (duplicated) {
      throw new FavoriteError('DUPLICATE_FAVORITE');
    }
  }
}
```

`favorite.repository.ts`

```typescript
import type { Favorite } from './favorite';

export interface FavoriteRepository {
  findAll(): Promise<Favorite[]>;
  save(favorite: Favorite): Promise<void>;
}
```

`avorite.error.ts`

```typescript
export type FavoriteErrorCode =
  | 'NAME_REQUIRED'
  | 'INVALID_ACCOUNT_NUMBER'
  | 'DUPLICATE_FAVORITE'
  | 'FAVORITES_LIMIT_EXCEEDED';

export class FavoriteError extends Error {
  constructor(public readonly code: FavoriteErrorCode) {
    super(code);
    this.name = 'FavoriteError';
  }
}
```

`index.ts`

```typescript
export { Favorite } from './favorite/favorite';
export { FavoritePolicy } from './favorite/favorite.policy';
export type { FavoriteRepository } from './favorite/favorite.repository';
```

## Application @favorites/application

```text
application/
├── src/
│   ├── favorites/
│   │   ├── use-cases/
│   │   │   ├── get-favorites.use-case.ts
│   │   │   └── register-favorite.use-case.ts
│   │   └── models/
│   │       ├── favorite-item.ts
│   │       ├── register-favorite.input.ts
│   │       └── register-favorite.result.ts
│   └── index.ts
└── package.json
```

`register-favorite.input.ts`

```typescript
export interface RegisterFavoriteInput {
  name: string;
  accountNumber: string;
}
```

`favorite-item.ts`

```typescript
export interface FavoriteItem {
  name: string;
  accountNumber: string;
}
```

`register-favorite.result.ts`

```typescript
import type { FavoriteErrorCode } from '@favorites/domain';

export type RegisterFavoriteErrorCode = FavoriteErrorCode;

export type RegisterFavoriteResult =
  | { success: true }
  | { success: false; code: RegisterFavoriteErrorCode };
```

`get-favorites.use-case.ts`

```typescript
import type { FavoriteRepository } from '@favorites/domain';
import type { FavoriteItem } from '../models/favorite-item';

export class GetFavorites {

  constructor(
    private readonly repository: FavoriteRepository
  ) {}

  async execute(): Promise<FavoriteItem[]> {
    const favorites = await this.repository.findAll();

    return favorites.map(favorite => ({
      name: favorite.name,
      accountNumber: favorite.accountNumber
    }));
  }
}
```

`register-favorite.use-case.ts`

```typescript
import {
  Favorite,
  FavoritePolicy
} from '@favorites/domain';

import type { FavoriteRepository } from '@favorites/domain';
import type { RegisterFavoriteInput }
  from '../models/register-favorite.input';

export class RegisterFavorite {

  constructor(
    private readonly repository: FavoriteRepository
  ) {}

  async execute(
    input: RegisterFavoriteInput
  ): Promise<RegisterFavoriteResult> {

    try {
      const favorite = Favorite.create(
        input.name,
        input.accountNumber
      );

      const existing = await this.repository.findAll();

      FavoritePolicy.validateRegistration(favorite, existing);

      await this.repository.save(favorite);

      return { success: true };

    } catch (error) {
      if (error instanceof FavoriteError) {
        return {
          success: false,
          code: error.code
        };
      }

      throw error;
    }
  }
}
```

`index.ts`

```typescript
export { GetFavorites } from './favorites/use-cases/get-favorites.use-case';
export { RegisterFavorite } from './favorites/use-cases/register-favorite.use-case';
export type { FavoriteItem } from './favorites/models/favorite-item';
export type { RegisterFavoriteInput } from './favorites/models/register-favorite.input';
```

### data @favorites/data

```text
data/
├── src/
│   ├── favorites/
│   │   ├── repositories/
│   │   │   └── remote-favorite.repository.ts
│   │   ├── dtos/
│   │   │   └── favorite.dto.ts
│   │   └── mappers/
│   │       └── favorite.mapper.ts
│   └── index.ts
└── package.json
```

`favorite.dto.ts`

```typescript
export interface FavoriteDto {
  alias: string;
  account_number: string;
}
```

`favorite.mapper.ts`

```typescript
import { Favorite } from '@favorites/domain';
import type { FavoriteDto } from '../dtos/favorite.dto';

export class FavoriteMapper {
  static toDomain(dto: FavoriteDto): Favorite {
    return Favorite.create(
      dto.alias,
      dto.account_number
    );
  }

  static toDto(favorite: Favorite): FavoriteDto {
    return {
      alias: favorite.name,
      account_number: favorite.accountNumber
    };
  }
}
```

`remote-favorite.repository.ts`

```typescript
import type {
  Favorite,
  FavoriteRepository
} from '@favorites/domain';
import type { HttpClient } from '@networking/core';
import type { FavoriteDto } from '../dtos/favorite.dto';
import { FavoriteMapper } from '../mappers/favorite.mapper';

export class RemoteFavoriteRepository implements FavoriteRepository {
  constructor(
    private readonly http: HttpClient
  ) {}

  async findAll(): Promise<Favorite[]> {
    const response = await this.http.get<FavoriteDto[]>(
      '/favorites'
    );

    return response.map(FavoriteMapper.toDomain);
  }

  async save(favorite: Favorite): Promise<void> {
    await this.http.post<void>(
      '/favorites',
      FavoriteMapper.toDto(favorite)
    );
  }
}
```

### Factory

```text
packages/
└── factory/
    ├── src/
    │   ├── create-favorite-use-cases.ts
    │   └── index.ts
    ├── package.json
    └── tsconfig.json
```

`create-favorite-use-cases.ts`

```typescript
import {
  GetFavorites,
  RegisterFavorite
} from '@favorites/application';
import type { HttpClient } from '@networking/core';
import { RemoteFavoriteRepository } from '@favorites/data';

export function createUseCases(httpClient: HttpClient) {
  const repository = new RemoteFavoriteRepository(httpClient);

  return {
    getFavorites: new GetFavorites(repository),
    registerFavorite: new RegisterFavorite(repository)
  };
}
```

`index.ts`

```typescript
export { createFavorites } from './create-favorite-use-cases';
```

### Presentation

```text
microfrontends/
└── web/
    └── src/
        ├── bootstrap/
        │   ├── networking.ts
        │   ├── favorites.providers.ts
        │   └── index.ts
        ├── navigation/
        └── features/
            └── favorites/
                ├── mappers/
                │   └── favorite-error.mapper.ts
                └── views/
                    ├── favorites.component.ts
                    └── favorites.component.html
```

`bootstrap/networking.ts`

```typescript
import { inject } from '@angular/core';
import { HttpClient as AngularHttpClient } from '@angular/common/http';
import {
  createHttpClient,
  withEngine,
  withBaseUrl,
  withTimeout
} from '@networking/core';
import { AngularEngine } from '@networking/angular';

export function createFavoritesHttpClient() {
  return createHttpClient(
    withEngine(new AngularEngine(inject(AngularHttpClient))),
    withBaseUrl('https://api.example.com'),
    withTimeout(10000)
  );
}
```

`bootstrap/favorites.providers.ts`

```typescript
import { InjectionToken } from '@angular/core';
import { createUseCases } from '@favorites/factory';
import { createFavoritesHttpClient } from './networking';

export const FAVORITES_USE_CASES =
  new InjectionToken<ReturnType<typeof createUseCases>>(
    'FAVORITES_USE_CASES'
  );

export function provideFavorites() {
  return {
    provide: FAVORITES_USE_CASES,
    useFactory: () => {
      const httpClient = createFavoritesHttpClient();

      return createUseCases(httpClient);
    }
  };
}
```

registramos el provider en el inyector correspondiente al microfrontend

```typescript
providers: [
  provideFavorites()
]
```

`favorite-error.mapper.ts`

```typescript
import type {
  RegisterFavoriteErrorCode
} from '@favorites/application';

export const favoriteErrorMessages: Record<
  RegisterFavoriteErrorCode,
  string
> = {
  NAME_REQUIRED: 'Ingresa el nombre del favorito.',
  INVALID_ACCOUNT_NUMBER: 'El número de cuenta no es válido.',
  DUPLICATE_FAVORITE: 'Esta cuenta ya está registrada.',
  FAVORITES_LIMIT_EXCEEDED: 'Puedes registrar hasta 10 favoritos.'
};
```

`favorites.component.ts`

```typescript
import { Component, inject, OnInit, signal } from '@angular/core';
import { FormsModule } from '@angular/forms';

import type { FavoriteItem } from '@favorites/application';

import { FAVORITES_USE_CASES }
  from '../../../bootstrap/favorites.providers';

@Component({
  selector: 'app-favorites',
  standalone: true,
  imports: [FormsModule],
  templateUrl: './favorites.component.html'
})
export class FavoritesComponent implements OnInit {

  private readonly useCases = inject(FAVORITES_USE_CASES);

  readonly favorites = signal<FavoriteItem[]>([]);
  readonly loading = signal(false);
  readonly saving = signal(false);
  readonly error = signal<string | null>(null);

  name = '';
  accountNumber = '';

  ngOnInit(): void {
    void this.loadFavorites();
  }

  async loadFavorites(): Promise<void> {
    this.loading.set(true);
    this.error.set(null);

    try {
      const favorites = await this.useCases.getFavorites.execute();

      this.favorites.set(favorites);
    } catch {
      this.error.set('No se pudieron consultar los favoritos.');
    } finally {
      this.loading.set(false);
    }
  }

  async registerFavorite(): Promise<void> {
    if (this.saving()) return;

    this.saving.set(true);
    this.error.set(null);

    try {
      const result = await this.useCases.registerFavorite.execute({
        name: this.name,
        accountNumber: this.accountNumber
      });

      if (!result.success) {
        this.error.set(favoriteErrorMessages[result.code]);
        return;
      }

      this.name = '';
      this.accountNumber = '';

      await this.loadFavorites();

    } catch {
      this.error.set('No se pudo registrar el favorito.');
    } finally {
      this.saving.set(false);
    }
  }
}
```

`favorites.component.html`

```html
<section>
  <h1>Mis favoritos</h1>

  <form (ngSubmit)="registerFavorite()">

    <label for="name">Nombre</label>
    <input
      id="name"
      name="name"
      [(ngModel)]="name"
      placeholder="Nombre del favorito"
    />

    <label for="accountNumber">Número de cuenta</label>
    <input
      id="accountNumber"
      name="accountNumber"
      [(ngModel)]="accountNumber"
      placeholder="Número de cuenta"
    />

    <button type="submit" [disabled]="saving() || loading()">
      {{ saving() ? 'Registrando...' : 'Registrar favorito' }}
    </button>

  </form>

  @if (error()) {
    <p role="alert">{{ error() }}</p>
  }

  <h2>Favoritos registrados</h2>

  @if (loading()) {
    <p>Cargando favoritos...</p>
  } @else {
    <ul>
      @for (favorite of favorites(); track favorite.accountNumber) {
        <li>
          <strong>{{ favorite.name }}</strong>
          <span>**** {{ favorite.accountNumber.slice(-4) }}</span>
        </li>
      } @empty {
        <li>No tienes favoritos registrados.</li>
      }
    </ul>
  }
</section>
```
