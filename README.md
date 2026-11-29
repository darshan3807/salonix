# Salonix – Salon Appointment Booking & Management System

<p align="center">

  **Discover. Compare. Book.**

  A full-stack web application for salon discovery, service comparison, and online appointment management.

</p>

---

## About the Project

**Salonix** is a web-based salon appointment booking and management system designed to connect customers with salons through a single platform.

Customers can explore salons, compare services and prices, check available appointment slots, and request bookings online. Salon owners can manage their salon profiles, services, operating schedules, and customer appointments. Administrators can manage users, salon listings, appointments, and service categories.

The project aims to make salon discovery and appointment scheduling more convenient, organized, and efficient.

## Key Features

### Customer Module
- Customer registration and login.
- Browse and discover available salons.
- Search salons using keywords and location.
- Filter and sort salon listings.
- Compare multiple salons.
- View salon details, services, prices, and durations.
- Check available appointment slots.
- Book and manage appointments.
- View upcoming appointments and booking history.
- Cancel eligible appointments.
- Receive notifications.
- Manage customer profile.

### Salon Owner Module
- Dedicated salon owner dashboard.
- Manage salon profile and information.
- Configure opening and closing hours.
- Manage working days and break timings.
- Manage salon services and prices.
- View customer appointment requests.
- Accept or reject appointments.
- Update appointment status.
- Receive booking notifications.

### Admin Module
- Dedicated administrator dashboard.
- Manage customer and salon owner accounts.
- Manage salon listings and approval status.
- Monitor appointments.
- Manage service categories.
- View platform statistics.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript |
| Styling | Tailwind CSS |
| Development Tool | Vite |
| Backend | Node.js, Express.js |
| Programming Language | TypeScript |
| Authentication | JSON Web Token (JWT) |
| Password Security | bcrypt |
| Database | MySQL / MariaDB |
| Database Management | XAMPP, phpMyAdmin |
| Database Driver | mysql2 / pg |

## System Architecture

Salonix follows a client-server architecture.

```text
+----------------------------------+
|          FRONTEND                |
|       React + TypeScript         |
|                                  |
| Customer | Salon Owner | Admin   |
+----------------+-----------------+
                 |
                 | REST API
                 |
+----------------v-----------------+
|           BACKEND                |
|       Node.js + Express           |
|                                  |
| Authentication & Authorization  |
| Appointment & Business Logic     |
+----------------+-----------------+
                 |
                 |
+----------------v-----------------+
|         DATABASE LAYER           |
|       MySQL / MariaDB             |
|                                  |
| Users | Salons | Services         |
| Appointments | Notifications      |
+----------------------------------+
```

## Database Structure

The application uses a relational database with the following main tables:

| Table | Description |
|---|---|
| `users` | Stores customer, salon owner, and admin account information. |
| `salons` | Stores salon details, status, and operating schedules. |
| `categories` | Stores salon or service categories. |
| `services` | Stores salon services, prices, and durations. |
| `appointments` | Stores customer appointment details and status. |
| `notifications` | Stores user notifications. |
| `favorites` | Stores saved salon relationships. |

**Database Name:** `salonix_db`

The local database is managed through XAMPP and phpMyAdmin.

## Project Setup and Installation

### Prerequisites

Install the following software:

