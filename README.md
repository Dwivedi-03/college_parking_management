# College Parking Management System ERD

## Overview

This database schema models a **college-level parking management system** designed to manage:

- Vehicles and their categories
- Parking zones, spots, and spot categories
- Parking sessions, tickets, and payments
- Users with subscription-based and normal accounts
- Subscription plans and benefits
- Event management integration

The schema demonstrates **real-world relational database design**, including normalization, foreign key relationships, and modular design for scalability.

---

## Tables

### Vehicle & Parking

- **VEHICLE_CATEGORY**: Defines types of vehicles and base parking rates.
- **VEHICLE**: Stores vehicle information and links to vehicle categories.
- **PARKING_ZONE**: Defines parking areas (indoor, outdoor, basement, VIP) with total spots.
- **SPOT_CATEGORY**: Categorizes spots (VIP, Staff, EV, General) and indicates reserved or charging facilities.
- **PARKING_SPOT**: Tracks each spot, availability, category, and allowed vehicle type.
- **PARKING_TICKET**: Tracks issued tickets, QR/barcode, and status.
- **PARKING_SESSION**: Tracks vehicle sessions in parking, linked to users, tickets, and spots.
- **SPOT_AVAILABILITY_LOG**: Logs spot occupancy changes with timestamps and reasons.

### Users & Subscriptions

- **USER**: Stores user details and type (NORMAL/SUBSCRIBER).
- **SUBSCRIPTION**: Defines subscription plans with duration, price, and active status.
- **SUBSCRIPTION_BENEFIT**: Stores perks for each subscription (e.g., VIP access, discounted rates).
- **USER_SUBSCRIPTION**: Tracks which user has which subscription, including start and end dates.
- **SUBSCRIPTION_PAYMENT**: Stores payments for subscriptions with method and status.

### Payments

- **PAYMENT**: Stores payment details for parking sessions, including discounts, method, and status.

### Events

- **EVENT_DETAILS**: Stores event information (name, dates, venue, status).
- **SESSION_EVENT**: Links parking sessions to events attended by users.

---

## ER Diagram

![ER Diagram](./erd.png)


---

## Key Features

1. **Supports normal and subscriber users**  
   Subscribers get access to additional benefits, discounts, or priority parking.

2. **Modular benefit system**  
   Multiple perks can be linked to any subscription plan using **SUBSCRIPTION_BENEFIT**.

3. **Payment tracking**  
   Separate tables for parking payments and subscription payments ensure clear financial management.

4. **Event integration**  
   User's parking sessions can be linked to events for better management during conventions or college events.

5. **Scalable and normalized design**  
   Tables are normalized to avoid redundancy, making it easier to expand for future features like loyalty programs or additional benefits.

---

## Relationships Overview

- Each **VEHICLE** belongs to a **VEHICLE_CATEGORY**.
- Each **PARKING_SPOT** belongs to a **SPOT_CATEGORY** and **PARKING_ZONE**.
- Each **PARKING_SESSION** links **USER**, **VEHICLE**, **PARKING_SPOT**, **ACCESS_CATEGORY**, and **PARKING_TICKET**.
- Users may have multiple subscriptions through **USER_SUBSCRIPTION**.
- **SUBSCRIPTION_BENEFIT** defines what perks each subscription includes.
- Payments are tracked separately for sessions (**PAYMENT**) and subscriptions (**SUBSCRIPTION_PAYMENT**).
- **SESSION_EVENT** links parking sessions to events in **EVENT_DETAILS**.

---

## Notes

- **Enums** are used for categorical fields like user type, spot type, ticket status, payment methods, and event status.
- **Foreign key references** ensure relational integrity.
- This schema can be implemented in SQL-based relational databases like MySQL, PostgreSQL, or SQL Server.
- Easily extendable for real-world features like loyalty points, promotions, or advanced reporting.