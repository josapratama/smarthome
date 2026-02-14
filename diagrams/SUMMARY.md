# Smart Home System - Diagram Summary

## 📁 File Structure

```
smarthome/diagrams/
├── README.md                           # Dokumentasi lengkap
├── SUMMARY.md                          # File ini
├── index.html                          # Web viewer untuk semua diagram
│
├── erd.puml                            # Entity Relationship Diagram
├── class-diagram.puml                  # Class Diagram
├── usecase.puml                        # Use Case Diagram
│
├── architecture.puml                   # System Architecture (C4)
├── deployment.puml                     # Deployment Diagram
├── state-device.puml                   # Device State Machine
│
├── sequence-login.puml                 # Login Sequence
├── sequence-device-control.puml        # Device Control Sequence
├── sequence-automation.puml            # Automation Trigger Sequence
│
├── activity-device-pairing.puml        # Device Pairing Activity
└── activity-automation-execution.puml  # Automation Execution Activity
```

## 📊 Diagram Overview

### 1. Structural Diagrams

#### ERD (Entity Relationship Diagram)

- **File:** `erd.puml`
- **Purpose:** Database schema visualization
- **Entities:** 15+ tables
- **Key Features:**
  - User management (UserAccount, UserSession, LoginAttempt, etc.)
  - Home management (Home, HomeMember, Room)
  - Device management (Device, DeviceTelemetry, DeviceCommand)
  - Automation (Scene, Automation)
  - Notifications (Notification, Alarm)
  - OTA updates (FirmwareRelease, OtaJob)
  - AI/ML (AiModel, AiPrediction, UserPreference)

#### Class Diagram

- **File:** `class-diagram.puml`
- **Purpose:** Object-oriented design
- **Packages:** 8 (User Management, Home Management, Device Management, etc.)
- **Classes:** 30+
- **Key Features:**
  - Domain models with attributes and methods
  - Enums and interfaces
  - Service layer
  - Relationships (association, inheritance, dependency)

### 2. Behavioral Diagrams

#### Use Case Diagram

- **File:** `usecase.puml`
- **Purpose:** System functionality overview
- **Actors:** 5 (User, Admin, Guest, IoT Device, System Scheduler)
- **Use Cases:** 80+
- **Categories:**
  - Authentication & Authorization
  - Home Management
  - Room Management
  - Device Management
  - Automation & Scenes
  - Notifications & Alarms
  - Firmware & OTA Updates
  - AI & Analytics
  - User Preferences

#### State Diagram

- **File:** `state-device.puml`
- **Purpose:** IoT device lifecycle
- **States:** 5 main states (Unpaired, Connecting, Online, Offline, Updating)
- **Key Features:**
  - State transitions
  - Error handling
  - OTA update flow
  - Reconnection logic

#### Activity Diagrams

**Device Pairing Activity**

- **File:** `activity-device-pairing.puml`
- **Purpose:** Device onboarding process
- **Key Steps:**
  1. User initiates pairing
  2. Backend generates credentials
  3. QR code display
  4. Device scans and connects
  5. Verification and confirmation

**Automation Execution Activity**

- **File:** `activity-automation-execution.puml`
- **Purpose:** Automation trigger and execution
- **Trigger Types:** Sensor, Schedule, State Change, Manual, Geofence
- **Action Types:** Device Control, Scene, Notification, Webhook

### 3. Interaction Diagrams (Sequence)

#### Login Sequence

- **File:** `sequence-login.puml`
- **Purpose:** User authentication flow
- **Scenarios:**
  - Successful login
  - Invalid credentials
  - Account locked
  - User inactive/deleted
- **Components:** Client, API, Auth Service, Database, JWT Service

#### Device Control Sequence

- **File:** `sequence-device-control.puml`
- **Purpose:** Device command execution
- **Flow:**
  1. User toggles device
  2. API validates token
  3. Check device access
  4. Publish MQTT command
  5. Device executes
  6. Acknowledgment
  7. State update
- **Components:** User, Client, API, Auth, Device Service, DB, MQTT, IoT Device

#### Automation Trigger Sequence

- **File:** `sequence-automation.puml`
- **Purpose:** Automation execution flow
- **Flow:**
  1. Device sends telemetry
  2. Check automation rules
  3. Evaluate conditions
  4. Execute actions
- **Components:** Device, MQTT, Telemetry Handler, DB, Automation Engine, Device Service, Notification Service

