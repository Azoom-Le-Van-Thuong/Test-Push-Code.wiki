# Project Structure and Rules

This document outlines the folder structure of the project, the purpose of each folder and file, and provides sample use-cases and query builders for the `use-cases` and `query-builders` directories. The goal is to ensure clarity, maintainability, and consistency across the codebase.

## Folder Structure and Purpose

### Root Level
- **`cicd`**: Contains configuration files for Continuous Integration and Continuous Deployment (CI/CD) pipelines (e.g., GitHub Actions, Jenkins).
- **`apis`**: Contains ports (interfaces or configurations) for making calls to external projects or services (e.g., API clients, service proxies).
- **`src`**: Main source code directory for the application, organized by modules and shared utilities.
- **`libs`**: Contains reusable libraries or models that can be shared across projects or modules.
- **`templates`**: Stores template files (e.g., HTML, email templates) used for rendering or generating content.

### `src`
The main source code directory, divided into feature-specific modules and shared/common utilities.

#### `src/admin`
Contains logic for admin-related functionality, organized by sub-modules (e.g., `branch`) and API versions.

- **`branch`**: Sub-module for managing branch-related operations.
  - **`types`**: TypeScript type definitions specific to the `branch` module (e.g., `BranchType.ts`).
  - **`interfaces`**: TypeScript interfaces for branch-related entities (e.g., `IBranch.ts`).
  - **`query-builders`**: Utilities for building Prisma query conditions specific to branches.
    - `branch-where.builder.ts`: Builds `where` conditions for branch-related Prisma queries using the Builder Design Pattern.
  - **`use-cases`**: Business logic for branch operations.
    - `get-list-branch-by-admin.usecase.ts`: Retrieves a list of branches for admin.
    - `create-branch.usecase.ts`: Creates a new branch.
  - **`responses`**: Response DTOs for branch-related API endpoints.
    - `get-list-branch-by-admin.response.ts`: Defines the response structure for the `get-list-branch-by-admin` endpoint.
  - **`dtos`**: Data Transfer Objects for request/response validation.
    - `get-list-branch-query-by-admin.dto.ts`: Defines query parameters for the `get-list-branch-by-admin` endpoint.
    - `create-branch-by-admin.dto.ts`: Defines the request body for creating a branch.

- **`admin.controller.ts`**: Controller for the v1 admin API endpoints.
- **`admin.v2.controller.ts`**: Controller for the v2 admin API endpoints (for versioning).

#### `src/parking`
Contains logic for parking-related functionality, organized by sub-modules and use-cases.

- **`types`**: TypeScript type definitions specific to the `parking` module.
- **`interfaces`**: TypeScript interfaces for parking-related entities.
- **`dtos`**: Data Transfer Objects for parking-related request/response validation.
- **`responses`**: Response DTOs for parking-related API endpoints.
- **`use-cases`**: Business logic for parking operations, organized by feature and type.
  - **`create-parking`**: Sub-folder for creating different types of parking.
    - `create-tome-parking.usecase.ts`: Creates a "tome" parking.
    - `create-support-parking.usecase.ts`: Creates a "support" parking.
    - `create-direct-parking.usecase.ts`: Creates a "direct" parking.
    - `create-parking.usecase.ts`: Dispatcher that routes to the appropriate create parking use-case based on type.
  - **`update-parking`**: Sub-folder for updating different types of parking.
    - `update-tome-parking.usecase.ts`: Updates a "tome" parking.
    - `update-support-parking.usecase.ts`: Updates a "support" parking.
    - `update-direct-parking.usecase.ts`: Updates a "direct" parking.
    - `update-parking.service.ts`: Dispatcher that routes to the appropriate update parking use-case based on type.

#### `src/authentication`
Contains logic for authentication-related functionality (e.g., login, token validation).

#### `src/contract`
Contains logic for contract-related functionality, including use-cases, DTOs, and responses.

#### `src/branch`
Contains logic for branch-related functionality outside the admin scope (e.g., public branch operations).

#### `src/shared`
Contains framework-specific configurations and utilities (e.g., for NestJS).

