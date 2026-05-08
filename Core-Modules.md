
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
