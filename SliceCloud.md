# SliceCloud – Project Wiki & Technical Documentation

## 1. Project Overview

### What is SliceCloud?

SliceCloud is a modern restaurant management system developed using ASP.NET Core MVC. The application is designed for restaurant operations including:

- User and role management
- Menu management
- Order processing
- Dine-in table management
- Tax and fee management
- Customer management
- Kitchen workflow handling
- Authentication and authorization
- Real-time restaurant operations

The system follows a layered architecture using:

- ASP.NET Core MVC
- Entity Framework Core
- Repository Pattern
- Service Layer Pattern
- SQL Database
- JWT Authentication
- Dependency Injection

---

# 2. Solution Architecture

The solution is divided into multiple projects:

```text
SliceCloud.sln
│
├── SliceCloud.Web
├── SliceCloud.Service
└── SliceCloud.Repository
```

## Architecture Layers

### 1. Presentation Layer – `SliceCloud.Web`
Responsible for:

- Controllers
- Views
- Request handling
- MVC routing
- Authentication cookies/session handling
- Dependency injection setup

Key folders:

```text
Controllers/
Views/
Helpers/
wwwroot/
```

---

### 2. Business Logic Layer – `SliceCloud.Service`
Responsible for:

- Business rules
- Validation
- Authentication logic
- JWT token generation
- Service orchestration
- Utility functions

Key folders:

```text
Interfaces/
Implementations/
Utils/
Attributes/
```

---

### 3. Data Access Layer – `SliceCloud.Repository`
Responsible for:

- Database entities
- Repository pattern
- Database operations
- View models
- Constants
- Enums

Key folders:

```text
Models/
Interfaces/
Implementations/
ViewModels/
Constants/
Enums/
```

---

# 3. Technology Stack

| Category | Technology |
|---|---|
| Backend Framework | ASP.NET Core MVC |
| ORM | Entity Framework Core |
| Language | C# |
| Database | SQL Server / Relational Database |
| Authentication | JWT + Session/Cookie |
| Architecture | Layered Architecture |
| Design Pattern | Repository Pattern |
| Dependency Injection | Built-in ASP.NET Core DI |
| Frontend | Razor Views |
| CI/CD | GitHub Actions |

---

# 4. Core Modules

## Authentication Module

Handles:

- User login
- Password reset
- JWT token generation
- Session management
- Role-based access

### Main Files

```text
AuthController.cs
AuthService.cs
JwtService.cs
CookieUtils.cs
SessionUtils.cs
PasswordUtils.cs
```

### Features

- Secure authentication
- Password hashing
- Token generation
- Forgot password support
- User session tracking

---

## User Management Module

Handles:

- User creation
- User updates
- Role assignment
- Permission management
- User status management

### Main Files

```text
UsersController.cs
UsersService.cs
UsersRepository.cs
```

### Related Models

```text
User.cs
Role.cs
Permission.cs
UsersLogin.cs
```

---

## Menu Management Module

Handles:

- Categories
- Items
- Modifier groups
- Modifiers
- Units
- Item-tax mapping

### Main Controllers

```text
MenuController.cs
```

### Services

```text
CategoryService.cs
ItemService.cs
ModifierService.cs
ModifierGroupService.cs
UnitService.cs
```

### Related Entities

```text
Category.cs
Item.cs
Modifier.cs
ModifierGroup.cs
Unit.cs
```

---

## Order Management Module

Handles:

- Order placement
- Invoice generation
- Order tax calculation
- Ordered item tracking
- Table-order mapping
- Customer order history

### Main Files

```text
OrdersController.cs
OrderService.cs
OrderRepository.cs
```

### Related Models

```text
Order.cs
OrderedItem.cs
OrderTaxMapping.cs
Invoice.cs
```

### Features

- Real-time order tracking
- Tax calculations
- Invoice generation
- Customer order history

---

## Table & Section Management

Handles:

- Restaurant sections
- Table allocation
- Waiting tokens
- Table status tracking

### Main Files

```text
TableAndSectionController.cs
SectionService.cs
TableService.cs
```

### Related Models

```text
Table.cs
Section.cs
WaitingToken.cs
WaitingTableMapping.cs
```

---

## Tax & Fees Module

Handles:

- Restaurant taxes
- Fee configuration
- Item specific taxes
- Tax calculations

### Main Files

```text
TaxesAndFeesController.cs
TaxesFeesService.cs
```

### Related Models

```text
Taxis.cs
OrderTaxMapping.cs
```

---

## Customer Module

Handles:

- Customer records
- Customer order history
- Customer reviews

### Main Files

```text
CustomersController.cs
CustomerService.cs
```

### Related Models

```text
Customer.cs
CustomerReview.cs
```

---

# 5. Folder Structure

## SliceCloud.Web

```text
SliceCloud.Web/
│
├── Controllers/
├── Helpers/
├── Views/
├── wwwroot/
├── Program.cs
└── DependencyInjection.cs
```

---

## SliceCloud.Service

```text
SliceCloud.Service/
│
├── Interfaces/
├── Implementations/
├── Attributes/
├── Utils/
└── SliceCloud.Service.csproj
```

---

## SliceCloud.Repository

```text
SliceCloud.Repository/
│
├── Models/
├── Interfaces/
├── Implementations/
├── ViewModels/
├── Constants/
├── Enums/
└── SliceCloud.Repository.csproj
```

---

# 6. Repository Pattern Implementation

The project follows the Repository Pattern.

## Structure

```text
Controller
   ↓
Service
   ↓
Repository
   ↓
Database
```

### Example Flow

```text
UsersController
   → UsersService
      → UsersRepository
         → Database
```

