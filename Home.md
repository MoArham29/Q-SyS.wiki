Welcome to the Q-SyS wiki!

# Q-SyS: Queue Management System 

A professional queue management system designed for customer-facing environments such as GP surgeries, service centres, universities, and banks.
The system includes:

A Customer App (GUI) for self check-in

An Operator App (GUI) for staff

A Queue Display Screen (GUI) for public viewing

A backend queue system using a Linked List Data Structure

Persistent storage using JSON

Automatic Email Notifications to customers

This documentation explains everything built, including design decisions and major changes.

# 1. Project Overview

The goal was to build a professional, multi-application queue management system that allows:

* Customers to register themselves
* Staff to call customers in order
* A live display screen to show queue status
* Automatic email notifications
* Persistent storage (so data is not lost when apps close)
* A modern, professional GUI (CustomTkinter)

The system uses a shared backend, meaning all three GUI applications communicate via the same JSON data file.

# 2. Core Data Structure: Linked List Queue

A fundamental requirement was to implement a custom Queue (FIFO) without using Python lists.

Files:

* QStructure.py

* customer.py

## Why did i use Linked List?

* enqueue (add) i used this so it can easily help us add customers to queue

* dequeue (remove) used this to remove the first customer in queue and send to now serving section

so these are just the two main lists i used but i used peek, isempty, and size as well. 

The Queue can grow dynamically so this is the perfect solution i knew to use and also it is perfect for real-time queue systems.

# 3. Customer Model

customer.py

Each customer object stores:

* Ticket number (auto-incremented)

* Name

* Reason for visit

* Phone number (optional)

* Email (required)

* Arrival timestamp

# 4. Persistent Storage Layer

storage.py

All queue data is saved and loaded through a JSON file:

_**queue_data.json**_


This allows all apps to work together without a database.

**Storage Handles:**

* Queue list

* Customer dictionary (searchable by ticket number)

* Now serving number

* Restoring ticket sequence after restart

* Recovering from corrupted files

# 5. Business Logic Layer: Queue System

_**system.py**_

This is the "brain" of the entire project.

# Responsibilities:
## 1. Register a customer

* Create customer object

* Enqueue into linked list

* Save state

* Send confirmation email

## 2. Call next customer

* Dequeue customer

* Update now serving

* Email customer notification

* Save state

## 3. Search customer by ticket
## 4. Return list of waiting customers

This layer cleanly separates logic from UI.

# 6. Email Notification System

_**notifications.py**_

Originally, this system supported SMS + Email using Twilio.
But SMS was removed entirely due to:

* Regulatory restrictions
* Trial account limitations
* Costs

Final Version Supports:

* Gmail Email Notifications Only
(using SMTP + App Password)

Two types of emails are sent:

1. When a customer registers
2. When their number is called


# 7. Major Architectural Change: SMS Removed

This was a big upgrade in the project.

I have removed:

Twilio Library

SMS capabilities

SMS code from system.py and notifications.py

I removed this feature because of phone number authorisations by government laws.

Replaced with:
Simpler, more reliable Email-only notifications

# 8. Three Complete Professional GUI Applications (CustomTkinter)
## Customer App GUI

_**customer_app_gui.py**_

Replaced the old console version.

Features:

* A professional theme

* Modern entry fields

* Large Register button

* Success pop-up with ticket number

* Auto email confirmation

The Data Flow:

Customer enters details → QueueSystem.register_customer() → JSON saved → Display screen updates

## Operator App GUI

_**operator_app_gui.py**_

Replaced operator console with a better dashboard.

Features:

* Big “Now Serving” section

* Call Next Customer button

* Waiting list viewer

* Ticket search function

* Email notification automatically sent when called

The Data Flow:

Operator calls next → dequeue() → now_serving updated → email sent → display refreshes

##Queue Display GUI

_**queue_display_gui.py**_

This display GUI is Designed for monitors/TV screens.

Features:

* Huge digital-style number

* Auto-refresh every 2 seconds

* Shows list of waiting ticket numbers

* Syncs live with system state

* This display updates without ever being touched.

# 9. Algorithms Used
* Linked List Queue (FIFO)
* Search-by-ticket (dictionary lookup → O(1))
* Auto-increment ticketing
* GUI auto-refresh loop (polling every 2 seconds)

# 10. What Changed During Development

    * Started with basic CLI apps → upgraded to full GUI apps

    * Original SMS feature removed due to Twilio restrictions

    * Notifications converted fully to email

    * Queue display improved

    * Storage system fixed to handle ticket continuity