- **`providers`**: Dependency injection providers (e.g., services, repositories).
- **`strategies`**: Authentication strategies (e.g., JWT, OAuth).
- **`guards`**: Authorization guards for protecting routes.
- **`decorators`**: Custom decorators for controllers or services.
- **`interfaces`**: Framework-specific interfaces (e.g., for providers or guards).
- **`types`**: Framework-specific type definitions.
- **`middlewares`**: Global or reusable middleware functions.
- **`global.module.ts`**: Global module configuration for NestJS.
- **`global.pipe.ts`**: Global pipes for request validation or transformation.

#### `src/common`
Contains reusable TypeScript functions and utilities for business logic, independent of the framework.

- **`functions`**: Pure TypeScript functions for common business logic.
  - `date.utils.ts`: Functions for date manipulation (e.g., `formatDate`, `addDays`).
  - `string.utils.ts`: Functions for string manipulation (e.g., `capitalize`, `slugify`).
  - `array.utils.ts`: Functions for array manipulation (e.g., `uniqueBy`).
  - `contract.utils.ts`: Functions for contract-related logic (e.g., `isContractActive`).
  - `company.utils.ts`: Functions for company-related logic (e.g., `formatCompanyId`).
- **`query-builders`**: Utilities for building Prisma query conditions used across modules, using the Builder Design Pattern.
  - `company-where.builder.ts`: Builds `where` conditions for company-related queries.
  - `application-form-where.builder.ts`: Builds `where` conditions for application form queries.
- **`dtos`**: Reusable DTOs for request/response validation.
  - `companyId.dto.ts`: Defines the `companyId` parameter or body.
  - `paginate.dto.ts`: Defines pagination parameters (e.g., `page`, `limit`).
- **`responses`**: Reusable response DTOs.
  - `common.response.ts`: Standardizes API response format (e.g., `{ status, data, message }`).
- **`constants`**: Constant values used across modules.
  - `parking.ts`: Constants related to parking (e.g., parking types).
  - `application-form.ts`: Constants related to application forms (e.g., form statuses).

### `libs`
Contains reusable libraries or models that can be shared across projects.

- **`models`**: Data models or schemas (e.g., for Prisma or other ORMs).
  - `application-form.model.ts`: Defines the application form model (e.g., Prisma schema).

### `templates`
Contains template files for rendering or generating content (e.g., email templates, HTML templates).

---

## Sample Implementations

Below are sample implementations for some use-cases in the `admin` and `parking` modules, as well as query builders in the `query-builders` directories. These examples illustrate how use-cases and query builders interact with other components (e.g., DTOs, responses, common functions).

### `admin/branch/use-cases`

#### `get-list-branch-by-admin.usecase.ts`
**Purpose**: Retrieves a list of branches for an admin, filtered by query parameters (e.g., companyId, status).

**Sample Code**:
```typescript
import { PrismaService } from 'nestjs-prisma';
import { GetListBranchQueryByAdminDto } from '../dtos/get-list-branch-query-by-admin.dto';
import { GetListBranchByAdminResponse } from '../responses/get-list-branch-by-admin.response';
import { BranchWhereBuilder } from '../query-builders/branch-where.builder';
import { PaginateDto } from '../../../common/dtos/paginate.dto';
import { CommonResponse } from '../../../common/responses/common.response';

export class GetListBranchByAdminUseCase {
  constructor(private prisma: PrismaService) {}

  async execute(dto: GetListBranchQueryByAdminDto & PaginateDto): Promise<CommonResponse<GetListBranchByAdminResponse[]>> {
    const where = new BranchWhereBuilder()
      .withCompanyId(dto.companyId)
      .withStatus(dto.status)
      .build();

    const branches = await this.prisma.branch.findMany({
      where,
      take: dto.limit,
      skip: (dto.page - 1) * dto.limit,
    });

    return {
      status: 'success',
      data: branches.map((branch) => new GetListBranchByAdminResponse(branch)),
    };
  }
}
```

#### `create-branch.usecase.ts`
**Purpose**: Creates a new branch for an admin.

**Sample Code**:
```typescript
import { PrismaService } from 'nestjs-prisma';
import { CreateBranchByAdminDto } from '../dtos/create-branch-by-admin.dto';
import { CommonResponse } from '../../../common/responses/common.response';
import { formatCompanyId } from '../../../common/functions/company.utils';

export class CreateBranchUseCase {
  constructor(private prisma: PrismaService) {}

  async execute(dto: CreateBranchByAdminDto): Promise<CommonResponse<{ id: number }>> {
    const formattedCompanyId = formatCompanyId(dto.companyId);

    const branch = await this.prisma.branch.create({
      data: {
        name: dto.name,
        companyId: formattedCompanyId,
        status: 'ACTIVE',
      },
    });

    return {
      status: 'success',
      data: { id: branch.id },
      message: 'Branch created successfully',
    };
  }
}
```

