# Class Diagram

This page documents the **UML class diagram** for the OceanView Resort Reservation System. The diagram describes the main domain classes, their attributes and methods, and how they relate to each other.

## Diagram overview

![Class Diagram](src/main/webapp/assets/Class Diagram.jpg)

![Class Diagram](https://github.com/user-attachments/assets/c5f08f67-1887-40e8-817a-e1ce83355436)


---

## Relationship types (UML)

| Symbol / line           | Meaning |
|-------------------------|--------|
| Solid line with arrow   | Association (e.g. Reservation → Room) |
| Hollow triangle arrow   | Generalization / inheritance (subclass → superclass) |
| Hollow diamond         | Aggregation (whole–part, shared lifecycle) |
| Solid diamond          | Composition (whole–part, strong ownership) |
| Dashed line with arrow | Dependency (uses / depends on) |
| Multiplicities (1, *, 0..1, 1..*) | How many instances link (e.g. 1 Room, * Reservations) |

---

## Major entities and structure

### 1. User management (top-left)

- **User** (superclass)  
  Represents any system user. In the diagram it has subclasses:
  - **Admin** – administrative users
  - **Customer** – guests or customers (in the diagram; see *Mapping to implementation* below)
  - **Staff** – reservationists or other staff  

  Typical attributes: user identifier, name, email, phone (or similar).  
  In the **implementation**, the system uses a single `User` entity with a **UserRole** enum (`ADMIN`, `RESERVATIONIST`) instead of separate Admin/Customer/Staff subclasses. Guest/customer data is held in the **Guest** entity.

- **Customer** (in diagram)  
  Attributes often include: `customerID`, `firstName`, `lastName`, `email`, `phone`.  
  Linked to **Reservation** and **Payment** (e.g. one customer, many reservations/payments).

---

### 2. Room and availability (top / centre)

- **Room**  
  - Attributes: `roomID`, `roomNumber`, `roomType`, `pricePerNight` (or rate), `availability`/status, `maxOccupancy` (or from RoomType), plus optional description.  
  - Associations: belongs to a **RoomType**; may be linked to **Amenity** (e.g. pool, wifi) and **Availability** (dates and status).

- **RoomType**  
  - Categories such as Standard, Deluxe, Suite.  
  - Attributes: type name, base rate, occupancy, possibly amenities.  
  - **Implementation**: `RoomType` has `typeName`, `description`, `ratePerNight`, `maxOccupancy`, `amenities`, `active`.

- **Amenity** (if present in diagram)  
  - Represents room or resort amenities (e.g. pool, wifi). May be many-to-many with Room or embedded in RoomType.

- **Availability** (if present)  
  - Tracks which rooms are available for which dates and status.

---

### 3. Reservation and booking (centre / right)

- **Reservation**  
  - Attributes: `reservationID` / `reservationNo`, `checkInDate`, `checkOutDate`, `numGuests` (or derived), `totalPrice` (or on Bill), `status`.  
  - Associations: one **Customer**/Guest, one **Room**; often one or more **Payment**/Bill.  
  - Methods (conceptually): e.g. `bookRoom()`, date validation, night calculation.

- **Booking / BookingDetail** (if present)  
  - May represent line items or sub-bookings within a reservation.

**Implementation**: `Reservation` has `id`, `reservationNo`, `guest`, `room`, `checkInDate`, `checkOutDate`, `status`, `createdBy`, `createdAt`; it has `calculateNights()` and `validateDates()`.

---

### 4. Payment / billing (upper centre)

- **Payment** (in diagram)  
  - Attributes: `paymentID`, `amount`, `paymentDate`, `paymentMethod`.  
  - Linked to **Customer** and **Reservation**.

- **Bill** (in implementation)  
  - The system uses **Bill** as the main financial record for a reservation: `billNo`, `reservation`, `numberOfNights`, `roomRate`, `totalAmount`, `discountAmount`, `taxAmount`, `netAmount`, `generatedBy`, `generatedAt`.  
  - So “Payment” in the diagram corresponds conceptually to billing and payment data represented by **Bill** and related logic.

---

### 5. Reviews and feedback (bottom-left, if in diagram)

- **Review**  
  - Attributes: `reviewID`, `rating`, `comment`, `reviewDate`.  
  - Associations: **Customer** and **Room** (customers review rooms).  
  - Not present in the current implementation; can be added in a future phase.

---

### 6. Offers and discounts (bottom / centre)

- **Discount**  
  - Attributes: discount identifier, type, percentage or amount, description, validity, etc.  
  - May link to **SpecialOffer** or promotion rules.  
  - **Implementation**: `Discount` has `name`, `discountType`, `guestType`, `percent`, `description`, `active`, timestamps.

- **SpecialOffer** (if in diagram)  
  - Represents promotions or time-limited offers; may be used by discount logic.

---

## Summary of core relationships

| From       | To           | Relationship / multiplicity (conceptual) |
|-----------|--------------|------------------------------------------|
| User      | Admin, Customer, Staff | Generalization (subclasses) |
| Customer  | Reservation  | 1 : * (one customer, many reservations) |
| Customer  | Payment      | 1 : * |
| Reservation | Room       | * : 1 (many reservations, one room) |
| Reservation | Payment/Bill | 1 : * or 1 : 1 |
| Room      | RoomType     | * : 1 (many rooms, one type) |
| Room      | Amenity      | * : * (if modelled) |
| Room      | Availability | 1 : * (if modelled) |
| Discount  | Reservation / Bill | Applied to reservations/bills via strategy logic |

---

## Mapping to implementation

The codebase lives under `com.oceanview.resort.model` and related packages:

| Diagram concept   | Implementation |
|-------------------|----------------|
| User + Admin/Staff/Customer | **User** + **UserRole** enum (ADMIN, RESERVATIONIST); customer data in **Guest** |
| Customer          | **Guest** (firstName, lastName, email, phone, address, idType, idNumber, nationality, guestType) |
| Room              | **Room** (roomNumber, roomType, floor, status, description, fullAccess) |
| RoomType          | **RoomType** (typeName, description, ratePerNight, maxOccupancy, amenities, active) |
| Reservation       | **Reservation** (reservationNo, guest, room, checkInDate, checkOutDate, status, createdBy, createdAt) |
| Payment           | **Bill** (billNo, reservation, amounts, generatedBy, generatedAt) |
| Discount          | **Discount** (name, discountType, guestType, percent, description, active) |
| Review, Amenity, Availability, SpecialOffer | Not yet implemented; diagram may show planned or conceptual entities |

For exact fields and methods, see the Java classes in `src/main/java/com/oceanview/resort/model/` and the **Architecture** wiki for the layered design (controllers, services, DAOs, strategy/observer patterns).

---

## See also

- **Architecture Overview** – `Wiki_Architecture.md` – layers, request flow, and data model overview  
- **Functional Features** – `Wiki_Features.md` – what each module does  
- **Security & Best Practices** – `Wiki_Security_and_Best_Practices.md` – validation and safety around these entities  
