
                           ╔══════════════════════════════════════════════════════════╗
                           ║# **Pizzalicious – Custom Pizza & Drink Ordering System** ║
                           ╚══════════════════════════════════════════════════════════╝
   Capstone-2 Project – Bethlehem Gebremedhen
===================================================================================================================

                                      📌 Overview
The goal of this project to simulate  real ordering experience while using clean, organized, and scalable Java code.
====================================================================================================================

Pizzalicious is a fully interactive console-based application that allows user to build custom pizzas,
select drinks, enter customer information, and complete a checkout with subtotal, tax, and delivery fee calculations.
The application follows Object-Oriented Programing(OOP) Principles, using

➡️Classes & Objects
     Represents real-World items (Pizza, Order,Drink< Customer)
➡️Encapsulation
     Uses private fields with getter/setters to protect data
➡️ArrayLists
     Store multiple pizzas and drinks in the order
➡️Methods (static & instance)
     reusable, organized code for functionality
➡️Switch statements
     handles menu navigation
➡️Loops
     Repeats actions util user Chooses to exist
➡️Input validation & error handling
     Prevent invalid or unexpected user input and ensures smooth user experience without crases

======================================================================================================================
                                             🧱 Project Features
======================================================================================================================
 This System was designed to handle a full order flow from start to finish, including
-------------------------------------------
1️⃣1️.👥 Customer Information
Collects⬇️

📋Customer name
☎️ Phone number
🚚/🏠 Delivery or pickup
📍 Delivery address (if applicable)
--------------------------------------------
2️⃣ Build Customized Pizzas
Users can choose⬇️

Size (Small, Medium, Large)
Crust type
Multiple toppings
Automatic price calculation
--------------------------------------------
3️⃣ 🥤Add Drinks
Users choose⬇️

Drink flavor
Drink size
Price included in checkout
--------------------------------------------
4️⃣ Checkout Summary
Displays⬇️

➡️Customer info
➡️Pizza summary
➡️Drinks summary
➡️Subtotal
➡️Tax (8.25%)
➡️Delivery fee (if applicable)
➡️Final total
--------------------------------------------

5️⃣ Clear Order (Bonus Feature)
After checkout, the program asks⬇️

“Would you like to clear the order and start again? (Y/N)”
If the user selects Y:
➡️All pizzas and drinks message are cleared
➡️A conformation message is show
➡️User return to the main menu
----------------------------------------------
=======================================================================================================================
                                            project Structure
=======================================================================================================================

 src╗
    ╚══com.pizzalicious
          ╚MainApp.java
          ╚Order.java
          ╚Pizza.java
          ╚Drink.java
          ╚Topping.java
          ╚Customer.java

=======================================================================================================================
                                                 How to Run
=======================================================================================================================
➡️ Clone the repository
➡️ run main.App.java class
➡️ follow on-screen menu instruction


Example Menu option 1- Add drink
                     2- Checkout
                     3- Add a Pizza
                     4- Exit
======================================
👩‍💻 Author
======================================
Bethlehem Gebremedhen
Java Application Development
Year Up/Pluralsight Program
