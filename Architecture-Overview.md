# Architecture Overview
## High-level design
OceanView Resort Reservation System is a layered Java web application built on the Servlet/JSP model:

Presentation layer

JSP views under src/main/webapp/ (including admin and reservationist dashboards).
Servlets/controllers in com.oceanview.resort.controller handling HTTP requests and responses.
Service layer

Business logic in com.oceanview.resort.service and com.oceanview.resort.service.impl.
Coordinates validation, domain rules, and interaction between controllers and data access.
Data access & persistence

DAOs and repositories in com.oceanview.resort.dao and com.oceanview.resort.repository.
Database access via MySQL configured in db.properties and DatabaseConnection/HikariCP.
Domain & DTO layer

Domain entities in com.oceanview.resort.model (e.g., Room, RoomType, Guest, Reservation, Bill, User).
DTOs in com.oceanview.resort.dto to decouple web forms/views from domain objects.
Mappers (e.g., RoomMapper, RoomTypeMapper, UserMapper, DiscountMapper) to translate between domain and DTOs.
Cross-cutting patterns

Strategy Pattern in com.oceanview.resort.strategy for discount calculation and related policies.
Observer Pattern in com.oceanview.resort.observer for reservation events and statistics updates.
Messaging in com.oceanview.resort.messaging using Apache Kafka for email notifications.
Utilities in com.oceanview.resort.util (e.g., HTML/XSS utilities).
Request flow
A user (admin/reservationist/guest) sends an HTTP request (e.g., create reservation, update room).
A servlet/controller in controller/:
Parses request parameters and session data.
Performs basic validation and authorization checks.
Delegates to the appropriate service.
The service layer:
Applies business rules and validations.
Uses DAOs/repositories to read/write data.
Triggers strategy/observer logic where appropriate (e.g., discounts, notifications).
The result is mapped into DTOs and forwarded to a JSP view for rendering, or a redirect is issued.
Key components
Controllers

Handle endpoints for rooms, room types, guests, reservations, billing, discounts, reports, and dashboards.
Services

Encapsulate business rules: reservation workflows, billing calculations, discount application, reporting, and configuration.
Patterns

Strategy: allows multiple discount algorithms (e.g., promotions, guest type, seasonal pricing) to be plugged in.
Observer: decouples reservation events from side effects such as statistics aggregation and email notifications.
Data model (overview)
The core entities include:

User – system users (admin, reservationist, etc.).
RoomType – configuration of room categories, base rate, occupancy.
Room – individual rooms belonging to a room type, with status.
Guest – guests staying at the resort.
Reservation – booking details (guest, room, dates, status, pricing).
Bill – financial records associated with reservations.
Discount – discount rules and strategies.
Refer to the database schema and entity classes for exact fields and relationships.