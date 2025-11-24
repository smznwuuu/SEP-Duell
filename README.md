# SEP-Duell

A comprehensive online card battle game platform built with Angular and Spring Boot, featuring real-time duels, card collection, social features, and tournament systems.

## 🎮 Features

### Core Gameplay
- **Card Collection System**: Collect, manage, and view your card collection
- **Deck Building**: Create and customize your battle decks
- **Real-time Duels**: Engage in live card battles with other players
- **Duel History**: Track your past matches and performance
- **Lootbox System**: Unlock new cards through lootboxes
- **SEP TV**: Watch live duels and replays

### Social Features
- **Friend System**: Add friends, manage friend lists, and view friend profiles
- **Chat System**: 
  - Private messaging with friends
  - Group chat functionality
  - Clan-based messaging
- **Clan System**: Join or create clans, participate in clan activities
- **Leaderboard**: Compete for top rankings

### User Management
- **Authentication**: Secure login and registration system
- **Email Verification**: Account verification via email
- **Password Reset**: Recover your account with password reset functionality
- **User Profiles**: Customize and manage your profile
- **Admin Panel**: Administrative tools for user and content management

### Tournament System
- Tournament creation and participation
- Tournament betting system
- Tournament invitations

## 🛠️ Technology Stack

### Frontend
- **Framework**: Angular 17.3
- **UI Libraries**: 
  - PrimeNG 17.18.1
  - PrimeFlex 3.3.0
  - PrimeIcons 7.0.0
- **Additional**: ngx-countdown for timer functionality

### Backend
- **Framework**: Spring Boot 3.2.4
- **Language**: Java 17
- **Database**: MySQL 8.0
- **Security**: Spring Security with JWT authentication
- **Real-time Communication**: WebSocket support
- **Email Service**: Spring Mail integration
- **Additional Libraries**:
  - Lombok
  - Apache Commons CSV
  - OpenCSV

### Infrastructure
- **Containerization**: Docker & Docker Compose
- **Web Server**: Nginx (for frontend)

## 📋 Prerequisites

Before running the application, ensure you have the following installed:

- **Java 17** or higher
- **Node.js** (v18 or higher recommended)
- **npm** or **yarn**
- **Docker** and **Docker Compose**
- **Maven** 3.6+ (or use the included Maven wrapper)

## 🚀 Getting Started

### Using Docker Compose (Recommended)

1. **Clone the repository**
   ```bash
   git clone https://github.com/smznwuuu/SEP-Duell
   cd SEP-Duell
   ```

2. **Start all services**
   ```bash
   docker-compose up --build
   ```

   This will start:
   - MySQL database on port `3307`
   - Backend API on port `8080`
   - Frontend application on port `4200`

3. **Access the application**
   - Frontend: http://localhost:4200
   - Backend API: http://localhost:8080

### Manual Setup

#### Backend Setup

1. **Navigate to the backend directory**
   ```bash
   cd beckend_gruppe_q
   ```

2. **Configure database** (if not using Docker)
   - Update `src/main/resources/application.properties` with your MySQL credentials
   - Ensure MySQL is running and create the database `sep_ss24`

3. **Build and run**
   ```bash
   ./mvnw spring-boot:run
   ```
   Or on Windows:
   ```bash
   mvnw.cmd spring-boot:run
   ```

#### Frontend Setup

1. **Navigate to the frontend directory**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure backend URL**
   - Update the backend URL in `src/app/global.ts` if needed

4. **Start development server**
   ```bash
   npm start
   ```
   The application will be available at http://localhost:4200

## 📁 Project Structure

```
SEP-Duell/
├── Backend/                    # Initial backend project (legacy)
├── beckend_gruppe_q/          # Main backend application
│   ├── src/main/java/         # Java source code
│   ├── src/main/resources/    # Configuration files
│   └── pom.xml                # Maven dependencies
├── frontend/                  # Angular frontend application
│   ├── src/
│   │   ├── app/
│   │   │   ├── component/     # Angular components
│   │   │   ├── service/       # Angular services
│   │   │   ├── model/         # TypeScript models
│   │   │   └── auth-guard/    # Route guards
│   │   └── assets/            # Static assets
│   └── package.json           # Node dependencies
└── docker-compose.yml         # Docker orchestration
```

## 🔧 Configuration

### Backend Configuration

Edit `beckend_gruppe_q/src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/sep_ss24
spring.datasource.username=sep_ss24
spring.datasource.password=SepSS24*
spring.mail.host=smtp.gmail.com
spring.mail.port=587
# ... other configurations
```

### Frontend Configuration

Update `frontend/src/app/global.ts` to configure API endpoints:

```typescript
static backendUrl: string = "http://localhost:8080";
```

## 🧪 Testing

### Backend Tests
```bash
cd beckend_gruppe_q
./mvnw test
```

### Frontend Tests
```bash
cd frontend
npm test
```

## 📝 API Documentation

The backend provides RESTful APIs for:
- User authentication and management
- Card operations (CRUD)
- Deck management
- Duel system
- Friend and clan management
- Chat functionality
- Tournament operations

API endpoints follow REST conventions and use JWT for authentication.

## 🔐 Security

- JWT-based authentication
- Spring Security for authorization
- Role-based access control (User/Admin)
- Password encryption
- Email verification for account activation

## 🌐 Environment Variables

When using Docker Compose, environment variables are configured in `docker-compose.yml`. For local development, update the `application.properties` file accordingly.

## 📦 Building for Production

### Backend
```bash
cd beckend_gruppe_q
./mvnw clean package
```

### Frontend
```bash
cd frontend
npm run build
```

The production build will be in `frontend/dist/`.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is part of a university course (SEP SS24) at the University of Duisburg-Essen.

## 👥 Authors

Group Q - SEP SS24 Project

## 🙏 Acknowledgments

- University of Duisburg-Essen
- Spring Boot and Angular communities

