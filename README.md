# Java E-Commerce Cart & Pricing System

An object-oriented Java implementation of an e-commerce catalog, shopping cart, and pluggable discount strategy engine.

## Key Features

- Product catalog management (Product, ProductCatalog)
- Shopping cart operations (CartItem, ShoppingCart)
- Extensible pricing strategies (DiscountStrategy, DefaultPricingStrategy, BogoDiscountStrategy, BulkDiscountStrategy, PricingService)

## Project Structure

```text
E-commerce/
├── App.java
├── Test.java
└── Lib/
    ├── BogoDiscountStrategy.java
    ├── BulkDiscountStrategy.java
    ├── CartItem.java
    ├── DefaultPricingStrategy.java
    ├── DiscountStrategy.java
    ├── PricingService.java
    ├── Product.java
    ├── ProductCatalog.java
    └── ShoppingCart.java
```

## How to Run

```bash
javac App.java Test.java Lib/*.java
java App
```