### `parking/use-cases`

#### `create-parking.usecase.ts` (Dispatcher)
**Purpose**: Routes the creation of a parking to the appropriate use-case based on the parking type.

**Sample Code**:
```typescript
import { CreateTomeParkingUseCase } from './create-tome-parking.usecase';
import { CreateSupportParkingUseCase } from './create-support-parking.usecase';
import { CreateDirectParkingUseCase } from './create-direct-parking.usecase';
import { CreateParkingDto } from '../dtos/create-parking.dto';
import { CommonResponse } from '../../../common/responses/common.response';
import { PARKING_TYPES } from '../../../common/constants/parking';

export class CreateParkingUseCase {
  private useCases: Map<string, { execute: (dto: CreateParkingDto) => Promise<CommonResponse<any>> }>;

  constructor(
    private tomeUseCase: CreateTomeParkingUseCase,
    private supportUseCase: CreateSupportParkingUseCase,
    private directUseCase: CreateDirectParkingUseCase,
  ) {
    this.useCases = new Map([
      [PARKING_TYPES.TOME, tomeUseCase],
      [PARKING_TYPES.SUPPORT, supportUseCase],
      [PARKING_TYPES.DIRECT, directUseCase],
    ]);
  }

  async execute(dto: CreateParkingDto): Promise<CommonResponse<any>> {
    const useCase = this.useCases.get(dto.type);
    if (!useCase) {
      throw new Error(`Invalid parking type: ${dto.type}`);
    }
    return useCase.execute(dto);
  }
}
```

#### `create-tome-parking.usecase.ts`
**Purpose**: Creates a "tome" parking with specific logic.

**Sample Code**:
```typescript
import { PrismaService } from 'nestjs-prisma';
import { CreateParkingDto } from '../dtos/create-parking.dto';
import { CommonResponse } from '../../../common/responses/common.response';

export class CreateTomeParkingUseCase {
  constructor(private prisma: PrismaService) {}

  async execute(dto: CreateParkingDto): Promise<CommonResponse<{ id: number }>> {
    const parking = await this.prisma.parking.create({
      data: {
        type: 'TOME',
        location: dto.location,
        capacity: dto.capacity,
        companyId: dto.companyId,
      },
    });

    return {
      status: 'success',
      data: { id: parking.id },
      message: 'Tome parking created successfully',
    };
  }
}
```

#### `update-parking.service.ts` (Dispatcher)
**Purpose**: Routes the update of a parking to the appropriate use-case based on the parking type.

**Sample Code**:
```typescript
import { UpdateTomeParkingUseCase } from './update-tome-parking.usecase';
import { UpdateSupportParkingUseCase } from './update-support-parking.usecase';
import { UpdateDirectParkingUseCase } from './update-direct-parking.usecase';
import { UpdateParkingDto } from '../dtos/update-parking.dto';
import { CommonResponse } from '../../../common/responses/common.response';
import { PARKING_TYPES } from '../../../common/constants/parking';

export class UpdateParkingService {
  private useCases: Map<string, { execute: (dto: UpdateParkingDto) => Promise<CommonResponse<any>> }>;

  constructor(
    private tomeUseCase: UpdateTomeParkingUseCase,
    private supportUseCase: UpdateSupportParkingUseCase,
    private directUseCase: UpdateDirectParkingUseCase,
  ) {
    this.useCases = new Map([
      [PARKING_TYPES.TOME, tomeUseCase],
      [PARKING_TYPES.SUPPORT, supportUseCase],
      [PARKING_TYPES.DIRECT, directUseCase],
    ]);
  }

  async execute(dto: UpdateParkingDto): Promise<CommonResponse<any>> {
    const useCase = this.useCases.get(dto.type);
    if (!useCase) {
      throw new Error(`Invalid parking type: ${dto.type}`);
    }
    return useCase.execute(dto);
  }
}
```

#### `update-tome-parking.usecase.ts`
**Purpose**: Updates a "tome" parking with specific logic.

