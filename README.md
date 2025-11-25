# Exportacion Panelera

A secure, full-featured Java Swing desktop application for managing exportation and delivery processes in the panela (unrefined whole cane sugar) industry.

[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://www.oracle.com/java/)
[![Maven](https://img.shields.io/badge/Maven-3.6+-blue.svg)](https://maven.apache.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Table of Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Requirements](#requirements)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Configuration](#configuration)
- [Database Setup](#database-setup)
- [Usage](#usage)
- [Security](#security)
- [Architecture](#architecture)
- [Development](#development)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Features

### Core Functionality
- **Exportation Management** - Track and manage exportation processes
- **Delivery Management** - Monitor and control delivery operations
- **User Authentication** - Secure login system with session management
- **Data Persistence** - MySQL database with connection pooling (HikariCP)
- **Database Migrations** - Version-controlled schema management with Flyway

### Security Features
- **BCrypt Password Hashing** - Industry-standard password protection with salt
- **AES-256-GCM Encryption** - Military-grade encryption for sensitive data
- **Rate Limiting** - Protection against brute force attacks (5 attempts / 15 minutes)
- **Account Lockout** - Automatic lockout after failed login attempts
- **Password Policy** - Enforced password complexity requirements
- **Session Management** - Secure token-based sessions with configurable timeout
- **Input Validation** - Comprehensive validation and XSS sanitization

### Additional Features
- **Internationalization (i18n)** - Multi-language support
- **Logging** - SLF4J with Logback for comprehensive logging
- **Modern UI** - Swing-based interface with custom styling
- **Configuration Management** - Externalized configuration with application.properties

## Screenshots

The application includes:
- Sign-in form with secure authentication
- Main dashboard with navigation
- Exportation management interface
- Delivery tracking system

## Requirements

### System Requirements
- **Java**: JDK 21 or higher
- **Maven**: 3.6 or higher
- **Database**: MySQL 8.0 or higher
- **Operating System**: Windows, macOS, or Linux

### Database Configuration
- MySQL Server running on `localhost:3308` (configurable)
- Database name: `exportation_panelera`
- User with appropriate permissions

## Quick Start

```bash
# Clone the repository
git clone https://github.com/eatman21/Exportation_Panelera_2.git
cd Exportation_Panelera_2

# Build the project
mvn clean package

# Run the application
java -jar target/exportation-panelera-1.0-SNAPSHOT-jar-with-dependencies.jar
```

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/eatman21/Exportation_Panelera_2.git
cd Exportation_Panelera_2
```

### Step 2: Configure Database

1. Create MySQL database:
```sql
CREATE DATABASE exportation_panelera CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

2. Update database configuration in `pom.xml` (for Flyway migrations):
```xml
<configuration>
    <url>jdbc:mysql://localhost:3308/exportation_panelera</url>
    <user>your_username</user>
    <password>your_password</password>
</configuration>
```

3. Run database migrations:
```bash
mvn flyway:migrate
```

### Step 3: Configure Application

1. Create/update `src/main/resources/application.properties`:
```properties
# Encryption Configuration (CHANGE IN PRODUCTION!)
encryption.key=YourSecureUniqueKey2024!

# Security Settings
security.encryption.enabled=true
security.password.min.length=8
session.timeout=30
```

2. Create initial admin user (run SQL script):
```bash
mysql -u root -p exportation_panelera < setup_admin_user.sql
```

### Step 4: Build and Run

```bash
# Clean and build
mvn clean package

# Run the application
java -jar target/exportation-panelera-1.0-SNAPSHOT-jar-with-dependencies.jar
```

## Configuration

### Application Properties

The application uses `src/main/resources/application.properties` for configuration:

```properties
# Application Information
app.name=Exportacion Panelera
app.version=1.0.0

# Encryption Configuration
# IMPORTANT: Change this to a secure, unique value in production
encryption.key=ExportPaneleraSecure2024Key!

# Security Settings
security.encryption.enabled=true
security.password.min.length=8
security.password.require.uppercase=true
security.password.require.lowercase=true
security.password.require.numbers=true
security.password.require.special=true

# Session Management
session.timeout=30

# Rate Limiting
security.ratelimit.max.attempts=5
security.ratelimit.window.minutes=15
```

### Database Configuration

Database connection is configured via HikariCP. Create `src/main/resources/hikari.properties`:

```properties
jdbcUrl=jdbc:mysql://localhost:3308/exportation_panelera
username=your_username
password=your_password
dataSource.cachePrepStmts=true
dataSource.prepStmtCacheSize=250
dataSource.prepStmtCacheSqlLimit=2048
```

## Database Setup

### Flyway Migrations

The project uses Flyway for database schema versioning:

```bash
# Run all pending migrations
mvn flyway:migrate

# Check migration status
mvn flyway:info

# Repair migration history (if needed)
mvn flyway:repair

# Clean database (WARNING: deletes all data)
mvn flyway:clean
```

### Migration Files

Migrations are located in `src/main/resources/db/migration/`:
- `V1__create_users_table.sql` - User authentication table
- `V2__create_exportations_table.sql` - Exportation data
- `V3__create_deliveries_table.sql` - Delivery tracking

### Manual Setup

Alternatively, use the provided SQL scripts:
- `QUICK_SETUP.sql` - Quick database setup
- `setup_admin_user.sql` - Create admin user
- `FIX_DATABASE_SCHEMA.sql` - Schema fixes

## Usage

### First Time Setup

1. **Launch the application**
   ```bash
   java -jar target/exportation-panelera-1.0-SNAPSHOT-jar-with-dependencies.jar
   ```

2. **Sign in** with admin credentials (set during database setup)

3. **Application Flow**:
   ```
   Sign In → Main View → Exportation/Delivery Management
   ```

### Default Credentials

If using the setup scripts, default admin credentials are:
- **Username**: `admin`
- **Password**: `admin123`

**IMPORTANT**: Change these credentials immediately after first login!

### Main Features

#### Exportation Management
- Create new exportation records
- Track exportation status
- Update exportation information
- View exportation history

#### Delivery Management
- Create delivery records
- Monitor delivery status
- Update delivery information
- Track delivery history

#### User Management
- Create new user accounts
- Change passwords
- View active sessions
- Monitor login attempts

## Security

### Authentication & Authorization

- **Password Hashing**: BCrypt with work factor of 12
- **Session Tokens**: 256-bit random tokens
- **Session Timeout**: Configurable (default: 30 minutes)
- **Rate Limiting**: 5 failed attempts per 15 minutes
- **Account Lockout**: Automatic lockout after rate limit exceeded

### Encryption

- **Algorithm**: AES-256-GCM (Galois/Counter Mode)
- **Key Derivation**: PBKDF2 with 65,536 iterations
- **IV**: Random 12-byte IV for each encryption
- **Authentication**: 128-bit authentication tag

### Password Policy

Default requirements (configurable):
- Minimum 8 characters
- At least one uppercase letter
- At least one lowercase letter
- At least one number
- At least one special character
- Not a common password
- Cannot contain username

### Security Best Practices

1. **Change default encryption key** in production
2. **Use environment variables** for sensitive configuration
3. **Enable HTTPS** for network communication (if applicable)
4. **Regular security audits** of the codebase
5. **Keep dependencies updated** to patch vulnerabilities
6. **Monitor logs** for suspicious activity
7. **Never commit** sensitive data to version control

## Architecture

### Project Structure

```
Exportation_Panelera_2/
├── src/
│   ├── main/
│   │   ├── java/exportation_panelera/
│   │   │   ├── config/           # Configuration management
│   │   │   ├── controller/       # Business logic controllers
│   │   │   ├── dao/              # Data Access Objects
│   │   │   ├── db/               # Database utilities
│   │   │   ├── exception/        # Custom exceptions
│   │   │   ├── Model/            # Data models and DTOs
│   │   │   ├── security/         # Security components
│   │   │   ├── service/          # Service layer
│   │   │   ├── util/             # Utility classes
│   │   │   ├── View/             # Swing UI components
│   │   │   └── Exportation_Panelera.java  # Main entry point
│   │   └── resources/
│   │       ├── db/migration/     # Flyway migration scripts
│   │       ├── i18n/             # Internationalization files
│   │       ├── application.properties
│   │       └── logback.xml       # Logging configuration
│   └── test/                     # Unit and integration tests
├── pom.xml                       # Maven configuration
└── README.md                     # This file
```

### Design Patterns

- **MVC Pattern**: Model-View-Controller architecture
- **DAO Pattern**: Data access abstraction
- **Service Layer**: Business logic separation
- **Singleton**: For shared services (AuthenticationService)
- **Factory**: For object creation (database connections)

### Technology Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| Language | Java | 21 |
| Build Tool | Maven | 3.x |
| GUI Framework | Swing | Built-in |
| Database | MySQL | 8.0.33 |
| Connection Pool | HikariCP | 5.1.0 |
| Migrations | Flyway | 10.1.0 |
| Password Hashing | BCrypt | 0.4 |
| Logging | SLF4J + Logback | 2.0.9 / 1.4.14 |
| Testing | JUnit + Mockito | 4.13.2 / 5.11.0 |
| Date Picker | JCalendar | 1.4 |

## Development

### Building from Source

```bash
# Clone repository
git clone https://github.com/eatman21/Exportation_Panelera_2.git
cd Exportation_Panelera_2

# Install dependencies and build
mvn clean install

# Run tests
mvn test

# Package application
mvn package
```

### IDE Setup

#### NetBeans (Recommended)

1. Open NetBeans
2. File → Open Project
3. Select the `Exportation_Panelera_2` directory
4. Right-click project → Clean and Build
5. Right-click project → Run

#### IntelliJ IDEA

1. Open IntelliJ IDEA
2. File → Open
3. Select the `pom.xml` file
4. Configure JDK 21
5. Run `Exportation_Panelera.java`

#### Eclipse

1. Open Eclipse
2. File → Import → Maven → Existing Maven Projects
3. Select the project directory
4. Configure JDK 21
5. Run as Java Application

### Development Guidelines

- Follow Java naming conventions
- Write unit tests for new features
- Document public APIs with Javadoc
- Use SLF4J for logging (not System.out)
- Handle exceptions appropriately
- Validate all user input
- Never log sensitive data

## Testing

### Running Tests

```bash
# Run all tests
mvn test

# Run specific test class
mvn test -Dtest=UserDAOTest

# Run tests with coverage
mvn clean test jacoco:report

# Skip tests during build
mvn package -DskipTests
```

### Test Coverage

The project includes tests for:
- DAO layer (UserDAO, DeliveryDAO)
- Utilities (Encoder, Validacion)
- Controllers
- Security components

### Manual Testing

See `TEST_CONNECTION.md` for manual testing procedures.

## Troubleshooting

### Common Issues

#### Application shows wrong form on startup

**Solution**: Ensure you're running the project (not a specific file):
```bash
mvn clean package
java -jar target/exportation-panelera-1.0-SNAPSHOT-jar-with-dependencies.jar
```

#### Database connection errors

**Solution**:
1. Verify MySQL is running on port 3308
2. Check database credentials in configuration
3. Ensure database `exportation_panelera` exists
4. Run migrations: `mvn flyway:migrate`

#### Class not found errors

**Solution**: Clean and rebuild:
```bash
mvn clean compile
```

#### Rate limit errors on login

**Solution**: Wait 15 minutes or check `RateLimiter` configuration

#### Password policy violations

**Solution**: Ensure password meets requirements:
- Minimum 8 characters
- Contains uppercase, lowercase, numbers, and special characters

### Getting Help

1. Check the [Troubleshooting](#troubleshooting) section
2. Review documentation files:
   - `HOW_TO_RUN.md` - Detailed run instructions
   - `SECURITY_IMPROVEMENTS.md` - Security details
   - `IMPROVEMENTS_SUMMARY.md` - Feature overview
   - `FIRST_TIME_SETUP.md` - Setup guide
3. Check the logs in the `logs/` directory
4. Open an issue on GitHub

## Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Contribution Guidelines

- Write clear commit messages
- Add tests for new features
- Update documentation as needed
- Follow existing code style
- Ensure all tests pass before submitting PR

## Documentation

Additional documentation is available:

- **[HOW_TO_RUN.md](HOW_TO_RUN.md)** - Detailed instructions for running the application
- **[SECURITY_IMPROVEMENTS.md](SECURITY_IMPROVEMENTS.md)** - Security features and best practices
- **[IMPROVEMENTS_SUMMARY.md](IMPROVEMENTS_SUMMARY.md)** - Summary of recent improvements
- **[IMPROVEMENT_ROADMAP.md](IMPROVEMENT_ROADMAP.md)** - Future planned features
- **[FIRST_TIME_SETUP.md](FIRST_TIME_SETUP.md)** - First-time setup guide
- **[BUILD_FIX.md](BUILD_FIX.md)** - Build troubleshooting

## Roadmap

Planned future improvements:

- [ ] Role-Based Access Control (RBAC)
- [ ] Audit logging for security events
- [ ] Password reset functionality
- [ ] Email notifications
- [ ] Two-factor authentication (2FA)
- [ ] REST API for integrations
- [ ] Web-based interface
- [ ] Export to PDF/Excel
- [ ] Advanced reporting
- [ ] Mobile application

See [IMPROVEMENT_ROADMAP.md](IMPROVEMENT_ROADMAP.md) for details.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024 eatman21

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

[See LICENSE file for full text]
```

## Acknowledgments

- Built with Java 21 and Swing
- Secured with BCrypt and AES-256-GCM
- Database migrations powered by Flyway
- Connection pooling by HikariCP
- Logging by SLF4J and Logback

## Support

For support and questions:

- **Issues**: [GitHub Issues](https://github.com/eatman21/Exportation_Panelera_2/issues)
- **Documentation**: See the `docs/` directory and `.md` files in the root
- **Email**: [Contact repository owner]

## Version History

### Version 2.0 (November 2025)

**Added:**
- Java 21 upgrade
- Enhanced security features (rate limiting, password policy, session management)
- Service layer architecture
- Database migration framework (Flyway)
- Custom exception hierarchy
- Improved logging and error handling

**Changed:**
- Updated all dependencies to latest stable versions
- Removed duplicate legacy code
- Enhanced UI with better styling

**Security:**
- BCrypt password hashing
- AES-256-GCM encryption
- Rate limiting (5 attempts / 15 minutes)
- Account lockout mechanism
- Session management with secure tokens

---

**Last Updated**: November 25, 2025
**Version**: 2.0
**Maintained by**: [eatman21](https://github.com/eatman21)
