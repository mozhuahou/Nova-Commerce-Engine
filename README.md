# Nova Commerce Engine

## Project Overview
Nova Commerce is a headless, enterprise-grade E-commerce solution designed for global brands. It decouples the frontend presentation layer from the robust Java backend, offering flexibility for omnichannel retail strategies.

## System Architecture

### 🛡️ Backend Server (Java Spring Boot)
Located in `backend-server/`:
- **Admin Service**: Handles product management, order processing, and RBAC implementation.
- **Database Model**: Optimized DAO layer ensuring high-concurrency data integrity.
- **Common Core**: Shared utilities and security configurations.

### 📊 Frontend Panel (Vue.js)
Located in `frontend-admin-panel/`:
- **Dashboard**: Visual analytics for GMV, AOV, and conversion rates.
- **Product Management**: Intuitive interface for catalog and category setup.

## Quick Start

### Backend Setup
```bash
cd backend-server
mvn clean install