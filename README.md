# CS 360 Mobile Architecture and Programming: Inventory Tracker

**Joseph Gomez | Southern New Hampshire University**

This folder contains my CS 360 portfolio artifact: **Inventory Tracker**, a complete Android inventory app written in Java with a SQLite database. The ZIP file includes the full Android Studio project, which contains both the user interface I designed in Project Two and the working code I developed in Project Three. My launch plan is included as an optional supporting document.

## Requirements, Goals, and User Needs

Inventory Tracker was built for a client who needed a mobile app to track items in a warehouse. The requirements were a login screen that also lets new users create an account, a database that stores user credentials and inventory items, a grid that displays every item, controls to add, delete, and change item quantities, and a notification when an item's quantity reaches zero. The app addresses the needs of warehouse associates who update counts while they work, inventory managers who need to spot shortages quickly, and small business owners who want a simple, affordable way to track their supplies.

## Screens, Features, and User-Centered Design

The app has five main parts: a login and account creation screen, an inventory grid, an add and edit item screen, an SMS alerts screen, and a confirmation dialog before deleting an item. I designed each screen around the task users perform most often. The grid has labeled column headers, large plus and minus buttons for adjusting quantities, and a delete button on every row, and out-of-stock items are outlined in red with an "Out of stock" label so problems stand out at a glance. I followed Android's design and quality guidelines, including 48 dp touch targets, sufficient color contrast, a logical focus order, a consistent Material Design theme with dark mode support, and the same back navigation on every screen. These designs were successful because they kept common actions to a single tap, used familiar Android patterns, and protected users from mistakes, such as accidentally deleting an item.

## Approach to Coding

I built the app in layers. I designed and tested the full user interface first, which showed me exactly what data each screen needed, and then connected it to the database. All database work is contained in one helper class, `InventoryDatabase`, so no screen writes SQL directly, and supporting responsibilities are separated into small classes such as `SessionManager`, `PasswordHasher`, and `SmsAlertHelper`. I used clear, descriptive names and in-line comments throughout so the code is easy for others to read and maintain. I also applied security best practices by storing passwords only as salted PBKDF2 hashes. In the future, I will continue to separate responsibilities into focused classes, plan the interface before writing code, and build and test one feature at a time.

## Testing

I tested every feature on the Android Emulator as I built it, covering each user path rather than only the expected one. I tested logging in with incorrect credentials, creating a duplicate username, adding, editing, and deleting items, closing and reopening the app to confirm that data persisted, and both allowing and denying the SMS permission. This process was important because it revealed problems I would not have found otherwise. For example, testing with a second account showed that every account initially shared the same inventory, and testing the permission flow showed that Android displays its SMS permission dialog only once per device.

## Innovation and Overcoming Challenges

Two challenges required creative solutions. First, to give each user a separate inventory, I redesigned the database so every item is linked to the account that created it and added a session manager that tracks which user is logged in. Second, because Android's permission dialog does not appear again once SMS access has been granted, later users had no way to choose whether they wanted alerts. I solved this by adding the app's own Allow and Don't allow dialog for each account, so every user can decide independently, and the app continues to work normally for anyone who declines.

## Area of Greatest Success

I was particularly successful in building the database and login system. The app checks credentials securely using salted password hashes, keeps each user's data separate, supports full create, read, update, and delete operations, and preserves all data after the app closes. This component demonstrates my ability to design a database schema, write clean and secure data-access code, and connect it to a user-centered interface.