**Sample Code**:
```typescript
import { PrismaService } from 'nestjs-prisma';
import { UpdateParkingDto } from '../dtos/update-parking.dto';
import { CommonResponse } from '../../../common/responses/common.response';

export class UpdateTomeParkingUseCase {
  constructor(private prisma: PrismaService) {}

  async execute(dto: UpdateParkingDto): Promise<CommonResponse<{ id: number }>> {
    const parking = await this.prisma.parking.update({
      where: { id: dto.id },
      data: {
        location: dto.location,
        capacity: dto.capacity,
      },
    });

    return {
      status: 'success',
      data: { id: parking.id },
      message: 'Tome parking updated successfully',
    };
  }
}
```

### `query-builders`

#### `admin/branch/query-builders/branch-where.builder.ts`
**Purpose**: Builds Prisma `where` conditions for branch-related queries using the Builder Design Pattern, allowing flexible and chainable condition construction.

**Sample Code**:
```typescript
import { Prisma } from '@prisma/client';

export class BranchWhereBuilder {
  private where: Prisma.BranchWhereInput = {};

  withCompanyId(companyId?: string): this {
    if (companyId) {
      this.where.companyId = { equals: companyId };
    }
    return this;
  }

  withStatus(status?: string): this {
    if (status) {
      this.where.status = { equals: status };
    }
    return this;
  }

  build(): Prisma.BranchWhereInput {
    return this.where;
  }
}
```

**Usage Example**:
```typescript
const where = new BranchWhereBuilder()
  .withCompanyId('COMP123')
  .withStatus('ACTIVE')
  .build();
```

#### `common/query-builders/company-where.builder.ts`
**Purpose**: Builds Prisma `where` conditions for company-related queries using the Builder Design Pattern, reusable across modules.

**Sample Code**:
```typescript
import { Prisma } from '@prisma/client';

export class CompanyWhereBuilder {
  private where: Prisma.CompanyWhereInput = {};

  withCompanyId(companyId?: string): this {
    if (companyId) {
      this.where.id = { equals: companyId };
    }
    return this;
  }

  withName(name?: string): this {
    if (name) {
      this.where.name = { contains: name, mode: 'insensitive' };
    }
    return this;
  }

  build(): Prisma.CompanyWhereInput {
    return this.where;
  }
}
```

**Usage Example**:
```typescript
const where = new CompanyWhereBuilder()
  .withCompanyId('COMP123')
  .withName('Example Corp')
  .build();
```

#### `common/query-builders/application-form-where.builder.ts`
**Purpose**: Builds Prisma `where` conditions for application form queries using the Builder Design Pattern, reusable across modules.

**Sample Code**:
```typescript
import { Prisma } from '@prisma/client';
import { APPLICATION_FORM_STATUSES } from '../../constants/application-form';

export class ApplicationFormWhereBuilder {
  private where: Prisma.ApplicationFormWhereInput = {};

  withStatus(status?: string): this {
    if (status && Object.values(APPLICATION_FORM_STATUSES).includes(status)) {
      this.where.status = { equals: status };
    }
    return this;
  }

  withSubmittedAfter(submittedAfter?: Date): this {
    if (submittedAfter) {
      this.where.submittedAt = { gte: submittedAfter };
    }
    return this;
  }

  build(): Prisma.ApplicationFormWhereInput {
    return this.where;
  }
}
```

**Usage Example**:
```typescript
const where = new ApplicationFormWhereBuilder()
  .withStatus(APPLICATION_FORM_STATUSES.SUBMITTED)
  .withSubmittedAfter(new Date('2025-01-01'))
  .build();
```

---

## Guidelines
1. **Use `shared` for framework-specific configurations** (e.g., NestJS providers, guards, middlewares).
2. **Use `common` for pure TypeScript business logic** (e.g., functions, DTOs, query-builders).
3. **Place module-specific logic in the respective module** (e.g., `admin/branch`, `parking`).
4. **Use dispatchers in use-cases for complex modules** (e.g., `create-parking.usecase.ts` to route to specific parking types).
5. **Follow API versioning** by organizing controllers and related files under `v1`, `v2`, etc., when applicable.
6. **Document specific utilities** in `README.md` files within sub-folders (e.g., `common/functions/README.md`).
7. **Use query-builders with the Builder Design Pattern** for flexible and reusable Prisma query conditions to avoid duplicating `where` logic across modules.