### 4. Deployment Diagrams

#### System Architecture

- **File:** `architecture.puml`
- **Purpose:** High-level system overview (C4 Container Diagram)
- **Components:**
  - Mobile & Web applications
  - Backend services (API, MQTT, Auth, Device, Automation, etc.)
  - Data storage (PostgreSQL, Redis, S3)
  - IoT devices
  - External services (Email, Push, Weather API)

#### Deployment Diagram

- **File:** `deployment.puml`
- **Purpose:** Infrastructure and deployment
- **Nodes:**
  - User devices (Mobile, Browser)
  - Cloud infrastructure (Docker containers)
  - Database servers
  - Storage servers
  - Reverse proxy (Nginx)
  - Home network (IoT devices, Gateway)
  - External services

## 🎨 Diagram Statistics

| Type        | Count  | Files                       |
| ----------- | ------ | --------------------------- |
| Structural  | 3      | ERD, Class, Architecture    |
| Behavioral  | 4      | Use Case, State, 2 Activity |
| Interaction | 3      | 3 Sequence                  |
| Deployment  | 2      | Architecture, Deployment    |
| **Total**   | **12** | **12 .puml files**          |

## 🚀 Quick Start

### View Diagrams

1. **VS Code (Recommended)**

   ```bash
   # Install PlantUML extension
   # Open any .puml file
   # Press Alt+D to preview
   ```

2. **Online Viewer**
   - Visit: http://www.plantuml.com/plantuml/uml/
   - Copy-paste diagram code
   - View instantly

3. **Web Interface**
   - Open `index.html` in browser
   - Browse all diagrams with descriptions

### Export Diagrams

```bash
# Install CLI tool
npm install -g node-plantuml

# Export single diagram
plantuml erd.puml -o output/

# Export all diagrams
plantuml *.puml -o output/

# Export as SVG
plantuml *.puml -tsvg -o output/

# Export as PDF
plantuml *.puml -tpdf -o output/
```

## 📝 Maintenance

### When to Update

1. **Database Changes**
   - Update: `erd.puml`, `class-diagram.puml`

2. **New Features**
   - Update: `usecase.puml`
   - Create: New sequence/activity diagrams if needed
   - Update: `class-diagram.puml`

3. **Architecture Changes**
   - Update: `architecture.puml`, `deployment.puml`

4. **Process Changes**
   - Update: Relevant sequence/activity diagrams

### Update Checklist

- [ ] Update diagram file
- [ ] Test rendering (Alt+D in VS Code)
- [ ] Update README.md if needed
- [ ] Export to PNG/SVG for documentation
- [ ] Commit with descriptive message

## 🔗 Related Documentation

- [Backend API Documentation](../smarthome-backend/docs/API_REFERENCE.md)
- [Database Schema](../smarthome-backend/prisma/schema.prisma)
- [MQTT Integration](../smarthome-backend/docs/MQTT_INTEGRATION.md)
- [AI System](../smarthome-backend/docs/AI_SYSTEM.md)

## 📚 Resources

- [PlantUML Official](https://plantuml.com/)
- [PlantUML Cheat Sheet](https://plantuml.com/guide)
- [C4 Model](https://c4model.com/)
- [UML Best Practices](https://www.uml-diagrams.org/)

## 💡 Tips

1. **Keep diagrams simple** - Don't overcrowd with too much detail
2. **Use consistent naming** - Follow project naming conventions
3. **Add notes** - Explain complex parts with notes
4. **Version control** - Commit diagram changes with code changes
5. **Regular updates** - Keep diagrams in sync with implementation

## 🎯 Diagram Usage by Role

### Developers

- Class Diagram - Understand code structure
- Sequence Diagrams - Understand flows
- ERD - Database queries

### Architects

- Architecture Diagram - System overview
- Deployment Diagram - Infrastructure
- Class Diagram - Design patterns

### Product Managers

- Use Case Diagram - Feature overview
- Activity Diagrams - User flows

### DevOps

- Deployment Diagram - Infrastructure setup
- Architecture Diagram - Service dependencies

### QA/Testers

- Sequence Diagrams - Test scenarios
- Activity Diagrams - Test flows
- State Diagram - Device testing

---

**Last Updated:** 2026-02-14
**Total Diagrams:** 12
**Total Lines of PlantUML Code:** ~2500+