- [Node.js](https://nodejs.org/)
- npm
- [XAMPP](https://www.apachefriends.org/)
- [Visual Studio Code](https://code.visualstudio.com/)
- A modern web browser

### 1. Clone the Repository

```bash
git clone https://github.com/darshan3807/salonix/
```

Navigate to the project directory:

```bash
cd salonix
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure the Database

1. Open XAMPP Control Panel.
2. Start Apache and MySQL.
3. Open phpMyAdmin:

   `http://localhost/phpmyadmin`

4. Create a database named:

   `salonix_db`

5. Import the MySQL database file:

   `database/salonix_mysql.sql`

If the database already contains your project data, do not drop or recreate it. Back up existing data before importing SQL again.

### 4. Configure Environment Variables

Create a `.env` file in the project root using `.env.example` as a reference.

Example local MySQL configuration:

```env
DB_DRIVER=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=salonix_db
DB_USER=root
DB_PASSWORD=

JWT_SECRET=your_strong_secret_key
```

**Important:**
- Set `DB_PASSWORD` according to your local MySQL configuration.
- Keep it blank only if your local root account has no password.
- Replace the JWT secret with a strong, unique value.
- Preserve any additional environment variables required by the application.
- Never upload your `.env` file or credentials to GitHub.

### 5. Verify Database Connection

Run:

```bash
npm run db:verify
```

This checks the database connection and available database structure, provided the script is configured in the project.

### 6. Start the Application

Run:

```bash
npm run dev
```

Open the local URL displayed in your terminal. The frontend commonly runs at:

`http://localhost:5173`

Keep the development terminal running while using the application.

> Check the project's `package.json` for the exact development command and whether frontend and backend services start together or separately.

## Application Workflow

1. A customer registers or logs in.
2. The customer explores salons and compares services.
3. The customer selects a salon, service, date, and available slot.
4. The customer submits an appointment request.
5. The salon owner receives the booking request.
6. The salon owner accepts or rejects the request.
7. The customer can view the updated appointment status.
8. The administrator manages users, salons, and service categories.

### Appointment Status Flow

```text
          Booking Request
                 |
                 v
              PENDING
              /     \
             /       \
            v         v
       CONFIRMED    REJECTED
            |
            v
        COMPLETED
```

Eligible appointments can also be cancelled according to the application's booking rules.

## Available Development Commands

| Command | Purpose |
|---|---|
| `npm install` | Install project dependencies |
| `npm run dev` | Start the development environment |
| `npm run lint` | Check TypeScript and configured lint rules |
| `npm run build` | Build the application |
| `npm test` | Run the main automated test script |
| `npm run db:verify` | Verify database connectivity and integrity |
| `npx tsx scripts/test_phase4.ts` | Run Phase 4 schedule-management tests |

Run only the scripts available in the current repository's `package.json`.

## Testing

The project includes testing for important application workflows:

- User registration and login.
- Authentication and role-based access.
- Salon discovery and filtering.
- Service management.
- Appointment slot generation.
- Appointment booking.
- Double-booking prevention.
- Appointment acceptance and rejection.
- Appointment cancellation and completion.
- Notifications.
- Salon profile and schedule management.
- Database adapter operations.

A previous development audit reported:
- Main automated tests: **16/16 passed**
- Phase 4 tests: **11/11 passed**

These results were obtained in the AI Studio development workspace, which used PostgreSQL for the automated test run and included MySQL/MariaDB adapter checks. They do not establish that all tests have passed against a local XAMPP MariaDB instance. Run the tests locally before claiming local database test completion.

## Security

Salonix includes security-related mechanisms such as:

- Password hashing using bcrypt.
- JWT-based authentication.
- Role-based access control.
- Protected backend routes.
- Parameterized database queries.
- Server-side validation for important operations.

For production deployment, configure HTTPS, secure environment variables, restricted CORS origins, database backups, and appropriate session/token security.

## Future Enhancements

Possible improvements for future versions include:

- Customer reviews and ratings.
- Appointment rescheduling.
- Favorite salons and saved lists.
- Advanced salon owner analytics.
- Revenue and booking reports.
- Improved notification deep-linking.
- Email and SMS appointment reminders.
- Online payment gateway integration.
- Production cloud deployment.

## Project Purpose

Salonix is developed as an academic full-stack web development project to demonstrate practical implementation of:

- Frontend development.
- Backend API development.
- Relational database management.
- Authentication and authorization.
- Appointment scheduling.
- CRUD operations.
- Software testing and integration.

## Author

**Darshan Mahesh Fulpagar**

Full Stack Developer  
Pune, Maharashtra, India

## License

This project is developed for academic purposes. No open-source license has currently been specified. All rights remain with the project owner(s) unless a license is added to this repository.

---

<p align="center">

  **SALONIX – Discover. Compare. Book.**

</p>
