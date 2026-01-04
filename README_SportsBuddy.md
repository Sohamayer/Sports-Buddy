
# Sports Buddy

**Author:** Soham Sumant Aeer  
**Domain:** Sports  
**Technologies:** HTML, CSS, JavaScript, Firebase  
**Project Difficulty:** Medium  

---

## 📌 Project Overview

**Sports Buddy** is a role-based sports event management web application designed to help users **find sports partners, create events, and participate in nearby sports activities**.  
The platform allows users to organize sports events based on **sport type, city, area, date, and time**, while enabling admins to manage core system data.

This project demonstrates real-world usage of **Firebase Authentication, Firestore, and Hosting**, along with clean frontend architecture and modular JavaScript.

---

## 🎯 Key Objectives

- Enable users to discover and organize sports events easily  
- Connect players based on location and sport interest  
- Provide a centralized sports event management platform  
- Implement secure authentication and role-based authorization  
- Maintain scalability and clean system design  

---

## ✨ Key Features Implemented

### 👤 User Features
- Secure user registration & login (Firebase Authentication)
- Create sports events with category, city, area, date & time
- Edit and delete only **own events**
- View **My Events** and **All Sports Events**
- Discover other registered players (excluding self & admin)
- Logout with session handling

### 🛠 Admin Features
- Role-based admin authentication
- Add / edit / delete sports categories
- Add / edit / delete cities
- Add / edit / delete areas
- View and delete **any user-created event**
- Maintain clean master data for the system

### 🔐 Security & Access Control
- Firebase Authentication for login & registration
- Firestore role-based access (Admin vs User)
- Users restricted to modifying only their own data
- Admin has elevated privileges

---

## 🧩 System Modules

### 👤 User Module
- Register & Login
- Add, update, and delete sports events
- View personal and global events
- Discover other players

### 🛠 Admin Module
- Manage sports categories
- Manage cities and areas
- Monitor and delete events
- System data administration

---

## 🏗 System Architecture

- **Frontend:** HTML, CSS (Dark Theme UI), Vanilla JavaScript  
- **Backend Services:** Firebase Authentication, Firestore Database  
- **Hosting:** Firebase Hosting  

The application follows a **modular client-driven architecture** ensuring:
- Easy maintenance
- Clear separation of concerns
- Scalable database design

---

## 🗂 Firestore Database Structure

| Collection   | Purpose |
|-------------|--------|
| users       | Stores user profile, UID, email, role |
| events      | Stores sports event data |
| categories  | Sports categories (admin managed) |
| cities      | City master data |
| areas       | Area master data |
| logs        | Activity logs (system actions) |

---

## 📝 Logging & Monitoring

All important system activities are logged:
- User registration & login
- Event creation, update, deletion
- Admin actions on categories, cities, and areas

Logs are stored in the `logs` collection for auditing and debugging.

---

## ⚙ Code Quality & Optimization

- Modular JavaScript architecture
- Clean and reusable functions
- Optimized Firestore queries
- Dark theme UI for enhanced UX
- Proper file and folder structure
- Error handling for authentication & forms

---

## 🧪 Testing Strategy

- Authentication flow testing
- User role validation
- CRUD testing for events
- Admin privilege testing
- UI and responsiveness testing
- Manual edge case testing

---

## 🚀 Deployment

The application is deployed using **Firebase Hosting**, ensuring:
- Fast and reliable hosting
- Platform independence
- Secure HTTPS access
- Easy CI/CD integration

---

## 📁 How to Run Locally

1. Clone the GitHub repository  
2. Open the project folder  
3. Add your Firebase configuration in `firebase-config.js`  
4. Run the project using Live Server or any local HTTP server  

---

## 📌 Conclusion

**Sports Buddy** successfully meets internship project requirements by implementing a **secure, scalable, and real-world sports event management system**.

The project highlights:
- Practical Firebase integration
- Role-based authentication
- Clean frontend architecture
- Real-world CRUD workflows

---

## 👨‍💻 Author

**Soham Sumant Aeer**
