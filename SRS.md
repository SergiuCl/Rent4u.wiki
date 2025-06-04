# Rent4u Requirements – MAD

**Date:** 9 April 2025  
**Team Members:**  
- Sergiu Iordanescu  
- Andreas Drozd  

---

## Product Scope

This document outlines the requirements for a Tool Rental Mobile App developed using **Kotlin Multiplatform Mobile (KMM)**. The app enables customers to view available tools, check availability via a calendar, make bookings, and manage their rentals. Admins will be able to add and update tool information, ensuring the inventory is always accurate and up to date.

The system consists of:
- A cross-platform mobile frontend
- A backend service that handles user authentication, booking logic, and data storage
- An external database to store all tool, booking, and user data

This document covers both frontend and backend components as they are essential for delivering a complete and functional rental experience.

---

## Requirments WIP

Andi: 13, 15, D 

## Functional Requirments done
* `1`
* `2`
* `3`
* `4`
* `5`
* `6`
* `7`
* `8`
* `9` - `BUT - currently only images via URL supported` - according to Leon, this is enough
* `10`
* `11`

## Non-Functional Requirments done
* `A`
* `B`
* `C`

## Functional Requirements

ID | User Story | Acceptance Criteria | Prio | Responsible | Status
-- | -- | -- | -- | -- | --
1 | As a customer, I want to book a tool for an available time slot so that I can use it when I need it. | Given that I am logged in, when I select a tool and choose an available time slot, then the system should allow me to confirm the booking and mark the tool as unavailable for others. | Must | Andreas | Done
2 | As a customer, I want to cancel my booking at least 1–2 days before so that I don’t get charged or block the tool for others. | Given that I have a booking, when I cancel at least 48 hours in advance, then the tool should become available again and no penalty should apply. | Must | Sergiu | Done
3 | As an admin, I want to add new tools so that they are available for booking. | Given admin access, when I input new tool details, then the tool should appear in the system. Details include type, brand, model number, description, power source, weight, dimensions, fuel type, voltage, availability status, rental rate, image, etc. | Must | Sergiu | Done
4 | As an admin, I want to edit tool details so that information stays current. | Given admin access, when I update a tool’s info, then the changes should reflect in the system. | Must | Andreas | Done
5 | As a customer, I want to view all tools with their status so that I can choose one available to book. | Given that I open the tool listing, when I access the app, then I should see a list of tools with their status and details. | Must | Andreas | Done
6 | As a customer, I want to see the availability of a tool so that I can book it for a free time slot. | Given that I select a tool, when I open its details, then I should see booked and free time slots. | Must | Sergiu | Done
7 | As a customer, I want to log in and view my currently rented tools so that I can manage them easily. | Given that I am logged in, when I open my account section, then I should see all current active bookings. | Must | Sergiu | Done
8 | As a system, I want to store tool and booking data in a database so that the app can persist information. | Given a user action (e.g., booking or tool update), when the action is confirmed, then the data should be saved in the external database. | Must | Andreas | Done
9 | As a system, I want to store tool images so that users can visually identify them. | Given a tool is added or edited, when an image is uploaded, then it should be stored and displayed in the UI. | Should | Sergiu | Done†
10 | As a customer, I want to view my past bookings so that I can keep track of what tools I’ve used and returned. | Given that I am logged in, when I open booking history, then I should see a list of past rentals (inactive bookings) with dates. | Should | Andreas | Done | 
11 | As a customer, I want to contact customer service regarding bookings so that I can get support if needed. | Given that I have a problem, when I open the support section, then I should be able to send a message regarding a booking. | Should | Sergiu | Done
12 | As a customer, I want to receive reminder emails or push notifications before pickup so that I don’t forget my booking. | Given a booking, when the pickup date approaches, then the system should send a reminder email or push notification. | Should | Andreas |  
13 | As a customer, I want to delete my account if I no longer use the service. | Given that I am logged in, when I choose to delete my account, then the system should remove my data after confirmation. | Could | Andi | Done | 
14 | As a customer, I want to rate tools so that others can benefit from my experience. | Given a past booking, when I submit a rating, then it should be saved and displayed with the tool. | Could | Andreas |  WiP |
15 | As a customer, I want to edit my personal information so that my profile is up to date. | Given that I’m logged in, when I update my data, then the changes should be saved in the system. | Could | Sergiu |  Done |

† Image‐upload currently supports URL‐only (per Leon’s confirmation), which meets acceptance criteria for requirement 9.

---

## Quality of Service

| ID | Requirement | Prioritization | Status |
|----|-------------|----------------|--------|
| A | Only admin users shall have access to tool management functions. | Must | Done |
| B | The app should support English language and localization. | Must | Done |
| C | App data must be persisted in a remote database. | Must | Done |
| D | The app should support another language and localization (e.g., German or Romanian). | Should | Done |
| E | Features shall be modularized and well-documented. | Should | Done |
| F | User feedback (e.g. success or error messages) should be clearly displayed for each action. | Should | Done |
