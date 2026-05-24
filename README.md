# Modern Expense Tracker (PKR)

A clean, modern Graphical User Interface (GUI) application built with Python using `CustomTkinter`. This application helps you easily log, monitor, and calculate your expenses while maintaining a live summary of your total spendings.

---

## 🚀 Features

* **Modern Dark/Light UI:** Built with a premium CustomTkinter theme featuring a beautiful indigo and neon cyan interface.
* **Easy Expense Tracking:** Quickly enter an expense description and amount in PKR to log it instantly.
* **Real-time Calculations:** Automatically updates and displays your total budget usage in a clean header layout.
* **Scrollable Expense View:** Displays your recorded data inside a dedicated scrollable table frame for a neat look.
* **Data Persistence:** Automatically saves your records to a local `expenses.json` file so your tracker state is never lost when you close the app.

---

## 📂 File Structure

* `expense_tracker.py` — The main Python script that handles the user interface, buttons, inputs, and core application logic.
* `expenses.json` — The storage file where your current total spending and itemized breakdown are saved.

---

## 🛠️ How to Setup and Run

### 1. Install Dependencies
Before running the app, ensure you have the modern UI component toolkit installed:
```bash
pip install customtkinter
