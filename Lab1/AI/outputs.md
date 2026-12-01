# ER-модель: доставка їжі V1 from AI

```mermaid
erDiagram
    Customer ||--o{ Address : has
    Customer ||--o{ Order : places
    Address ||--o{ Order : "delivery to"
    Restaurant ||--o{ Order : receives
    Restaurant ||--o{ Category : has
    Category ||--o{ Dish : contains
    Courier |o--o{ Order : delivers
    Order ||--|{ OrderItem : contains
    Dish ||--o{ OrderItem : "appears in"
    Order ||--|| Payment : "paid by"

    Customer {
        string FirstName
        string LastName
        string Phone
        string Email
    }
    Address {
        string AddressDetails
    }
    Restaurant {
        string Name
        string CuisineType
        string Address
        string Phone
    }
    Category {
        string Name
    }
    Dish {
        string Name
        string Description
        decimal Price
        boolean IsAvailable
        string ImageURL
    }
    Courier {
        string FirstName
        string LastName
        string Phone
        string VehicleType
    }
    Order {
        datetime OrderDateTime
        string Status
        decimal TotalAmount
    }
    OrderItem {
        int Quantity
        decimal UnitPrice
    }
    Payment {
        decimal Amount
        string PaymentMethod
        string PaymentStatus
        datetime PaymentDate
    }
```