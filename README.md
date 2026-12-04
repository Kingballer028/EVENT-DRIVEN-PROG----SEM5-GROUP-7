#GROUP-7 SEM5 BIT2101


# Hospital Management System (PROG209 — Event Driven Programming)

A modern, full-featured **Java Swing** desktop application with **MySQL (XAMPP)** and **JDBC** integration, built for **Limkokwing University of Creative Technology, Sierra Leone** (Course: *PROG209 – Event Driven Programming*).

---

## Key Features

- **Unified Role-Based Login & Logout (`Administrator`, `Receptionist`, `Doctor`)**
  - Single login screen with show/hide password toggle, smooth fade animations, and salted `PBKDF2WithHmacSHA256` password hashing.
  - Polymorphic `User` hierarchy (`Administrator`, `Receptionist`, `Doctor`) enforcing Role-Based Access Control (RBAC).
  - Safe Sign Out clearing `SessionManager` and returning to the login screen without deleting database records.
- **Live Hospital Dashboard**
  - Real-time MySQL KPI cards with `javax.swing.Timer` count-up animations (Patients, Doctors, Receptionists, Today's Appointments, Available/Occupied Beds, Payments Received & Outstanding in **SLE**).
  - Custom Java2D animated bar charts and live tables for recent registrations, upcoming appointments, and audit activity logs.
- **Complete Clinical & Operational Modules**
  - **Patient Management**: Auto-generated unique IDs (`PAT-XXXX`), full CRUD, search, validation, and medical history.
  - **Doctor Management**: Department assignment, specialties, working hours, consultation fees (SLE), and availability.
  - **Appointment Management**: Scheduling, multi-criteria filtering, status updates, and **doctor overlap prevention**.
  - **Medical Records (Confidential)**: Restricted to authorized Doctors and Administrators; records diagnoses, vital signs, treatment notes, and prescriptions.
  - **Billing & Payments (SLE)**: Automatic total/balance calculation in Sierra Leonean Leones (`SLE`), payment recording, payment history, and printable receipts.
  - **Beds & Admissions**: Ward bed inventory, patient admission with **transaction-level double-booking prevention**, and discharge workflow.
  - **Administration**: Department management, User account creation with password hashing, Reports (`JList` selector + printable output), and System Settings.
- **Live Animations & Accessibility**
  - `SwingWorker` background database calls so the UI never freezes.
  - Animated hover buttons (`RoundedButton`, `SidebarButton`), animated KPI count-ups (`StatCard`), floating `ToastNotification`s, `LoadingOverlay`, and accessible names/tooltips (`Theme.setAccessible`).

---

## Default Login Credentials

> **Security Notice:** Change the default Administrator password immediately after your first login via **User Accounts → Reset Password**.

| Role | Username | Default Password |
| :--- | :--- | :--- |
| **Administrator** | `admin` | `Admin@123` |
| **Receptionist** | `reception` | `Recep@123` |
| **Doctor** | `dr.kamara` | `Doctor@123` |
| **Doctor** | `dr.sesay` | `Doctor@123` |

---

## Step-by-Step XAMPP & MySQL Setup

1. **Open XAMPP Control Panel** on Windows.
2. **Start Apache and MySQL**: Click **Start** next to **Apache** and **Start** next to **MySQL** until both show green status.
3. **Open phpMyAdmin**: Click **Admin** next to MySQL (or open `http://localhost/phpmyadmin` in your browser).
4. **Import the Database**:
   - Click the **Import** tab in phpMyAdmin.
   - Click **Choose File** and select `sql/hospital_management_system.sql`.
   - Click **Import** (or **Go**) at the bottom. This creates the `hospital_management_system` database, all 12 tables with foreign keys, and realistic Sierra Leonean sample data.
5. **Configure Database Connection**:
   - Open `config/db.properties` and verify `db.host=localhost`, `db.port=3306`, `db.name=hospital_management_system`, `db.username=root`, and `db.password=` (empty by default in XAMPP).

---

## How to Compile & Run

### Option A: Command Line (Windows PowerShell)
```powershell
# 1. Compile all Java files
$sources = Get-ChildItem -Path "src" -Filter "*.java" -Recurse | ForEach-Object { $_.FullName }
javac -encoding UTF-8 -cp "lib\mysql-connector-j-8.4.0.jar" -d "out" $sources

# 2. Run the application
java -cp "out;lib\mysql-connector-j-8.4.0.jar" com.limkokwing.hms.Main
```

### Option B: IntelliJ IDEA / NetBeans / Eclipse
1. Open the `HospitalManagementSystem` folder as a Java project.
2. Mark `src` as the **Sources Root**.
3. Add `lib/mysql-connector-j-8.4.0.jar` to the project **Libraries / Classpath**.
4. Run `com.limkokwing.hms.Main`.

---

## Project Package Structure

```text
HospitalManagementSystem/
├── config/db.properties                  # Externalized JDBC configuration
├── docs/                                 # Project Report & Lecturer Demo Guide
├── lib/mysql-connector-j-8.4.0.jar       # MySQL Connector/J JDBC Driver
├── screenshots/                          # Application UI screenshots
├── sql/hospital_management_system.sql    # Complete MySQL schema & seed data
├── src/com/limkokwing/hms/
│   ├── Main.java                         # Application entry point
│   ├── controller/                       # AppController (routing & LookAndFeel)
│   ├── database/                         # DatabaseConfig & DatabaseConnection
│   ├── model/                            # User, Administrator, Receptionist, Doctor, Patient, etc.
│   ├── service/                          # JDBC PreparedStatement CRUD & business logic
│   ├── utility/                          # PasswordUtils, ValidationUtils, CurrencyUtils, SessionManager
│   └── view/                             # LoginFrame, MainDashboardFrame, components & modules
├── LICENSE                               # MIT Open-Source License (DPG aligned)
└── README.md
```

---

## Digital Public Goods (DPG) Alignment

- **Open Source**: Licensed under the **MIT License** (`LICENSE`).
- **Modular & Scalable**: Clean separation of concerns across `model`, `view`, `controller`, `database`, `service`, and `utility`.
- **Inclusivity & Accessibility**: High-contrast Navy/White/Blue/Green palette, keyboard navigation, accessible component names, and clear validation feedback.