Benefits:

- Separation of concerns
- Easier testing
- Maintainable code
- Scalable architecture
- Clean business logic

---

# 7. Dependency Injection

Dependency injection is configured centrally.

Main file:

```text
DependencyInjection.cs
```

Purpose:

- Register services
- Register repositories
- Configure scoped dependencies
- Simplify object creation

---

# 8. Database Design

## Main Entities

| Entity | Purpose |
|---|---|
| User | Application users |
| Role | Role management |
| Permission | Authorization |
| Category | Menu categories |
| Item | Restaurant menu items |
| Modifier | Extra item modifiers |
| ModifierGroup | Modifier grouping |
| Order | Customer orders |
| OrderedItem | Items inside orders |
| Customer | Customer information |
| Table | Restaurant tables |
| Section | Restaurant sections |
| Taxes | Tax configuration |

---

# 9. Authentication & Authorization

## Authentication Flow

```text
User Login
   ↓
Validate Credentials
   ↓
Generate JWT Token
   ↓
Store Session/Cookie
   ↓
Authorize Requests
```

---

## Authorization

Custom authorization attributes are used.

Main file:

```text
CustomAuthorize.cs
```

Purpose:

- Restrict routes
- Validate permissions
- Role-based access control

---

# 10. Enums Used

## Available Enums

```text
ItemType
ModifierType
OrderStatus
TableStatus
UserRoles
UserStatus
```

Purpose:

- Improve type safety
- Avoid magic strings
- Standardize values

---

# 11. Constants Management

Constants are centralized.

Examples:

```text
CustomerConstants
EmailConstants
ErrorConstants
PermissionConstants
RolesConstants
SuccessConstants
```

Benefits:

- Easy maintenance
- Reusable values
- Consistent application behavior

---

# 12. Utility Components

## Utilities Included

### CookieUtils
Handles browser cookie operations.

### SessionUtils
Handles user session operations.

### PasswordUtils
Handles password hashing and verification.

### ToastExtensions
Handles UI toast notifications.

---

# 13. CI/CD Pipeline

GitHub Actions workflow exists.

Location:

```text
.github/workflows/dotnet-ci.yml
```

Possible pipeline tasks:

- Build verification
- Restore packages
- Run tests
- Validate pull requests

---

# 14. Setup Guide

## Prerequisites

Install:

- .NET SDK
- Visual Studio 2022 or VS Code
- SQL Server
- Git

---

## Clone Repository

```bash
git clone <repository-url>
```

---

## Restore Packages

```bash
dotnet restore
```

---

## Build Solution

```bash
dotnet build
```

---

## Run Application

```bash
dotnet run --project SliceCloud.Web
```

---

# 15. Application Workflow

## Restaurant Operation Flow

```text
Admin Login
   ↓
Manage Menu
   ↓
Customer Places Order
   ↓
Assign Table
   ↓
Kitchen Processes Order
   ↓
Generate Invoice
   ↓
Complete Payment
```

---

# 16. Security Features

Implemented security features include:

- JWT authentication
- Password hashing
- Session management
- Custom authorization
- Role-based access control
- Permission management

---

# 17. Scalability Advantages

The architecture supports scalability because:

- Layers are separated
- Business logic is isolated
- Repositories abstract database logic
- Dependency injection reduces coupling
- Services are modular

---

# 18. Recommended Future Improvements

## Suggested Enhancements

### Technical

- Add unit tests
- Add integration tests
- Add Docker support
- Add Redis caching
- Add SignalR for live updates
- Add logging with Serilog
- Add API versioning
- Add Swagger documentation

---

### Business Features

- Online ordering
- QR-based ordering
- Kitchen display system
- Real-time analytics
- Mobile application
- Multi-branch management
- Payment gateway integration

---

# 19. Potential API Expansion

Future architecture can expose:

```text
REST APIs
Mobile APIs
Admin APIs
Analytics APIs
```

---

# 20. Development Best Practices Used

The project follows:

- SOLID principles
- Repository pattern
- Service layer pattern
- Dependency injection
- Layered architecture
- Reusable components
- Centralized constants
- Strong typing with enums

---

# 21. Important Controllers

| Controller | Purpose |
|---|---|
| AuthController | Authentication |
| DashboardController | Dashboard operations |
| UsersController | User management |
| CustomersController | Customer management |
| OrdersController | Order handling |
| MenuController | Menu management |
| TaxesAndFeesController | Tax configuration |
| TableAndSectionController | Table operations |
| MyProfileController | User profile |
| RoleAndPermissionController | Role management |

---

# 22. Important Services

| Service | Purpose |
|---|---|
| AuthService | Authentication logic |
| UsersService | User operations |
| OrderService | Order processing |
| ItemService | Menu items |
| CustomerService | Customer operations |
| TaxesFeesService | Tax calculations |
| RolesService | Role management |
| PermissionService | Permission handling |

---

# 23. Project Strengths

Key strengths of the project:

- Clean architecture
- Good separation of concerns
- Enterprise-style layering
- Reusable services
- Modular structure
- Scalable design
- Centralized constants and enums
- Secure authentication approach

---

# 24. Conclusion

SliceCloud is a well-structured restaurant management solution built using modern ASP.NET Core architectural practices. The application demonstrates enterprise-level separation of concerns with repositories, services, controllers, and utility layers.

The project is suitable for:

- Restaurant management systems
- Dine-in operations
- POS systems
- Multi-user business applications
- Enterprise ASP.NET Core learning

Its architecture allows future expansion into APIs, mobile applications, cloud deployment, analytics systems, and multi-branch restaurant ecosystems.

