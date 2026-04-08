# Smart Expense Tracker 📱💰

Smart Expense Tracker is an Android application developed using Java in Android Studio.
The app helps users manage daily expenses, split expenses among friends, track monthly spending, and receive reminders to record expenses.

---

## 🚀 Features

* Add daily expenses
* Store expense records using SQLite Database
* View saved expenses in list format
* Delete expense records
* Expense splitter for shared payments
* Monthly calendar expense tracking
* Budget management
* Remaining balance calculation
* Over-budget warning
* End-of-day reminder notification at 10 PM

---

## 📱 Screens Included

### Home Screen

* Smart Expense Tracker dashboard
* Add Expense button
* Expense Splitter button
* Calendar view
* Expense list cards

### Add Expense Screen

* Amount input
* Category input
* Description input
* Save expense button

### Expense Splitter Screen

* Enter total amount
* Enter number of persons
* Calculate equal split
* Save split history

### Calendar Analytics

* Monthly expense tracking
* Day-wise expense records
* Monthly spending summary

### Notification Reminder

* Daily reminder at 10 PM to add missing expenses

---

## 🛠️ Technologies Used

* Java
* Android Studio
* XML Layout Design
* SQLite Database
* AlarmManager
* BroadcastReceiver
* Material Design

---

## 📂 Project Structure

app
├── java/com.example.smartexpensetracker
│   ├── MainActivity.java
│   ├── AddExpenseActivity.java
│   ├── ExpenseSplitterActivity.java
│   ├── DatabaseHelper.java
│   ├── NotificationHelper.java
│   ├── ReminderReceiver.java

├── res/layout
│   ├── activity_main.xml
│   ├── activity_add_expense.xml
│   ├── activity_splitter.xml

├── manifests
│   ├── AndroidManifest.xml

---

## ⚙️ Backend Connectivity

Frontend XML connects with Java using:

findViewById()

Java connects with SQLite using:

DatabaseHelper.java

Data Flow:

XML UI → Java Activity → SQLite Database

---

## 🔔 Notification System

The app uses AlarmManager and BroadcastReceiver to generate daily reminders at 10 PM.

Reminder:
"Add today's expense before sleeping."

---

## 💾 Database

SQLite database stores:

* Amount
* Category
* Description
* Date

Database file:

expense.db

---

## 🎨 UI Design

Designed using Material Design principles:

* Rounded buttons
* Soft colors
* Card layouts
* Clean typography

---

## 📌 Future Improvements

* Expense charts
* Export to PDF
* Cloud sync
* User login system

---

## 👨‍💻 Developed By

Himani Mahajan

## 📎 GitHub Upload Steps

git init
git add .
git commit -m "Initial project commit"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_LINK
git push -u origin main
