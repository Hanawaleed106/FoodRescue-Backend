<p align="center">
  <img src="./assets/foodrescue-backend-banner.png" alt="FoodRescue AI Backend Banner" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ASP.NET%20Core-Backend-512BD4?style=for-the-badge&logo=dotnet&logoColor=white">
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white">
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white">
  <img src="https://img.shields.io/badge/JWT-Authentication-000000?style=for-the-badge">
</p>


---

## 📌 Overview

FoodRescue AI is an ASP.NET Core Web API backend designed to connect restaurants, charities, and volunteers through an organized food donation and delivery management system.

The backend handles authentication, authorization, donation workflows, request management, delivery coordination, notifications, and AI service integration.

### User Roles

- **Restaurant:** Creates and manages food donations.
- **Charity:** Browses donations and manages requests.
- **Volunteer:** Handles food pickup and delivery.
- **Admin:** Oversees the platform.
---

## 🔄 How It Works

The platform follows a structured donation lifecycle:

```mermaid
flowchart LR
    A[Restaurant] --> B[Create Donation]
    B --> C[Available]
    C --> D[Charity Requests]
    D --> E[Accepted]
    E --> F[Delivery Created]
    F --> G[Volunteer Pickup]
    G --> H[Delivered]
    H --> I[Notifications]
```

Each donation moves through controlled status transitions to maintain data consistency and ensure proper coordination between users.

---

## ✨ Core Features

### 🔐 Authentication & Authorization
- JWT-based authentication.
- Role-based access control.
- Protected API endpoints.
- User-specific data access.
- Password management.

### 🍱 Donation Management
- Create, update, and cancel donations.
- Browse and filter available donations.
- Manage donation statuses.
- Automatic donation expiration.
- Donation statistics and dashboard data.

### ❤️ Charity & Request Management
- Browse available food donations.
- Submit requests for donations.
- Accept or reject directed requests.
- Manage donation request statuses.
- Automatic delivery creation upon acceptance.

### 🚚 Delivery Management
- Volunteer pickup assignment.
- Delivery status tracking.
- Pickup and delivery updates.
- Controlled delivery state transitions.

### 🔔 Notifications
- Notifications for restaurants and charities.
- Updates when donation requests are accepted or rejected.
- Delivery-related notifications.
- Automatic status-based notifications.

### ⏰ Background Services
- Automatic donation expiration.
- Periodic background processing.
- Keeps expired donations from remaining available.

---

## 🤖 AI Integration

FoodRescue AI integrates three external AI services to support smarter food redistribution.

| AI Service | Port | Responsibility |
|---|---:|---|
| Prediction (P2) | 8001 | Food-related predictions |
| Recommendation (P3) | 8002 | Donation recommendations |
| Route (P4) | 8003 | Delivery route assistance |

### Resilience & Fallback Handling

The backend supports fallback behavior when external AI services are unavailable:

- **Prediction:** Returns a service error when the prediction service is unavailable.
- **Recommendation:** Uses backend fallback recommendations.
- **Route:** Uses a straight-line fallback route.

Mock mode can also be enabled through configuration for testing without external AI services.

---

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Backend | C#, ASP.NET Core Web API |
| Database | Microsoft SQL Server |
| ORM | Entity Framework Core |
| Authentication | JWT |
| API Documentation | Swagger / OpenAPI |
| Background Processing | .NET Background Services |
| Architecture | Controllers, Services, DTOs |
| AI Integration | External AI Services |

---

## 🗄️ Database

The application uses **Microsoft SQL Server** as its primary database.

The database contains the following main entities:

- AppUsers
- Restaurants
- Charities
- Volunteers
- Donations
- DonationRequests
- Deliveries
- Notifications
- Predictions

The complete database creation script is available at:

`Database/FoodRescueDB_Final_Clean.sql`

---

## 📁 Project Structure

```text
FoodRescue-Backend/
│
├── Database/
│   └── FoodRescueDB_Final_Clean.sql
│
├── FoodRescue/
│   ├── Constants/
│   ├── Controllers/
│   ├── DTOs/
│   ├── Data/
│   ├── Extensions/
│   ├── Models/
│   ├── Services/
│   ├── Settings/
│   │
│   ├── Program.cs
│   ├── appsettings.json
│   └── FoodRescue.csproj
│
├── FoodRescue.slnx
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have:

- Visual Studio 2022 or later.
- .NET SDK compatible with the project target framework.
- Microsoft SQL Server.
- SQL Server Management Studio (SSMS).

### 1. Clone the Repository

```bash
git clone https://github.com/Hanawaleed106/FoodRescue-Backend.git
```

### 2. Set Up the Database

1. Open SQL Server Management Studio.
2. Open `Database/FoodRescueDB_Final_Clean.sql`.
3. Execute the entire script.
4. Make sure the `FoodRescueDB` database is created successfully.

### 3. Configure the Connection String

Open the project directory and configure the database connection using User Secrets:

```bash
cd FoodRescue
dotnet user-secrets init
```

Set your connection string:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=FoodRescueDB;Trusted_Connection=True;TrustServerCertificate=True"
```

Configure your JWT signing key:

```bash
dotnet user-secrets set "Jwt:Key" "YOUR_SECURE_SECRET_KEY"
```

Use your own local configuration when running the application.

### 4. Run the Backend

Open `FoodRescue.slnx` in Visual Studio.

Set `FoodRescue` as the startup project and press **F5**.

### 5. Access Swagger

Once the application is running, open:

`https://localhost:7144/swagger`

Swagger provides an interactive interface for exploring and testing the API endpoints.

---

## ⚙️ AI Services Configuration

AI services can be configured through `appsettings.json`.

```json
{
  "AiServices": {
    "UseMockPrediction": false,
    "UseMockRecommendation": false,
    "UseMockRoute": false,
    "PredictionUrl": "http://localhost:8001",
    "RecommendationUrl": "http://localhost:8002",
    "RouteUrl": "http://127.0.0.1:8003"
  }
}
```

To test the backend without running the external AI services, enable the mock options:

```json
{
  "UseMockPrediction": true,
  "UseMockRecommendation": true,
  "UseMockRoute": true
}
```

---

## 📖 API Documentation

The project includes Swagger/OpenAPI documentation.

Through Swagger, developers can explore available endpoints, review request and response models, and test API operations.

**Swagger URL:**

`https://localhost:7144/swagger`

---

## 🎯 Project Goals

- Reduce food waste through organized donation management.
- Connect restaurants with charities efficiently.
- Simplify food collection and delivery coordination.
- Provide secure and reliable backend operations.
- Integrate AI services to support smarter decisions.

---

<div align="center">

### 💚 FoodRescue AI

**Technology for a better, less wasteful world.**

Built with ASP.NET Core.

</div>