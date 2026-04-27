# General Rules

## Case and Naming
- PascalCase applies to classes, interfaces, and type aliases.
- camelCase applies to variables and functions.

## Imports
- Place external imports before internal ones.
- Separate import blocks with a single blank line.
- Label each block with a comment:
  - `// External imports`
  - `// Internal imports`
- Use type-only imports whenever only types are being imported.

## Typing
- Always declare parameter types and return types on functions explicitly.
- Async controller and service methods must return `Promise` types.
- Store reusable domain unions and aliases under `src/types`.
- Store shared interfaces under `src/interfaces`.

## Project Structure
- Organize code around a feature-based module structure (driven by the class diagram).
- Every feature module must include:
  - module
  - controller
  - service
  - dto
  - entities
- All feature modules must be registered in `AppModule`.

## Bootstrap and Global Config
- The global API prefix must remain `api`.
- CORS must be explicitly configured with a list of allowed IP origins.
- Apply `ValidationPipe` globally using:
  - `whitelist: true`
  - `forbidNonWhitelisted: true`
  - `transform: true`

## Controllers
- Controllers handle only routing and request/response coordination — nothing more.
- Business and domain logic must not live in controllers.
- Rely on standard Nest decorators: `@Controller`, `@Get`, `@Post`, `@Patch`, `@Delete`, `@Param`, `@Body`.
- All business work must be handed off to the corresponding service.
- Method signatures must declare their response types explicitly.
- Protect endpoints by attaching guards at the controller or route level.

## Services
- Business rules and validations belong in the service layer.
- Inject dependencies through the constructor.
- Access TypeORM repositories using `@InjectRepository` inside services.
- Confirm an entity exists before attempting update or remove operations.
- Raise Nest HTTP exceptions when business rules are violated (`NotFoundException`, `ConflictException`, `UnauthorizedException`, `BadRequestException`).
- Extract repeated lookup logic into private helper methods.

## DTOs and Validation
- All input contracts must be defined as class-based DTOs.
- Apply `class-validator` decorators to enforce field-level validation.
- Use `class-transformer`'s `@Type` to handle runtime type conversion (e.g. `Date`, `Number`).
- Derive update DTOs from their create counterpart using `PartialType(createDto)`.

## Entities and Persistence
- Decorate all entities and columns with TypeORM decorators.
- Primary keys must be UUIDs generated via `@PrimaryGeneratedColumn('uuid')`.
- Specify column constraints explicitly (`length`, `unique`, `nullable`, `type`).
- Add `createdAt` and `updatedAt` fields using TypeORM's timestamp decorators.
- Declare relationships explicitly (`ManyToOne`, `OneToMany`, `JoinColumn`) with strict typing.

## Authentication and Authorization
- All auth logic must stay within the `auth` module (controller, service, guard, constants, DTOs).
- Handle JWT functionality through `JwtModule` and `JwtService`.
- Extract Bearer tokens from the `Authorization` header inside guard helpers.
- Store the validated JWT payload on the request's user property within the guard.
- All protected routes must be covered by `AuthGuard`.

## Error Handling
- Use framework-provided exceptions instead of crafting manual error responses.
- Error messages should be descriptive and tied to the domain context.
- Reject invalid or missing entity references immediately rather than allowing execution to continue.