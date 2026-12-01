# Spec: Лаба 1 — ER-модель доставки їжі

## Намір

Ця модель описує структуру системи доставки їжі, яка об'єднує клієнтів, ресторани, кур'єрів та замовлення на одній платформі. Мета - визначити основні сутності, їхні атрибути та зв'язки між ними, щоб забезпечити зручне зберігання й обробку інформації про клієнтів, адреси, меню, замовлення та платежі.

## Сутності та атрибути

- **Клієнт (Customer):** FirstName, LastName, Phone, Email.
- **Адреса (Address):** AddressDetails.
- **Ресторан (Restaurant):** Name, CuisineType, Address, Phone.
- **Категорія (Category):** Name.
- **Страва (Dish):** Name, Description, Price, IsAvailable, ImageURL.
- **Кур'єр (Courier):** FirstName, LastName, Phone, VehicleType.
- **Замовлення (Order):** OrderDateTime, Status, TotalAmount.
- **Позиція замовлення (OrderItem):** Quantity, UnitPrice.
- **Платіж (Payment):** Amount, PaymentMethod, PaymentStatus, PaymentDate.