# eDoc - Doctor Appointment Booking System

<p align="center">
  <img src="https://img.shields.io/badge/PHP-7.3-blue.svg" alt="PHP 7.3">
  <img src="https://img.shields.io/badge/MySQL-5.7-orange.svg" alt="MySQL 5.7">
  <img src="https://img.shields.io/badge/Apache-2.4-green.svg" alt="Apache 2.4">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License MIT">
</p>

<p align="center">
  <strong>A simple, open-source web-based doctor appointment booking system for medical establishments</strong>
</p>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
  - [Admin Features](#admin-features)
  - [Doctor Features](#doctor-features)
  - [Patient Features](#patient-features)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
  - [Option 1: XAMPP Installation](#option-1-xampp-installation)
  - [Option 2: Docker Installation](#option-2-docker-installation)
- [Project Structure](#project-structure)
- [Default Credentials](#default-credentials)
- [Screenshots](#screenshots)
- [Demo Video](#demo-video)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)
- [Author](#author)

---

## Overview

**eDoc** is a web-based doctor appointment booking system that facilitates online appointment requests for patients and helps doctors manage their schedules efficiently. The system organizes patient appointments and allows seamless communication between medical professionals and patients.

The system supports three user roles:
- **Administrator** - Manages doctors, sessions, and patient bookings
- **Doctor** - Views appointments, manages schedules, and patient information
- **Patient** - Books appointments online and manages their profile

---

## Features

### Admin Features

| Feature | Description |
|---------|-------------|
| Doctor Management | Add, edit, and delete doctors with their specialties |
| Session Scheduling | Schedule new doctor sessions and remove existing ones |
| Patient Overview | View patient details and their booking history |
| Booking Management | View and manage all patient appointments |
| Dashboard Analytics | Overview of system statistics and recent activities |

### Doctor Features

| Feature | Description |
|---------|-------------|
| Appointment View | View all scheduled appointments with patient details |
| Session Management | View and manage scheduled session times |
| Patient Details | Access patient information and medical history |
| Account Settings | Edit profile and delete account |

### Patient Features

| Feature | Description |
|---------|-------------|
| Online Booking | Make appointments with preferred doctors online |
| Self Registration | Create accounts independently |
| Booking History | View past and upcoming appointments |
| Doctor Directory | Browse doctors by specialty |
| Account Management | Edit profile and delete account |

---

## Tech Stack

| Technology | Version |
|------------|---------|
| PHP | 7.3.5 |
| MySQL | 5.7.26 |
| Apache | 2.4.39 |
| HTML5 | - |
| CSS3 | - |
| JavaScript | - |

---

## Installation

### Option 1: XAMPP Installation

1. **Download and Install XAMPP**
   - Download XAMPP from [apachefriends.org](https://www.apachefriends.org)
   - Install XAMPP on your system

2. **Start Services**
   - Open XAMPP Control Panel
   - Start **Apache** and **MySQL** services

3. **Setup Project Files**
   - Extract the downloaded source code zip file
   - Copy the extracted folder to `XAMPP/htdocs/` directory
   - Rename folder to `edoc` (optional)

4. **Database Setup**
   - Open browser and navigate to `http://localhost/phpmyadmin`
   - Create a new database named `edoc`
   - Import the SQL file: `SQL_Database_edoc.sql` (located in the project root)

5. **Access Application**
   - Open browser and go to `http://localhost/edoc/`
   - The application is now ready to use

### Option 2: Docker Installation

1. **Prerequisites**
   - Install [Docker](https://docs.docker.com/get-docker/)
   - Install [Docker Compose](https://docs.docker.com/compose/install/)

2. **Clone/Extract Project**
   ```bash
   # Navigate to project directory
   cd edoc-doctor-appointment-system
   ```

3. **Build and Run**
   ```bash
   docker-compose up -d --build
   ```

4. **Database Setup**
   - The database will be created automatically
   - Import `SQL_Database_edoc.sql` into the MariaDB container
   - Use port 3306 to connect (MySQL Workbench, DBeaver, or CLI)

5. **Access Application**
   - Web App: `http://localhost:8080`
   - Database: `localhost:3306`
   - DB Credentials: `user` / `password`

6. **Stop Services**
   ```bash
   docker-compose down
   ```

---

## Project Structure

```
edoc-doctor-appointment-system/
│
├── admin/                  # Admin panel files
│   ├── index.php          # Admin dashboard
│   ├── doctors.php        # Doctor management
│   ├── patient.php        # Patient management
│   ├── schedule.php       # Session scheduling
│   ├── appointment.php    # Appointment management
│   └── ...
│
├── doctor/                 # Doctor panel files
│   ├── index.php          # Doctor dashboard
│   ├── appointment.php    # View appointments
│   ├── schedule.php       # View sessions
│   ├── patient.php        # Patient details
│   ├── settings.php       # Account settings
│   └── ...
│
├── patient/                # Patient panel files
│   ├── index.php          # Patient dashboard
│   ├── doctors.php        # Browse doctors
│   ├── schedule.php       # View available sessions
│   ├── booking.php        # Book appointment
│   ├── appointment.php    # My appointments
│   ├── settings.php       # Account settings
│   └── ...
│
├── css/                    # Stylesheets
│   ├── main.css
│   ├── index.css
│   └── animations.css
│
├── img/                    # Images and assets
│
├── Screenshots/            # Application screenshots
│
├── connection.php          # Database connection
├── index.html             # Landing page
├── login.php              # Login page
├── signup.php             # Registration page
├── logout.php             # Logout handler
├── create-account.php     # Account creation
│
├── SQL_Database_edoc.sql  # Database schema
├── Dockerfile             # Docker configuration
├── docker-compose.yml     # Docker Compose setup
├── LICENSE                # MIT License
├── SECURITY.md            # Security policy
└── README.md              # This file
```

---

## Default Credentials

| Role | Email | Password |
|------|-------|----------|
| **Admin** | `admin@edoc.com` | `123` |
| **Doctor** | `doctor@edoc.com` | `123` |
| **Patient** | `patient@edoc.com` | `123` |

> **Note:** Change default passwords in production environment for security.

---

## Screenshots

### Landing Page
![Landing Page](Screenshots/Screenshot%20(1).png)

### Admin Dashboard
![Admin Dashboard](Screenshots/Screenshot%20(3).png)

### Doctor Dashboard
![Doctor Dashboard](Screenshots/Screenshot%20(9).png)

### Patient Dashboard
![Patient Dashboard](Screenshots/Screenshot%20(6).png)

---

## Demo Video

Watch the demo video on YouTube: [eDoc Demo](https://youtu.be/mAWHYAHmit4)

---

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## Security

For security concerns, please refer to [SECURITY.md](SECURITY.md).

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Author

**Hashen Udara**
- A Web Solution by Techverse Global

---

<p align="center">
  Made with ❤️ for better healthcare management
</p>
