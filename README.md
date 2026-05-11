# AutoServe

**Vehicle Service & Fuel Station Management System**

A Java EE web application that streamlines day-to-day operations of a vehicle
service center and an attached fuel station — appointments, mechanic
assignments, service packages, fuel purchases, payments, customer inquiries,
and an admin dashboard.

[![Java CI with Maven](https://github.com/<user>/<repo>/actions/workflows/maven.yml/badge.svg)](./.github/workflows/maven.yml)

---

## Features

- **Customer portal** — sign-up / sign-in, profile management, photo upload.
- **Service appointments** — create, edit, and track vehicle service requests.
- **Service packages** — browse, select, and manage maintenance packages.
- **Mechanic management** — add, update, assign, and remove mechanics.
- **Fuel & item purchases** — purchase fuel and parts; cart and billing.
- **Payments & billing** — record payments and auto-generate bills.
- **Inquiries & feedback** — customers submit inquiries; admins reply.
- **Admin dashboard** — manage users, requests, payments, and ratings.
- **Custom error pages** for `404`, `405`, `ServletException`, `IOException`.

---

## Tech Stack

| Layer            | Technology                                           |
|------------------|------------------------------------------------------|
| Language         | Java 8+                                              |
| Web framework    | Java Servlet 3.1, JSP, JSTL 1.2                      |
| Build / packaging| **Apache Maven** (`war`)                             |
| Persistence      | JDBC + **MySQL 5.7 / 8.x**                           |
| App server       | Apache **Tomcat 9** (any Servlet 3.1 container)      |
| Frontend         | HTML5, CSS3, JavaScript, Bootstrap, Font Awesome     |
| JSON             | Gson, Jackson, org.json                              |
| File uploads     | Apache Commons FileUpload + Commons IO               |
| Testing          | JUnit 4                                              |
| CI               | GitHub Actions (JDK 11, `mvn package`)               |

---

## Architecture

Classic 3-layer MVC over Servlets:

```
JSP / HTML (View)
      │
      ▼
Servlet (Controller)  ──►  Service  ──►  DAO  ──►  MySQL
                                  ▲
                                  └── Model (POJOs)
```

Two feature areas are isolated as self-contained modules:

- `com.oop.packageModule` — service-package browsing and management.
- `com.oop.purchaseItemModule` — fuel-station item purchases.

---

## Project Structure

```
.
├── pom.xml                          # Maven build descriptor
├── README.md
├── .gitignore
├── .github/workflows/maven.yml      # CI pipeline
└── src/main/
    ├── java/com/oop/
    │   ├── DAO/                     # Data Access Objects (JDBC)
    │   ├── database/                # JDBC connection helpers
    │   ├── model/                   # Domain POJOs
    │   ├── service/                 # Service-layer interfaces + impls
    │   ├── servlet/                 # HTTP Servlets (controllers)
    │   ├── packageModule/{dao,model,service,servlet}
    │   └── purchaseItemModule/{dao,model,service,servlet}
    └── webapp/
        ├── WEB-INF/{web.xml, views/}
        ├── META-INF/MANIFEST.MF
        ├── css/  js/  img/  fonts/  sandamali/
        └── *.jsp  *.html            # index.jsp is the entry point
```

---

## Prerequisites

- JDK **8+** (CI uses 11)
- Apache **Maven 3.6+**
- **MySQL Server** 5.7 or 8.x
- Apache **Tomcat 9** (or any Servlet 3.1 container)

---

## Database Setup

1. Start MySQL locally.
2. Create the database:
   ```sql
   CREATE DATABASE vehicleServiceAndFuelStationManagement;
   ```
3. Default JDBC credentials live in
   [`DatabaseInfo.java`](src/main/java/com/oop/database/DatabaseInfo.java):
   ```
   user : root
   pass : root
   url  : jdbc:mysql://localhost:3306/vehicleServiceAndFuelStationManagement?useSSL=false
   ```
   Update the constants if your local MySQL uses different credentials.

> A schema dump is **not bundled** — tables are created manually as referenced
> by the DAO classes (`UserModel`, `AppointmentModel`, `PaymentModel`, etc.).

---

## Build

```bash
mvn clean package
```

Produces `target/vehicleServiceAndFuelStationManagement.war`.

---

## Run

### Tomcat (recommended)
1. Drop the WAR into Tomcat's `webapps/` directory.
2. Start Tomcat: `bin/startup.sh` (Linux/macOS) or `bin\startup.bat` (Windows).
3. Open <http://localhost:8080/vehicleServiceAndFuelStationManagement/>.

### IDEs
- **IntelliJ IDEA** — *File → Open* this folder; configure a Tomcat run
  configuration pointing at the `war` artifact.
- **Eclipse** — *File → Import → Existing Maven Projects*; then
  *Run As → Run on Server*.

---

## Continuous Integration

Every push / pull request to `master` or `main` triggers
[`.github/workflows/maven.yml`](./.github/workflows/maven.yml), which runs
`mvn -B package` on JDK 11 (Temurin).

---

## Contributing

Pull requests are welcome. For major changes please open an issue first to
discuss the proposal.

---

## License

Released for educational purposes. Add a license file (e.g. MIT, Apache-2.0)
before any production use.
