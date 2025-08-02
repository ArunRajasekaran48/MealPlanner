# MealPlanner

A complete meal planning application built with Spring Boot backend and React frontend, featuring JWT authentication and MySQL database.

## Features

- 🔐 JWT Authentication with user registration and login
- 🍽️ Complete CRUD operations for meal planning
- 📅 Date-based meal organization
- 🎨 Modern, responsive UI with beautiful design
- 🔒 Secure role-based access control
- 📱 Mobile-responsive design

## Tech Stack

### Backend
- **Spring Boot 3.5.4** - Main framework
- **Spring Security** - Authentication and authorization
- **Spring Data JPA** - Database operations
- **MySQL** - Database
- **JWT** - Token-based authentication
- **Maven** - Dependency management

### Frontend
- **React 19** - UI framework
- **React Router** - Client-side routing
- **Axios** - HTTP client
- **React Hook Form** - Form handling
- **React Hot Toast** - Notifications
- **Date-fns** - Date utilities
- **Vite** - Build tool

## Prerequisites

- Java 17 or higher
- Node.js 18 or higher
- MySQL 8.0 or higher
- Maven 3.6 or higher

## Setup Instructions

### 1. Database Setup

1. Install and start MySQL server
2. Create a database (optional - the application will create it automatically):
   ```sql
   CREATE DATABASE mealplanner;
   ```
3. Update database credentials in `backend/src/main/resources/application.properties` if needed:
   ```properties
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   ```

### 2. Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Build the project:
   ```bash
   ./mvnw clean install
   ```

3. Run the Spring Boot application:
   ```bash
   ./mvnw spring-boot:run
   ```

The backend will start on `http://localhost:8080`

### 3. Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

The frontend will start on `http://localhost:5173`

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login

### Meals
- `GET /api/meals` - Get all meals for the authenticated user
- `GET /api/meals/{id}` - Get a specific meal
- `GET /api/meals/date/{date}` - Get meals for a specific date
- `GET /api/meals/range?startDate={date}&endDate={date}` - Get meals for a date range
- `POST /api/meals` - Create a new meal
- `PUT /api/meals/{id}` - Update a meal
- `DELETE /api/meals/{id}` - Delete a meal

## Usage

1. **Registration/Login**: Start by creating an account or logging in
2. **Dashboard**: View and manage your meals on the main dashboard
3. **Add Meals**: Click "Add Meal" to create new meal entries
4. **Edit Meals**: Click the edit button (✏️) on any meal card
5. **Delete Meals**: Click the delete button (🗑️) on any meal card
6. **Date Selection**: Use the date picker to view meals for specific dates

## Project Structure

```
MealPlanner/
├── backend/
│   ├── src/main/java/com/example/backend/
│   │   ├── config/          # Security configuration
│   │   ├── controller/       # REST controllers
│   │   ├── dto/            # Data transfer objects
│   │   ├── entity/         # JPA entities
│   │   ├── repository/     # Data access layer
│   │   └── service/        # Business logic
│   └── src/main/resources/
│       └── application.properties
├── frontend/
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── contexts/       # React contexts
│   │   └── App.jsx         # Main app component
│   └── package.json
└── README.md
```

## Security Features

- JWT token-based authentication
- Password encryption using BCrypt
- Role-based access control (USER role)
- CORS configuration for frontend integration
- Input validation and sanitization

## Database Schema

### Users Table
- `id` (Primary Key)
- `username` (Unique)
- `email` (Unique)
- `password` (Encrypted)
- `role` (USER)

### Meals Table
- `id` (Primary Key)
- `name`
- `description`
- `meal_date`
- `meal_type` (BREAKFAST, LUNCH, DINNER, SNACK)
- `user_id` (Foreign Key)
- `created_at`
- `updated_at`

## Development

### Backend Development
- The application uses Spring Boot's auto-configuration
- JPA entities are automatically mapped to database tables
- JWT tokens are automatically included in requests via the `Authorization` header

### Frontend Development
- React components are modular and reusable
- Authentication state is managed globally via Context API
- Form validation is handled by React Hook Form
- Real-time notifications are provided by React Hot Toast

## Troubleshooting

### Common Issues

1. **Database Connection Error**
   - Ensure MySQL is running
   - Check database credentials in `application.properties`
   - Verify database exists or let the application create it

2. **CORS Error**
   - Ensure backend is running on port 8080
   - Check CORS configuration in `SecurityConfig.java`

3. **JWT Token Issues**
   - Clear browser localStorage
   - Check JWT secret in `application.properties`
   - Verify token expiration settings

4. **Frontend Build Issues**
   - Clear node_modules and reinstall: `rm -rf node_modules && npm install`
   - Check Node.js version compatibility

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License. 