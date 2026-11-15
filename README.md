# Smart Home Ecosystem

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat&logo=Arduino&logoColor=white)](https://www.arduino.cc/)

Complete smart home automation ecosystem with IoT devices, AI-powered analytics, web administration, and mobile applications.

## 🏗️ Architecture Overview

```mermaid
graph TB
    subgraph "Mobile Layer"
        APP[📱 Smart Home App<br/>Flutter/React Native]
    end

    subgraph "Web Layer"
        ADMIN[🖥️ Admin Dashboard<br/>React/Next.js]
    end

    subgraph "Backend Layer"
        API[🔧 Backend API<br/>Bun + Hono + Prisma]
        DB[(🗄️ PostgreSQL<br/>Database)]
        MQTT[📡 MQTT Broker<br/>Mosquitto]
    end

    subgraph "IoT Layer"
        ESP32[🔌 ESP32 Devices]
        ARDUINO[⚡ Arduino Sensors]
        CUSTOM[🛠️ Custom Hardware]
    end

    APP --> API
    ADMIN --> API
    API --> DB
    API --> MQTT
    ESP32 --> MQTT
    ARDUINO --> MQTT
    CUSTOM --> MQTT
```

## 📦 Project Components & Repositories

| Component | Repository | Stack | Description |
|-----------|------------|-------|-------------|
| 🔧 **Backend API** | [smarthome-backend](https://github.com/josapratama/smarthome-backend) | Bun + Hono + Prisma + PostgreSQL + Mosquitto | Core IoT gateway, rule execution engine, and RESTful API |
| 🖥️ **Admin & Web Dashboard** | [smarthome-frontend](https://github.com/josapratama/smarthome-frontend) | Next.js 14 + React + TypeScript + Tailwind | Real-time monitoring, multi-home management, and device control |
| 📱 **Mobile App** | [smarthome-mobile](https://github.com/josapratama/smarthome-mobile) | React Native + TypeScript + NativeWind + FCM | Android & iOS mobile app with push notifications and remote control |
| 🔌 **IoT Firmware** | [smarthome-iot](https://github.com/josapratama/smarthome-iot) | ESP32 / Arduino / PlatformIO | Hardware nodes with sensors, relay channels, and MQTT client |
| 🤖 **AI / ML Service** | [smarthome-ml-service](https://github.com/josapratama/smarthome-ml-service) | Python + FastAPI + Scikit-Learn | Energy consumption prediction and telemetry anomaly detection |

---

### 🔧 [Smart Home Backend](https://github.com/josapratama/smarthome-backend)

**Production-ready IoT backend with AI-powered analytics**

- **Framework**: Bun + Hono + Prisma
- **Database**: PostgreSQL with optimized indexing
- **Real-time**: MQTT communication with Mosquitto broker
- **AI Features**: Energy prediction, anomaly detection, intelligent insights
- **Security**: JWT authentication, role-based access control
- **API**: RESTful API with OpenAPI 3.1 documentation

**Key Features:**

- 🔌 Real-time IoT device communication
- 🤖 AI-powered energy prediction and anomaly detection
- 🏠 Multi-home support with role-based access
- 🚨 Intelligent alarm system with notifications
- 🔄 Over-the-air (OTA) firmware updates
- 📊 Comprehensive telemetry and analytics

**Quick Start:**

```bash
cd smarthome-backend
bun install
docker-compose up -d
bun run dev
```

**Documentation:**

- [📖 API Reference](../smarthome-backend/docs/API_REFERENCE.md)
- [🔧 Development Guide](../smarthome-backend/docs/DEVELOPMENT_GUIDE.md)
- [🚀 Deployment Guide](../smarthome-backend/docs/DEPLOYMENT_GUIDE.md)
- [🔌 MQTT Integration](../smarthome-backend/docs/MQTT_INTEGRATION.md)

---

### 🖥️ [Smart Home Admin Dashboard](https://github.com/josapratama/smarthome-frontend)

**Web-based administration interface for smart home management**

- **Framework**: React + Next.js + TypeScript
- **Styling**: Tailwind CSS + Shadcn/ui components
- **State Management**: Zustand or Redux Toolkit
- **Charts**: Recharts for analytics visualization
- **Authentication**: JWT integration with backend

**Key Features:**

- 📊 Real-time dashboard with system overview
- 🏠 Home and device management interface
- 👥 User and permission management
- 📈 Energy consumption analytics and reports
- 🚨 Alarm configuration and monitoring
- 🔄 Firmware update management
- 📱 Responsive design for all devices

**Planned Sections:**

- **Dashboard**: System overview, quick stats, recent activities
- **Devices**: Device management, configuration, status monitoring
- **Analytics**: Energy reports, usage patterns, AI insights
- **Users**: User management, roles, permissions
- **Alarms**: Alarm configuration, history, notifications
- **Settings**: System configuration, integrations, preferences

**Tech Stack:**

```json
{
  "framework": "Next.js 14",
  "language": "TypeScript",
  "styling": "Tailwind CSS + Shadcn/ui",
  "charts": "Recharts",
  "state": "Zustand",
  "auth": "NextAuth.js"
}
```

---

### 🔌 [Smart Home IoT Devices](https://github.com/josapratama/smarthome-iot)

**Firmware and hardware integration for IoT devices**

- **Platforms**: ESP32, Arduino, Raspberry Pi
- **Communication**: MQTT over WiFi
- **Sensors**: Temperature, humidity, motion, energy monitoring
- **Actuators**: Relays, servos, LED strips, smart switches

**Key Features:**

- 📡 MQTT-based real-time communication
- 🔄 Over-the-air (OTA) firmware updates
- 🔋 Power management and sleep modes
- 📊 Sensor data collection and transmission
- 🛡️ Device authentication and security
- 🔧 Remote configuration and control

**Supported Devices:**

- **ESP32 Smart Switch**: WiFi-enabled power control
- **Arduino Sensor Hub**: Multi-sensor data collection
- **ESP32 Energy Monitor**: Real-time power consumption tracking
- **Smart Thermostat**: Temperature control with scheduling
- **Security Camera**: Motion detection and streaming
- **Smart Door Lock**: Keyless entry with mobile app

**Device Communication:**

```cpp
// MQTT Topic Structure
smarthome/{homeId}/{deviceId}/telemetry    // Sensor data
smarthome/{homeId}/{deviceId}/commands     // Control commands
smarthome/{homeId}/{deviceId}/status       // Device status
smarthome/{homeId}/{deviceId}/config       // Configuration updates
```

**Example Telemetry:**

```json
{
  "timestamp": "2026-02-13T12:00:00.000Z",
  "deviceId": "ESP32_001",
  "temperature": 23.5,
  "humidity": 65.2,
  "powerW": 120.5,
  "voltageV": 220.3,
  "currentA": 0.55
}
```

---

### 📱 [Smart Home Mobile App](https://github.com/josapratama/smarthome-mobile)

**Cross-platform mobile application for smart home control**

- **Framework**: Flutter or React Native
- **State Management**: Riverpod (Flutter) or Redux (React Native)
- **Real-time**: WebSocket connection to backend
- **Notifications**: Push notifications for alerts
- **Offline**: Local caching and offline mode

**Key Features:**

- 🏠 Home overview with device status
- 🎛️ Device control and automation
- 📊 Energy monitoring and analytics
- 🚨 Real-time alerts and notifications
- 👥 Multi-user support with permissions
- 🌙 Dark/light theme support
- 🔒 Biometric authentication

**App Screens:**

- **Dashboard**: Home overview, quick controls, status indicators
- **Devices**: Device list, control panels, configuration
- **Rooms**: Room-based device organization
- **Analytics**: Energy usage, trends, AI insights
- **Alarms**: Alert management, notification settings
- **Profile**: User settings, preferences, security

**Platform Support:**

- ✅ iOS (iPhone/iPad)
- ✅ Android (Phone/Tablet)
- 🔄 Web Progressive Web App (PWA)

**Tech Stack Options:**

**Flutter:**

```yaml
dependencies:
  flutter: ^3.16.0
  riverpod: ^2.4.0
  dio: ^5.3.0
  web_socket_channel: ^2.4.0
  firebase_messaging: ^14.7.0
```

**React Native:**

```json
{
  "dependencies": {
    "react-native": "^0.73.0",
    "@reduxjs/toolkit": "^2.0.0",
    "react-native-websocket": "^1.0.0",
    "@react-native-firebase/messaging": "^18.6.0"
  }
}
```

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18+ or **Bun** 1.0+
- **Docker** and **Docker Compose**
- **PostgreSQL** 14+
- **Git**

### Quick Setup

1. **Clone the repository:**

```bash
git clone <repository-url>
cd smarthome
```

2. **Start the backend:**

```bash
cd smarthome-backend
bun install
docker-compose up -d
bun run dev
```

3. **Setup admin dashboard:**

```bash
cd ../smarthome-admin
npm install
npm run dev
```

4. **Build mobile app:**

```bash
cd ../smarthome-smartphone
flutter pub get
flutter run
```

5. **Flash IoT devices:**

```bash
cd ../smarthome-iot
# Follow device-specific instructions
```

## 📊 System Features

### 🔌 **Real-time IoT Communication**

- MQTT-based device communication
- WebSocket real-time updates
- Device authentication and authorization
- Automatic device discovery

### 🤖 **AI-Powered Analytics**

- Energy consumption prediction
- Anomaly detection for sensors
- Intelligent insights and recommendations
- Model performance tracking

### 🏠 **Smart Home Management**

- Multi-home support
- Room and device organization
- User roles and permissions
- Device configuration management

### 🚨 **Intelligent Alerting**

- Customizable alarm thresholds
- Multi-channel notifications
- Automatic escalation
- Historical tracking

### 🔄 **OTA Updates**

- Over-the-air firmware updates
- Version management
- Rollback support
- Batch deployment

### 🔒 **Enterprise Security**

- JWT-based authentication
- Role-based access control
- Device-specific tokens
- Comprehensive audit logging

## 🛠️ Development Workflow

### Backend Development

```bash
cd smarthome-backend
bun run dev          # Start development server
bun run test         # Run tests
bun run build        # Build for production
```

### Admin Dashboard Development

```bash
cd smarthome-admin
npm run dev          # Start development server
npm run build        # Build for production
npm run test         # Run tests
```

### Mobile App Development

```bash
cd smarthome-smartphone
flutter run          # Run on connected device
flutter build apk    # Build Android APK
flutter build ios    # Build iOS app
```

### IoT Device Development

```bash
cd smarthome-iot
platformio run       # Build firmware
platformio upload    # Flash to device
platformio monitor   # Serial monitor
```

## 📈 Performance & Scalability

### **Database Optimization**

- Strategic indexing for 60-90% query improvement
- Efficient pagination and filtering
- Connection pooling and optimization

### **Horizontal Scaling**

- Load balancer support
- Database read replicas
- Redis caching layer
- CDN for static assets

### **Real-time Performance**

- MQTT broker clustering
- WebSocket connection pooling
- Efficient message routing
- Low-latency communication

## 🔒 Security Features

- **Authentication**: JWT with refresh tokens
- **Authorization**: Role-based access control (RBAC)
- **Device Security**: Device-specific authentication tokens
- **Data Protection**: SQL injection prevention, input validation
- **Network Security**: TLS/SSL encryption, secure MQTT
- **Audit Logging**: Comprehensive activity tracking

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

We welcome contributions! Please see our contributing guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📞 Support

- **Documentation**: [Backend Docs](../smarthome-backend/docs/)
- **Issues**: [GitHub Issues](https://github.com/your-repo/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-repo/discussions)

---

**Ready to build the future of smart homes?**

Start with the [Backend Development Guide](../smarthome-backend/docs/DEVELOPMENT_GUIDE.md) or explore the [API Documentation](http://localhost:3000/docs) to begin your smart home journey.
