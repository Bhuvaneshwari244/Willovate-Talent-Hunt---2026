# 🎟️ Smart Offer Slot Booking System

![Hackathon](https://img.shields.io/badge/Hackathon-Willovate%20Talent%20Hunt%202026-blueviolet)
![Frontend](https://img.shields.io/badge/Frontend-React%20%7C%20TypeScript-blue)
![Backend](https://img.shields.io/badge/Backend-.NET%208-purple)
![Database](https://img.shields.io/badge/Database-PostgreSQL-blue)
![Styling](https://img.shields.io/badge/Styling-Tailwind%20CSS-38B2AC)
![License](https://img.shields.io/badge/License-MIT-green)

A full-stack **Smart Offer Slot Booking System** developed for the Willovate Talent Hunt 2026 Hackathon. The application enables businesses to create and manage limited-time promotional offers with specific booking slots, while customers can discover offers, check availability, and reserve slots online.

The platform combines offer management, slot capacity tracking, customer booking, QR-code confirmation, and administrative analytics in one application.

🌐 **Live Application:** [Smart Offer Slot Booking System](https://willovate-talent-hunt-2026.vercel.app/)

---

## 📌 Project Overview

Businesses such as restaurants, gyms, salons, clinics, coaching centers, and activity centers frequently provide limited-time discounts and promotional offers.

Managing these offers manually can make it difficult to track availability, avoid overbooking, and organize customer reservations.

The Smart Offer Slot Booking System provides a centralized platform where:

- Business administrators can create and manage business profiles.
- Administrators can publish promotional offers.
- Each offer can contain multiple bookable time slots.
- Customers can browse available offers.
- Customers can reserve slots based on available capacity.
- Administrators can monitor and update bookings.
- Booking confirmations can include unique references and QR codes.

The application is designed with separate customer-facing and administrator-facing workflows.

## 🎯 Project Objectives

- Develop a complete full-stack offer booking application.
- Provide businesses with tools to manage promotional offers.
- Enable customers to browse and reserve available slots.
- Prevent bookings when an offer or slot is expired or full.
- Maintain accurate booking and capacity information.
- Provide secure administrator authentication.
- Generate QR-code-based booking confirmations.
- Display booking statistics through an administrative dashboard.
- Build a responsive and user-friendly interface.

## ✨ Key Features

### 1. Administrator Authentication

The platform provides an administrator login system.

Features include:

- Email and password-based login.
- JWT-based authentication.
- Secure password hashing using BCrypt.
- Protected administrator functionality.
- Token-based authorization.

**Concepts involved:** Authentication, authorization, JWT, password hashing, and API security.

### 2. Business Profile Management

Administrators can manage business information.

Business profile fields include:

- Business name
- Business type
- Owner name
- Phone number
- Email address
- City and address
- Logo information
- Opening time
- Closing time

Supported business categories include restaurants, gyms, salons, clinics, coaching centers, turfs, and other service-based businesses.

### 3. Offer Creation and Management

Businesses can create promotional offers with configurable details.

Offer information includes:

- Offer title
- Description
- Category
- Original price
- Discounted price
- Discount percentage
- Start date and end date
- Start time and end time
- Total capacity
- Maximum bookings per customer
- Terms and conditions
- Offer status

Administrators can create, update, pause, and manage offers.

### 4. Offer Slot Management

Each offer can contain one or more individual time slots.

Slot information includes:

- Associated offer
- Slot date
- Start time
- End time
- Total capacity
- Booked count
- Available count
- Slot status

Slot statuses include:

- Available
- Full
- Closed
- Expired
- Cancelled

### 5. Public Offer Listing

Customers can browse active offers without accessing the administrator dashboard.

The listing functionality includes:

- Displaying active offers.
- Searching for offers.
- Filtering by business type.
- Filtering by category.
- Filtering by date.
- Filtering by price range.
- Showing only offers with available slots.
- Displaying offer prices and discounts.
- Displaying available booking slots.
- Showing offer expiry countdowns.

### 6. Offer Details

Customers can open an individual offer to view its information.

The offer details include:

- Business name
- Offer title
- Description
- Original price
- Discounted price
- Discount percentage
- Available slots
- Terms and conditions
- Business location
- Booking option

### 7. Customer Booking

Customers can reserve an available offer slot through the booking workflow.

Booking form information includes:

- Customer name
- Phone number
- Email address (optional)
- Selected time slot
- Number of people
- Special note (optional)

The system applies booking validations to help prevent invalid reservations and overbooking.

### 8. Booking Confirmation and QR Codes

After a successful booking, the application provides a booking confirmation.

Confirmation information includes:

- Unique booking reference
- Offer name
- Business name
- Selected slot date and time
- Customer name
- Booking status
- QR code

The project uses the QRCoder library for QR code generation.

### 9. Booking Management

Administrators can view customer bookings and manage their status.

Supported booking statuses include:

- Pending
- Confirmed
- Completed
- Cancelled
- No Show

### 10. Administrator Dashboard

The dashboard provides an overview of business and booking activity.

Dashboard metrics include:

- Total offers
- Active offers
- Total bookings
- Today's bookings
- Total capacity
- Booked seats
- Available seats
- Conversion rate

The dashboard also includes a recent bookings view.

### 11. Additional Features

The project includes several additional capabilities:

- QR code generation for bookings.
- Countdown timers for offer expiry.
- Responsive mobile-first interface.
- Dark and light theme switching with persistence.
- Booking export to CSV.
- Mock notification logs.
- Advanced search and filtering.
- Conversion rate analytics.
- Form validation and error handling.

Coupon code support is also documented as infrastructure-ready.

---

## 🛠️ Technology Stack

### Frontend Technologies

| Technology | Purpose |
|---|---|
| React 18 | Component-based user interface |
| TypeScript | Type-safe frontend development |
| Vite | Frontend development server and build tool |
| Tailwind CSS | Responsive and utility-based styling |
| React Context | Shared application state, including authentication and theme |
| Recharts | Dashboard data visualization |

### Backend Technologies

| Technology | Purpose |
|---|---|
| .NET 8 | Backend application framework |
| ASP.NET Core Web API | Building HTTP API endpoints |
| C# | Backend programming language |
| Entity Framework Core | Object-relational mapping and database operations |
| JWT Bearer Authentication | Secure API access |
| BCrypt | Password hashing |
| Dependency Injection | Managing application dependencies |
| Swagger/OpenAPI | API documentation and testing |

### Database and Supporting Libraries

| Technology | Purpose |
|---|---|
| PostgreSQL | Relational database |
| QRCoder | QR code generation |
| CSV Export | Exporting booking information |
| LocalStorage | Persisting selected frontend preferences and authentication state |

---

## 🧠 Important Concepts Explained

### 1. Full Stack Development

Full Stack Development involves building both the frontend and backend of an application.

- Frontend handles the user interface and interactions.
- Backend handles business logic and API requests.
- Database stores and manages application information.

**Application in this project:** React provides the customer and administrator interfaces, while ASP.NET Core Web API processes requests and PostgreSQL stores the application data.

### 2. React

React is a JavaScript library used to build reusable and interactive user interfaces.

It organizes an application into independent components.

Example:

```tsx
function OfferCard() {
    return (
        <div>
            <h2>Special Gym Offer</h2>
            <p>Book your available slot today.</p>
        </div>
    );
}
```

**Application in this project:** Building reusable offer cards, booking forms, dashboards, navigation components, and other interface elements.

### 3. TypeScript

TypeScript is a programming language built on JavaScript that introduces static typing.

Example:

```typescript
interface Offer {
    id: number;
    title: string;
    originalPrice: number;
    offerPrice: number;
    status: string;
}
```

**Benefits:**
- Detects many errors during development.
- Improves code readability.
- Supports better IDE assistance.
- Makes larger applications easier to maintain.

### 4. Vite

Vite is a frontend development and build tool.

It provides a fast development server and an optimized production build.

Common commands:

```bash
npm run dev
npm run build
```

**Application in this project:** Running and building the React frontend.

### 5. Tailwind CSS

Tailwind CSS is a utility-first CSS framework.

It provides predefined classes for styling HTML elements.

Example:

```html
<div class="rounded-xl bg-white p-6 shadow-md">
    <h2 class="text-xl font-bold">
        Available Offers
    </h2>
</div>
```

**Application in this project:** Creating responsive layouts, offer cards, dashboards, forms, and theme-based styling.

### 6. ASP.NET Core Web API

ASP.NET Core is a framework for building web applications and HTTP APIs using .NET.

Example:

```csharp
[ApiController]
[Route("api/[controller]")]
public class OffersController : ControllerBase
{
    [HttpGet]
    public IActionResult GetOffers()
    {
        return Ok();
    }
}
```

**Application in this project:** Handling administrator authentication, business profiles, offers, slots, bookings, and dashboard requests.

### 7. REST API

A REST API enables communication between frontend and backend applications through HTTP requests.

| HTTP Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data | Get active offers |
| POST | Create data | Create a booking |
| PUT | Update data | Update booking status |
| DELETE | Delete data | Remove an offer |

**Application in this project:** React communicates with the .NET backend through API endpoints.

### 8. Entity Framework Core

Entity Framework Core is an Object-Relational Mapper (ORM) for .NET.

It allows developers to work with database records using C# objects instead of writing every database operation manually.

Example:

```csharp
var offers = await _context.Offers.ToListAsync();
```

**Application in this project:** Managing database entities, relationships, queries, and migrations.

### 9. PostgreSQL

PostgreSQL is an open-source relational database management system.

It stores structured information in tables with relationships.

**Application in this project:** Storing users, businesses, offers, offer slots, and bookings.

### 10. JWT Authentication

JSON Web Tokens provide a way to represent authenticated user information between a client and server.

Typical authentication flow:

1. Administrator submits login credentials.
2. Backend validates the credentials.
3. Backend generates a JWT.
4. Frontend stores the authentication token according to the application's authentication design.
5. Protected API requests include the token.
6. Backend validates the token before granting access.

**Application in this project:** Protecting administrator-only operations.

### 11. BCrypt Password Hashing

BCrypt is a password-hashing algorithm designed for securely storing password hashes.

Instead of storing plain-text passwords, the application stores hashed password values.

**Application in this project:** Protecting administrator account credentials.

### 12. QR Code Generation

A QR code is a machine-readable two-dimensional barcode.

**Application in this project:** Generating a QR code associated with a booking confirmation and its reference information.

### 13. Clean Architecture

Clean Architecture organizes application code into layers with separate responsibilities.

The documented backend structure includes:

- API layer: Controllers and application entry point.
- Core layer: Entities, DTOs, interfaces, and services.
- Infrastructure layer: Database context, data access, and repositories.

**Benefits:**
- Separation of concerns.
- Better maintainability.
- Easier testing.
- Reduced coupling.
- Easier extension of application functionality.

### 14. Dependency Injection

Dependency Injection is a design pattern in which required services are provided to a class instead of being created directly inside it.

**Application in this project:** Managing services, repositories, and database-related dependencies in the .NET backend.

### 15. Responsive Web Design

Responsive web design allows an application to adapt to different screen sizes.

**Application in this project:** Supporting customers and administrators using desktops, tablets, and mobile devices.

---

## 🏗️ Application Architecture

The application follows a frontend-and-backend architecture.

```text
                   USERS
                     |
          +----------+----------+
          |                     |
          v                     v
    CUSTOMER PORTAL       ADMIN PORTAL
          |                     |
          +----------+----------+
                     |
                     v
              REACT FRONTEND
           TypeScript + Vite
                     |
                     v
                REST APIs
                     |
                     v
           ASP.NET CORE WEB API
                     |
          +----------+----------+
          |          |          |
          v          v          v
      CONTROLLERS  SERVICES  AUTHENTICATION
          |          |          |
          +----------+----------+
                     |
                     v
             ENTITY FRAMEWORK CORE
                     |
                     v
                POSTGRESQL
                     |
          +----------+----------+
          |          |          |
          v          v          v
        USERS    BUSINESSES   OFFERS
                                |
                                v
                           OFFER SLOTS
                                |
                                v
                             BOOKINGS
```

## 🔄 Application Workflow

### Administrator Workflow

1. Administrator logs in.
2. Administrator accesses the dashboard.
3. Administrator creates or updates a business profile.
4. Administrator creates an offer.
5. Administrator defines one or more booking slots.
6. Administrator publishes the offer.
7. Administrator monitors customer bookings.
8. Administrator updates booking statuses.

### Customer Workflow

1. Customer opens the public offer listing page.
2. Customer searches or filters available offers.
3. Customer selects an offer.
4. Customer reviews the offer details.
5. Customer chooses an available slot.
6. Customer enters booking information.
7. Backend validates the booking.
8. Customer receives a booking confirmation with a reference and QR code.

---

## 🗄️ Database Design

The project uses PostgreSQL with the following main entities:

| Table | Purpose |
|---|---|
| Users | Stores administrator account information |
| Businesses | Stores business profile information |
| Offers | Stores promotional offer details |
| OfferSlots | Stores individual time slots and their capacity |
| Bookings | Stores customer reservations |

### Database Relationships

```text
USERS
  |
  | Administrator manages
  |
  v
BUSINESSES
  |
  | One business can have multiple offers
  |
  v
OFFERS
  |
  | One offer can have multiple slots
  |
  v
OFFER SLOTS
  |
  | Slots can have multiple bookings
  |
  v
BOOKINGS
```

The actual database schema and relationships are documented in the repository's `docs/DATABASE_SCHEMA.md` file.

## 📏 Business Logic and Validation

The application implements important booking rules to maintain consistency.

| Business Rule | Purpose |
|---|---|
| Offer price must be lower than original price | Ensures valid discounts |
| Expired offers cannot be booked | Prevents invalid reservations |
| Full slots cannot accept new bookings | Prevents overbooking |
| Booked count increases after booking | Maintains capacity information |
| Booking reference must be unique | Identifies individual bookings |
| Customer booking limit is enforced | Restricts repeated reservations |
| Cancelled or expired offers are excluded from public listings | Keeps offer listings relevant |

### Offer Status

- Draft
- Active
- Paused
- Expired
- Cancelled

### Slot Status

- Available
- Full
- Closed
- Expired
- Cancelled

### Booking Status

- Pending
- Confirmed
- Completed
- Cancelled
- No Show

---

## 📡 API Overview

The backend exposes REST API endpoints for the main application modules.

| Module | Method | Endpoint |
|---|---|---|
| Authentication | POST | `/api/auth/login` |
| Authentication | POST | `/api/auth/register` |
| Business | POST | `/api/business` |
| Business | GET | `/api/business` |
| Business | PUT | `/api/business/{id}` |
| Offers | POST | `/api/offers` |
| Offers | GET | `/api/offers` |
| Offers | GET | `/api/offers/{id}` |
| Offers | PUT | `/api/offers/{id}` |
| Offers | DELETE | `/api/offers/{id}` |
| Slots | POST | `/api/slots` |
| Slots | GET | `/api/slots` |
| Slots | PUT | `/api/slots/{id}` |
| Slots | DELETE | `/api/slots/{id}` |
| Bookings | POST | `/api/bookings` |
| Bookings | GET | `/api/bookings` |
| Bookings | GET | `/api/bookings/{id}` |
| Bookings | PUT | `/api/bookings/{id}/status` |
| Dashboard | GET | `/api/dashboard/summary` |

The complete API documentation is available through Swagger/OpenAPI.

## 📊 Dashboard Analytics

The administrative dashboard provides a summary of offer and booking activity.

Important metrics include:

- Total offers.
- Active offers.
- Total bookings.
- Today's bookings.
- Total seat capacity.
- Booked seats.
- Available seats.
- Conversion rate.

These metrics help administrators understand business performance and customer engagement.

---

## 📂 Repository Structure

```text
Willovate-Talent-Hunt---2026/
│
├── backend/
│   ├── API/
│   │   └── Controllers and application entry point
│   │
│   ├── Core/
│   │   └── Entities, DTOs, interfaces, and services
│   │
│   └── Infrastructure/
│       └── Database, repositories, and DbContext
│
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── services/
│       ├── context/
│       └── types/
│
├── docs/
│   └── Screenshots and supporting documentation
│
├── .env.example
├── .gitignore
├── HACKATHON_REQUIREMENTS.md
├── HACKATHON_SUBMISSION.md
├── README.md
└── video.mp4
```

## 🚀 Getting Started

### Prerequisites

Install the following tools before setting up the application:

- Node.js 18 or later
- npm
- .NET 8 SDK
- PostgreSQL 14 or later
- Visual Studio Code or Visual Studio
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/Willovate-Talent-Hunt---2026.git
```

### 2. Navigate to the Project

```bash
cd Willovate-Talent-Hunt---2026
```

### 3. Backend Setup

Navigate to the backend API directory:

```bash
cd backend/API
```

Restore the .NET dependencies:

```bash
dotnet restore
```

### 4. Configure PostgreSQL

Create a PostgreSQL database:

```sql
CREATE DATABASE smartoffer;
```

Configure the database connection string in the backend configuration.

Example:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=smartoffer;Username=postgres;Password=yourpassword"
  }
}
```

Replace the example credentials with your local PostgreSQL credentials.

### 5. Apply Database Migrations

If the project does not already contain the initial migration, create it:

```bash
dotnet ef migrations add InitialCreate
```

Apply migrations:

```bash
dotnet ef database update
```

### 6. Run the Backend

```bash
dotnet run
```

The documented backend address is:

```text
https://localhost:7001
```

Swagger API documentation:

```text
https://localhost:7001/swagger
```

### 7. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file inside the frontend directory.

Configure the backend API URL:

```env
VITE_API_BASE_URL=https://localhost:7001/api
```

### 8. Start the Frontend

```bash
npm run dev
```

The frontend development server runs at:

```text
http://localhost:5173
```

Open the address in your browser to use the application.

**Configuration note:** Follow the repository's setup documentation and actual migration files when configuring a fresh environment. Do not create duplicate migrations if the initial database migration is already included.

---

## 📱 Application Screens

The application includes customer-facing and administrator-facing screens.

### Public Screens

1. Public offer listing.
2. Offer detail page.
3. Booking form.
4. Booking confirmation with QR code.

### Administrator Screens

1. Administrator login.
2. Dashboard.
3. Create offer.
4. Manage offers.
5. Manage bookings.
6. Business profile management.

Screenshots are maintained in the repository's `docs/screenshots/` directory.

## 🌙 User Interface Enhancements

The application includes additional interface improvements:

- Responsive mobile-first layout.
- Dark and light theme switching.
- Theme preference persistence.
- Loading states.
- Toast notifications.
- Search and filter controls.
- Form validation.
- Consistent navigation.
- User-friendly error feedback.

## 🧪 Testing and Validation

Important scenarios for testing the application include:

- Administrator login with valid credentials.
- Rejection of invalid login credentials.
- Creation and modification of business profiles.
- Creation and management of offers.
- Slot availability and capacity calculations.
- Rejection of bookings for expired offers.
- Rejection of bookings when a slot is full.
- Enforcement of booking limits.
- Generation of unique booking references.
- Updating booking statuses.
- QR code generation.
- CSV export.
- Responsive behavior on different screen sizes.

## 🚀 Deployment

The frontend is associated with a Vercel deployment.

**Live application:** [https://willovate-talent-hunt-2026.vercel.app/](https://willovate-talent-hunt-2026.vercel.app/)

For a complete production deployment:

- Deploy the .NET 8 backend to a suitable .NET hosting platform.
- Configure a production PostgreSQL database.
- Set the production connection string using secure environment configuration.
- Configure CORS for the frontend domain.
- Update the frontend API base URL.
- Deploy the React frontend to Vercel or another suitable hosting platform.
- Configure secrets and authentication settings securely.

## 🔐 Security Considerations

The application uses JWT authentication and BCrypt password hashing.

For a production environment, additional precautions include:

- Never commit real passwords or API secrets.
- Change all default administrator credentials.
- Use HTTPS.
- Keep database credentials in secure environment variables.
- Validate user input on both frontend and backend.
- Protect administrator-only API routes.
- Configure appropriate CORS policies.
- Avoid exposing sensitive information in application logs.
- Apply appropriate database permissions.

## 🎓 Learning Outcomes

This project provided practical exposure to:

- Full Stack Web Development.
- React component-based development.
- TypeScript and type safety.
- Vite development and build workflows.
- Tailwind CSS and responsive UI design.
- C# and ASP.NET Core Web API.
- REST API development and integration.
- Entity Framework Core.
- PostgreSQL database design.
- JWT authentication and authorization.
- Password hashing using BCrypt.
- Clean Architecture and separation of concerns.
- Repository Pattern and Dependency Injection.
- QR code generation.
- Booking and capacity management.
- Dashboard analytics.
- Application setup and deployment concepts.
- Hackathon-based problem solving.

## 🏆 Hackathon Information

- **Event:** Willovate Talent Hunt 2026
- **Project:** Smart Offer Slot Booking System
- **Project Category:** Full Stack Development
- **Frontend:** React, TypeScript, Vite, Tailwind CSS
- **Backend:** .NET 8 Web API
- **Database:** PostgreSQL
- **API Documentation:** Swagger/OpenAPI

The project was developed to address the hackathon problem statement of enabling businesses to create limited-time offers and allowing customers to reserve available booking slots online.

## 🔮 Future Enhancements

Potential improvements include:

- Real email and SMS booking notifications.
- Payment gateway integration.
- Advanced customer booking history.
- Automated waitlist management.
- Calendar synchronization.
- Coupon and promotional code redemption.
- Customer account management.
- Advanced business analytics.
- Automated test coverage.
- Enhanced booking cancellation and refund workflows.

## 👩‍💻 Author

**Bhuvaneshwari Rebba**

GitHub: [Bhuvaneshwari244](https://github.com/Bhuvaneshwari244)

## 📜 License

This project specifies the MIT License.

---

⭐ If you find this project interesting, feel free to explore the repository and try the live application!
