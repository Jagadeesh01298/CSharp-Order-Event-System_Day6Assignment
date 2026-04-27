# 🛒 Real-Time Order Notification System (C# Console App)

## 📌 Overview

This project is a **console-based Order Processing System** built using C#.
It demonstrates **event-driven programming** using **delegates and events** to implement a **real-time notification system**.

When an order is placed, multiple services like **Email, SMS, and Logging** are notified automatically using the **publisher–subscriber pattern**.

---

## 🎯 Features

* Process customer orders
* Trigger multiple notifications (Email, SMS, Logger)
* Use **delegates** and **events**
* Support **multicast delegates**
* Allow **dynamic subscription and unsubscription**
* Maintain **loose coupling** between components

---

## 🧠 Concepts Used

* Delegates
* Multicast Delegates
* Events
* Event-driven programming
* Publisher–Subscriber pattern
* Loose coupling

---

## 📁 Project Structure

```
/OrderApp
├── Program.cs
├── Order.cs
├── OrderProcessor.cs
├── Services/
│    ├── EmailService.cs
│    ├── SMSService.cs
│    ├── LoggerService.cs
```

---

## ⚙️ How It Works

1. **OrderProcessor** acts as the **publisher**
2. It defines:

   * A delegate: `OrderPlacedHandler`
   * An event: `OnOrderPlaced`
3. When an order is processed:

   * The event is triggered
4. Multiple services subscribe to this event:

   * EmailService
   * SMSService
   * LoggerService
5. All subscribed services receive notifications automatically

---

## 🔄 Event Flow

```
Order Placed → Event Triggered → All Subscribers Notified
```

---

## ▶️ Sample Output

```
Order Placed: 101
Email sent to customer
SMS sent to customer
Order logged successfully

Unsubscribing SMS Service...

Order Placed: 102
Email sent to customer
Order logged successfully
```

---

## 🚀 How to Run

1. Open project in Visual Studio / VS Code
2. Build the solution
3. Run the program

---

## 💡 Key Highlights

* Uses **event-based architecture**
* Implements **multicast delegate**
* Demonstrates **real-world notification system**
* Ensures **clean and maintainable code**

---

## ⭐ Bonus Features Implemented

* Unsubscribing from events dynamically
* Null-safe event invocation using `?.Invoke`

---

## 📊 Evaluation Checklist

* ✔ Delegate created
* ✔ Multicast delegate working
* ✔ Event implemented
* ✔ Multiple subscribers added
* ✔ Output matches expected
* ✔ Proper project structure

---

## 📝 Author

Your Name

---

## 📌 Repository Name

`CSharp-Order-Event-System`
