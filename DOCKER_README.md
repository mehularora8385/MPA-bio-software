# MPA Biometric Verification System - Docker Deployment Guide

## Overview

The MPA Biometric Verification System is a comprehensive solution for managing biometric verification processes across multiple examination centers. This document provides detailed instructions for deploying the system using Docker and Docker Compose.

## System Architecture

The system consists of the following components:

- **Frontend Application**: React 19 + Tailwind CSS
- **Backend Server**: Express.js + tRPC
- **Database**: MySQL 8.0
- **Cache Layer**: Redis 7
- **Reverse Proxy**: Nginx (optional, for production)

## Prerequisites

Before deploying the system, ensure you have the following installed:

- Docker (version 20.10 or higher)
- Docker Compose (version 2.0 or higher)
- Git
- A GitHub account with repository access

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/mehularora8385/MPA-bio-software.git
cd MPA-bio-software
```

### 2. Environment Configuration

Copy the environment template and configure your settings:

```bash
cp .env.example .env
```

Edit `.env` with your specific configuration:

```env
# Database
MYSQL_ROOT_PASSWORD=your_root_password
MYSQL_DATABASE=mpa_biometric
MYSQL_USER=biometric_user
MYSQL_PASSWORD=your_db_password

# Application
NODE_ENV=production
JWT_SECRET=your_jwt_secret_key

# OAuth (Manus)
VITE_APP_ID=your_app_id
OAUTH_SERVER_URL=https://api.manus.im
OWNER_OPEN_ID=your_owner_id
OWNER_NAME=Your Name

# Other configurations...
```

### 3. Build and Start Services

```bash
# Build the Docker image
docker-compose build

# Start all services
docker-compose up -d

# View logs
docker-compose logs -f app
```

### 4. Initialize Database

The database will automatically initialize on first run. To manually run migrations:

```bash
docker-compose exec app pnpm db:push
```

### 5. Access the Application

- **Frontend**: https://localhost (or http://localhost:80)
- **API**: https://localhost/api
- **Health Check**: https://localhost/health

## Docker Services

### MySQL Service

- **Container**: mpa-bio-mysql
- **Port**: 3306 (default)
- **Volume**: mysql_data (persistent storage)
- **Health Check**: Enabled

Configuration:
```yaml
environment:
  MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
  MYSQL_DATABASE: ${MYSQL_DATABASE}
  MYSQL_USER: ${MYSQL_USER}
  MYSQL_PASSWORD: ${MYSQL_PASSWORD}
```

### Redis Service

- **Container**: mpa-bio-redis
- **Port**: 6379 (default)
- **Volume**: redis_data (persistent storage)
- **Health Check**: Enabled

### Application Service

- **Container**: mpa-bio-app
- **Port**: 3000 (default)
- **Environment**: Inherits from .env file
- **Health Check**: Enabled (checks /health endpoint)
- **Dependencies**: Waits for MySQL and Redis to be healthy

### Nginx Service (Optional)

- **Container**: mpa-bio-nginx
- **Port**: 80 (HTTP), 443 (HTTPS)
- **Configuration**: nginx.conf
- **SSL**: Requires certificates at ./certs/

## Common Operations

### View Logs

```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f app
docker-compose logs -f mysql
docker-compose logs -f redis
```

### Stop Services

```bash
docker-compose stop
```

### Restart Services

```bash
docker-compose restart
```

### Remove Services

```bash
# Stop and remove containers
docker-compose down

# Also remove volumes
docker-compose down -v
```

### Access Application Container

```bash
docker-compose exec app sh
```

### Access MySQL Container

```bash
docker-compose exec mysql mysql -u${MYSQL_USER} -p${MYSQL_PASSWORD} ${MYSQL_DATABASE}
```

### Run Database Migrations

```bash
docker-compose exec app pnpm db:push
```

### Run Tests

```bash
docker-compose exec app pnpm test
```

## Production Deployment

### 1. SSL/TLS Certificates

For production, place your SSL certificates in the `./certs/` directory:

```bash
mkdir -p certs
# Copy your certificate and key
cp /path/to/cert.pem certs/
cp /path/to/key.pem certs/
```

### 2. Environment Variables

Update `.env` with production values:

```env
NODE_ENV=production
JWT_SECRET=<generate-a-strong-random-key>
MYSQL_PASSWORD=<generate-a-strong-password>
```

### 3. Security Hardening

- Enable SSL/TLS in Nginx
- Set strong database passwords
- Configure firewall rules
- Enable health checks
- Set resource limits

### 4. Scaling

For horizontal scaling:

```bash
# Scale application service
docker-compose up -d --scale app=3
```

## Troubleshooting

### Database Connection Issues

```bash
# Check MySQL service health
docker-compose exec mysql mysqladmin ping -u${MYSQL_USER} -p${MYSQL_PASSWORD}

