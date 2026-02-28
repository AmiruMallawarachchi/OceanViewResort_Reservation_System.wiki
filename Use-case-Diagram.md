# Use Case Diagram

This page documents the **UML use case diagram** for the OceanView Resort Reservation System. The diagram shows actors, use cases (system functionalities), and their relationships within the system boundary.

## Diagram overview

<img width="2745" height="2083" alt="UseCase drawio" src="https://github.com/user-attachments/assets/dbd50ca2-bb4c-4afb-a07e-4085b81bae85" />


---

## Use case notation (UML)

| Element | Meaning |
|--------|--------|
| **Actor** | User role or external system that interacts with the system (stick figure or system box). |
| **Use case** (ellipse) | A goal or piece of functionality the system offers. |
| **System boundary** | Rectangle enclosing all use cases; everything inside is “OceanView Resort”. |
| **«include»** | Mandatory: the base use case always includes the included use case (arrow from included → base). |
| **«extend»** | Optional: the extending use case may extend the base under certain conditions (arrow from extending → base). |
| **Association** (line) | Links an actor to a use case the actor can perform. |

---

## System boundary

All use cases are inside the boundary **OceanView Resort Use Case Diagram**, representing the scope of the reservation system.

---

## Actors

### Human actors

| Actor | Description | Primary use cases |
|-------|-------------|--------------------|
| **User** | General user of the system | Login, Request Password Reset, Register Guest, Update Guest Information, View Guest Status/Details, Search Guests, Create Reservation, View Reservation |
| **Reservationist** | Staff focused on guests and reservations | Login, Register Guest, View/Search Guests, Create/Manage/View/Filter/Cancel Reservation, Generate Bill, Process Payment, Check In/Out Guest, Discount CRUD, Toggle Discount Status, Generate Report, View User Details |
| **Administrator** | High-privilege staff with full management | All Maintainer capabilities plus View User Details, Generate Report; full Room, Room Type, User, and Discount management |
| **Manager** | Oversight role | View Reservation, View User Details, Generate Report |
| **Maintainer** | System and data maintenance | View/Create/Update/Delete User; View/Create/Update/Delete Room; Create/Update/Delete Room Type; Create/Update/Delete Discount, Toggle Discount Status |

### External system actors

| Actor | Description | Primary use cases |
|-------|-------------|--------------------|
| **Payment Gateway** | Payment processing (one instance for refunds) | Request Payment Refund |
| **Payment Gateway** | Payment processing (another instance for payments) | Process Payment |
| **googleOAuth** | External authentication | Login with Google OAuth |
| **External Email System** | Sending notifications | Send Password Reset Email, Send Reservation Confirmation Email, Send Reservation Cancellation Email, Send Bill |

### Diagram note

**Reservation** is shown as an actor linked to **Create Reservation**; it represents the role that initiates reservation creation (in practice, User or Reservationist).

---

## Use cases by area

### 1. Authentication and account

| Use case | Actors | Include / extend |
|----------|--------|-------------------|
| **Login** | User, Reservationist | «include» Valid Credentials; «extend» Login with Google OAuth (googleOAuth) |
| **Login with Google OAuth** | googleOAuth | Extends Login |
| **Request Password Reset** | User | Extends Reset Password with OTP |
| **Reset Password with OTP** | — | Extends Send Password Reset Email (External Email System) |
| **Send Password Reset Email** | External Email System | — |

### 2. User and guest management

| Use case | Actors |
|----------|--------|
| **View User** | Maintainer, Administrator |
| **View User Details** | Manager, Administrator, Reservationist |
| **Create User** | Maintainer, Administrator |
| **Update User** | Maintainer, Administrator |
| **Delete User** | Maintainer, Administrator |
| **Register Guest** | User, Reservationist | «include» Create Guest Information |
| **Update Guest Information** | User |
| **View Guest Details** | User, Reservationist |
| **View Guest Status** | User, Reservationist |
| **Search Guests** | User, Reservationist |

### 3. Reservation management

