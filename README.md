# 💰 Expense Tracker

A modern Expense Tracker built with **React** and **Firebase** that helps users securely manage their income and expenses. Users can sign in with their Google account, add transactions, and view their balance in real time.

---

## 🚀 Features

- 🔐 Google Authentication using Firebase
- 👤 User-specific expense tracking
- ➕ Add income and expense transactions
- 📊 Real-time balance calculation
- 💵 Displays total income, total expenses, and current balance
- ☁️ Cloud Firestore database
- 🔄 Real-time data synchronization
- 🚪 Secure logout functionality

---

## 🛠️ Tech Stack

### Frontend
- React.js
- React Router DOM
- CSS

### Backend / Database
- Firebase Authentication
- Cloud Firestore

### Package Manager
- Yarn

---

## 📂 Project Structure

```
money-tracker/
│
├── public/
├── src/
│   ├── config/
│   ├── hooks/
│   ├── pages/
│   │   ├── auth/
│   │   └── expense-tracker/
│   ├── App.js
│   └── index.js
│
├── package.json
├── yarn.lock
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/money-tracker.git
```

### 2. Navigate to the project

```bash
cd Expense-tracker
```

### 3. Install dependencies

```bash
yarn
```

### 4. Start the application

```bash
yarn start
```

The application will run at:

```
http://localhost:3000
```

---

## 🔥 Firebase Setup

Create a Firebase project and enable:

- Google Authentication
- Cloud Firestore Database

Then replace the Firebase configuration inside:

```
src/config/firebase-config.js
```

with your own Firebase project credentials.

---

## 📸 Screenshots

Screenshots will be added soon.

---

## 🎯 Future Improvements

- Transaction categories
- Search transactions
- Monthly analytics
- Charts and graphs
- Export transactions
- Dark mode
- Responsive UI improvements

---

## 👨‍💻 Author

**Durga Prasad**