# Check MySQL logs
docker-compose logs mysql
```

### Application Startup Issues

```bash
# Check application logs
docker-compose logs app

# Verify environment variables
docker-compose exec app env | grep DATABASE_URL
```

### Port Conflicts

If ports are already in use, modify in `.env`:

```env
MYSQL_PORT=3307
REDIS_PORT=6380
APP_PORT=3001
NGINX_PORT=8080
```

### Redis Connection Issues

```bash
# Test Redis connection
docker-compose exec redis redis-cli ping
```

## Monitoring and Health Checks

All services include health checks:

```bash
# Check service health
docker-compose ps

# View health status
docker inspect mpa-bio-app | grep -A 10 "Health"
```

## Backup and Recovery

### Backup Database

```bash
docker-compose exec mysql mysqldump -u${MYSQL_USER} -p${MYSQL_PASSWORD} ${MYSQL_DATABASE} > backup.sql
```

### Restore Database

```bash
docker-compose exec -T mysql mysql -u${MYSQL_USER} -p${MYSQL_PASSWORD} ${MYSQL_DATABASE} < backup.sql
```

### Backup Redis Data

```bash
docker cp mpa-bio-redis:/data/dump.rdb ./redis-backup.rdb
```

## Performance Optimization

### Database Optimization

```bash
# Access MySQL
docker-compose exec mysql mysql -u${MYSQL_USER} -p${MYSQL_PASSWORD} ${MYSQL_DATABASE}

# Run optimization
OPTIMIZE TABLE candidates, verification_records, biometric_alerts;
```

### Redis Optimization

```bash
# Monitor Redis
docker-compose exec redis redis-cli MONITOR

# Check memory usage
docker-compose exec redis redis-cli INFO memory
```

## Security Considerations

1. **Change Default Passwords**: Always change default database and JWT secrets
2. **Use Strong Secrets**: Generate cryptographically secure secrets
3. **Enable HTTPS**: Use SSL/TLS certificates in production
4. **Network Isolation**: Use Docker networks to isolate services
5. **Regular Updates**: Keep Docker images and dependencies updated
6. **Access Control**: Implement proper RBAC in the application
7. **Audit Logging**: Enable and monitor audit logs

## API Documentation

### Admin Endpoints

- `POST /api/trpc/admin.createExam` - Create new exam
- `GET /api/trpc/admin.getExams` - List exams
- `POST /api/trpc/admin.addCentre` - Add examination centre
- `POST /api/trpc/admin.createOperator` - Create operator account
- `POST /api/trpc/admin.uploadCandidates` - Upload candidate data

### Operator Endpoints

- `POST /api/trpc/operator.login` - Operator login
- `POST /api/trpc/operator.markAttendance` - Mark attendance
- `POST /api/trpc/operator.submitVerification` - Submit biometric verification
- `POST /api/trpc/operator.syncData` - Sync offline data

### Client Endpoints

- `GET /api/trpc/client.getExams` - Get accessible exams
- `GET /api/trpc/client.getExamDashboard` - Get exam dashboard data

## Support and Contribution

For issues, feature requests, or contributions, please visit:
- GitHub: https://github.com/mehularora8385/MPA-bio-software
- Documentation: See project README.md

## License

This project is licensed under the MIT License. See LICENSE file for details.

## Version Information

- Application Version: 1.0.0
- Docker Compose Version: 3.9
- Node.js Version: 22-alpine
- MySQL Version: 8.0-alpine
- Redis Version: 7-alpine
- Nginx Version: alpine

## Changelog

### Version 1.0.0 (Initial Release)
- Complete biometric verification system
- Admin panel with real-time monitoring
- Operator mobile app backend APIs
- Client exam-wise dashboard
- Biometric integrity and security controls
- Docker containerization
- Docker Compose orchestration