| Use case | Actors | Include / extend |
|----------|--------|-------------------|
| **Create Reservation** | User, Reservation, Reservationist | «include» Check Room Availability; «extend» Send Reservation Confirmation Email (External Email System) |
| **Manage Reservation** | Reservationist | «include» View Reservation |
| **View Reservation** | User, Manager, Reservationist |
| **Filter Reservations** | Reservationist |
| **Cancel Reservation** | Reservationist | «extend» Send Reservation Cancellation Email (External Email System) |
| **Check In Guest** | Reservationist |
| **Check Out Guest** | Reservationist |

### 4. Room and room type management

| Use case | Actors |
|----------|--------|
| **View Room** | Maintainer, Administrator |
| **Create Room** | Maintainer, Administrator |
| **Update Room** | Maintainer, Administrator |
| **Delete Room** | Maintainer, Administrator |
| **Create Room Type** | Maintainer, Administrator |
| **Update Room Type** | Maintainer, Administrator |
| **Delete Room Type** | Maintainer, Administrator |

### 5. Billing and payment

| Use case | Actors | Include / extend |
|----------|--------|-------------------|
| **Generate Bill** | Reservationist | «include» Calculate Tax; «include» Apply Amount Discount; «include» Apply Promotion |
| **Process Payment** | Reservationist | «extend» Send Bill (External Email System, Payment Gateway) |
| **Send Bill** | External Email System, Payment Gateway | Extends Process Payment |
| **Request Payment Refund** | Payment Gateway |

### 6. Discount management

| Use case | Actors |
|----------|--------|
| **Create Discount** | Maintainer, Administrator, Reservationist |
| **Update Discount** | Maintainer, Administrator, Reservationist |
| **Delete Discount** | Maintainer, Administrator, Reservationist |
| **Toggle Discount Status** | Maintainer, Administrator, Reservationist |

### 7. Reporting

| Use case | Actors | Include / extend |
|----------|--------|-------------------|
| **Generate Report** | Manager, Administrator, Reservationist | «include» Export Report (PDF/Excel) |

---

## Include and extend summary

| Base use case | «include» (always runs) | «extend» (optional) |
|---------------|--------------------------|----------------------|
| Login | Valid Credentials | Login with Google OAuth |
| Register Guest | Create Guest Information | — |
| Create Reservation | Check Room Availability | Send Reservation Confirmation Email |
| Manage Reservation | View Reservation | — |
| Cancel Reservation | — | Send Reservation Cancellation Email |
| Generate Bill | Calculate Tax, Apply Amount Discount, Apply Promotion | — |
| Process Payment | — | Send Bill |
| Generate Report | Export Report (PDF/Excel) | — |

---

## Mapping to implementation

The following maps diagram use cases to the current codebase (servlets, services, and features described in the Architecture and Features wikis):

| Diagram area | Implementation |
|--------------|----------------|
| **Login / auth** | `UserController`, login flow; Google OAuth and password reset may be partial or planned. |
| **User CRUD** | `UserController`, `UserService`, `UserDAO`. |
| **Guest management** | `GuestController`, `GuestService`, `GuestDAO`; Register Guest = create guest; Update/View/Search = guest operations. |
| **Reservation** | `ReservationController`, `ReservationService`, `ReservationDAO`; create, view, update, cancel; room availability checks. |
| **Check In / Check Out** | Implemented via reservation status (e.g. `ReservationStatus`) and possibly dashboard actions. |
| **Room & Room Type** | `RoomController`, `RoomTypeController`, and corresponding services/DAOs. |
| **Generate Bill** | `BillController`, `BillService`; tax, discount (Strategy), and promotion logic. |
| **Process Payment** | Billing/payment flow; integration with external payment gateway as configured. |
| **Discount CRUD / Toggle** | `DiscountController`, `DiscountService`, `DiscountDAO`. |
| **Generate Report** | Reporting endpoints; export to PDF (OpenPDF) and Excel (Apache POI). |
| **Emails** | `com.oceanview.resort.messaging` (e.g. Kafka + JavaMail) for confirmation, cancellation, password reset, and send bill. |

Not every use case may be fully implemented; refer to `Wiki_Features.md` and the application code for current coverage.

---

## See also

- **Functional Features** – `Wiki_Features` – detailed feature list by module  
- **Architecture Overview** – `Wiki_Architecture` – layers, controllers, and services  
- **Class Diagram** – `Wiki_Class_Diagram` – domain model and relationships  
