# Functional Features
This page summarizes the main functional capabilities of the OceanView Resort Reservation System.

### Room & Room Type Management
Create, update, and deactivate room types with rate and occupancy settings.
Manage rooms and their statuses (e.g., available, occupied, maintenance).
Enforce validation rules for room rates and occupancy limits.
Dependency checks to prevent deleting room types or rooms that are in use.
### Guest Management
Maintain guest profiles with contact and identification details.
Associate guests with reservations and billing records.
### Reservation Management
Create new reservations for guests and rooms.
Update or cancel existing reservations with validation.
Apply discount strategies where applicable.
Trigger observer events for statistics and notifications.
### Billing & Discounts
Generate bills for reservations, including room charges and discounts.
Apply multiple discount strategies (e.g., promotions, guest type, seasonal) via the Strategy Pattern.
Maintain a clear link between reservations, discounts, and final billing.
## Dashboards
Admin dashboard

High-level KPIs for reservations and revenue.
Access to configuration and system-wide settings.
Reservationist dashboard

Operational view of current and upcoming stays.
Quick access to guest and reservation actions.
Reporting
Export reports to PDF (OpenPDF) and Excel (Apache POI).
Generate operational and financial reports based on reservations, guests, and billing data.
Notifications
Use Apache Kafka–based messaging to trigger email notifications (e.g., reservation confirmations or updates).
Email sending implemented via JavaMail integration.