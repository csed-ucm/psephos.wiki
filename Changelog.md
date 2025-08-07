# Changelog

All notable changes to the Psephos University Polling API project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Microservices architecture implementation
- Enhanced WebSocket real-time functionality
- Improved error handling and logging
- Advanced permission system with granular controls

### Changed
- Migrated to microservices-based architecture
- Updated API response formats for better consistency
- Enhanced authentication workflow

### Deprecated
- Legacy monolithic API endpoints (will be removed in v2.0.0)

### Removed
- Deprecated authentication methods

### Fixed
- WebSocket connection stability issues
- Database connection pooling optimizations
- Memory leak in long-running poll sessions

### Security
- Enhanced JWT token validation
- Improved input sanitization
- Updated dependency security patches

## [1.2.3] - 2024-01-15

### Fixed
- Critical security vulnerability in authentication middleware
- Database connection timeout issues
- WebSocket message handling edge cases

### Security
- Updated all dependencies to latest secure versions
- Enhanced rate limiting mechanisms

## [1.2.2] - 2024-01-08

### Fixed
- Poll result aggregation accuracy issues
- Memory optimization for large datasets
- API response time improvements

### Changed
- Enhanced error messaging for better debugging
- Optimized database queries for better performance

## [1.2.1] - 2024-01-02

### Fixed
- WebSocket connection drops during high load
- Poll creation validation edge cases
- User permission inheritance issues

### Added
- Additional logging for troubleshooting
- Health check endpoints for monitoring

## [1.2.0] - 2023-12-20

### Added
- Enhanced permission system with role-based access control
- Bulk operations for poll management
- Advanced filtering and search capabilities
- WebSocket events for real-time poll updates
- Comprehensive API documentation with OpenAPI 3.0

### Changed
- Improved database schema for better performance
- Enhanced error handling with detailed error codes
- Updated authentication flow for better security

### Fixed
- Race conditions in concurrent poll voting
- Memory leaks in long-running WebSocket connections
- Database transaction handling improvements

## [1.1.0] - 2023-11-15

### Added
- WebSocket support for real-time poll updates
- Event streaming for live poll results
- Enhanced authentication with refresh tokens
- Comprehensive permission system
- API rate limiting and throttling

### Changed
- Migrated from SQLite to MongoDB for better scalability
- Updated API response format for consistency
- Enhanced error handling across all endpoints

### Fixed
- Authentication token expiration handling
- Database connection stability issues
- Poll result calculation accuracy

### Security
- Implemented CORS security headers
- Enhanced input validation and sanitization
- Updated all dependencies to secure versions

## [1.0.1] - 2023-10-28

### Fixed
- Critical bug in poll result aggregation
- Authentication middleware stability issues
- Database migration script errors

### Security
- Fixed potential SQL injection vulnerability
- Updated JWT library to address security advisory

## [1.0.0] - 2023-10-15

### Added
- Initial stable release of Psephos University Polling API
- Complete CRUD operations for polls, questions, and options
- User authentication and authorization system
- Account and workspace management
- Group-based permission system
- RESTful API with comprehensive endpoints
- MongoDB integration for data persistence
- JWT-based authentication
- Comprehensive test suite
- Docker containerization support
- API documentation and examples

### Features
- **Poll Management**: Create, read, update, delete polls
- **Question Types**: Multiple choice, single choice, text responses
- **User System**: Registration, login, profile management
- **Workspace System**: Multi-tenant organization support
- **Permission System**: Role-based access control
- **Real-time Updates**: WebSocket support for live poll data
- **Security**: OAuth 2.0 compatible authentication
- **Monitoring**: Health checks and logging
- **Documentation**: Complete API reference and usage guides

### Technical
- **Framework**: FastAPI with Python 3.11+
- **Database**: MongoDB with Motor async driver
- **Authentication**: JWT tokens with refresh mechanism
- **Testing**: Pytest with comprehensive test coverage
- **Deployment**: Docker and docker-compose support
- **Documentation**: OpenAPI 3.0 specification

### API Endpoints
- Authentication: `/auth/login`, `/auth/refresh`, `/auth/logout`
- Polls: `/polls/` (CRUD operations)
- Questions: `/polls/{poll_id}/questions/` (CRUD operations)
- Users: `/users/` (profile management)
- Workspaces: `/workspaces/` (organization management)
- WebSocket: `/ws/` (real-time updates)

---

## Release Notes

### Version Numbering

This project follows [Semantic Versioning](https://semver.org/):
- **MAJOR** version when you make incompatible API changes
- **MINOR** version when you add functionality in a backwards compatible manner
- **PATCH** version when you make backwards compatible bug fixes

### Contributing

When contributing to this project, please:
1. Update this changelog with your changes
2. Follow the format established above
3. Group changes by type (Added, Changed, Fixed, etc.)
4. Include relevant issue numbers or pull request references

### Links
- [GitHub Repository](https://github.com/organization/psephos)
- [API Documentation](https://api.psephos.example.com/docs)
- [Issue Tracker](https://github.com/organization/psephos/issues)
- [Release History](https://github.com/organization/psephos/releases)
