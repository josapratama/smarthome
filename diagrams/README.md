# Smart Home System - UML Diagrams

Dokumentasi visual untuk sistem Smart Home menggunakan PlantUML.

## 📋 Daftar Diagram

### 1. Entity Relationship Diagram (ERD)

**File:** `erd.puml`

Menampilkan struktur database lengkap dengan semua tabel, kolom, tipe data, dan relasi antar tabel.

**Entitas Utama:**

- User Management (UserAccount, UserSession, LoginAttempt, LoginHistory, PasswordReset)
- Home Management (Home, HomeMember, Room)
- Device Management (Device, DeviceTelemetry, DeviceCommand)
- Automation (Scene, Automation)
- Notifications (Notification, Alarm)
- OTA Updates (FirmwareRelease, OtaJob)
- AI/ML (AiModel, AiPrediction, UserPreference)

### 2. Use Case Diagram

**File:** `usecase.puml`

Menampilkan semua use case dalam sistem dan aktor yang terlibat.

**Aktor:**

- User (pengguna biasa)
- Admin (administrator sistem)
- Guest (tamu dengan akses terbatas)
- IoT Device (perangkat IoT)
- System Scheduler (scheduler otomatis)

**Kategori Use Case:**

- Authentication & Authorization
- Home Management
- Room Management
- Device Management
- Automation & Scenes
- Notifications & Alarms
- Firmware & OTA Updates
- AI & Analytics
- User Preferences

### 3. Sequence Diagrams

#### 3.1 User Login Sequence

**File:** `sequence-login.puml`

Menampilkan alur proses login user dengan berbagai skenario:

- Login berhasil
- User tidak ditemukan
- Password salah
- Account terkunci
- User tidak aktif

**Komponen:**

- Mobile/Web Client
- API Gateway
- Auth Service
- Database
- JWT Service

#### 3.2 Device Control Sequence

**File:** `sequence-device-control.puml`

Menampilkan alur kontrol device dari user hingga device merespon.

**Komponen:**

- User
- Mobile/Web Client
- API Gateway
- Auth Middleware
- Device Service
- Database
- MQTT Broker
- IoT Device

**Proses:**

1. User toggle device switch
2. API validasi token
3. Check device access
4. Publish MQTT command
5. Device execute command
6. Device send acknowledgment
7. Update device state

#### 3.3 Automation Trigger Sequence

**File:** `sequence-automation.puml`

Menampilkan alur eksekusi automation ketika trigger terpenuhi.

**Komponen:**

- IoT Device
- MQTT Broker
- Telemetry Handler
- Database
- Automation Engine
- Device Service
- Notification Service

**Proses:**

1. Device kirim telemetry
2. Check automation rules
3. Evaluate conditions
4. Execute actions (control device, send notification, execute scene)

### 4. Activity Diagrams

#### 4.1 Device Pairing Activity

**File:** `activity-device-pairing.puml`

Menampilkan alur lengkap proses pairing device baru.

**Tahapan:**

1. User buka app dan pilih "Add Device"
2. Backend generate credentials (device key, MQTT client ID)
3. Display QR code
4. Device scan QR code
5. Device connect ke WiFi
6. Device connect ke MQTT broker
7. Device send heartbeat
8. Backend verify dan update status
9. Pairing success/failed

#### 4.2 Automation Execution Activity

**File:** `activity-automation-execution.puml`

Menampilkan alur eksekusi automation dengan berbagai tipe trigger dan action.

**Tipe Trigger:**

- Sensor Threshold
- Schedule/Time-based
- Device State Change
- Manual Trigger
- Geofence

**Tipe Action:**

- Device Control
- Scene Execution
- Notification
- Webhook

### 5. Class Diagram

**File:** `class-diagram.puml`

Menampilkan struktur class lengkap dengan atribut, method, dan relasi.

**Package:**

- User Management
- Home Management
- Device Management
- Automation
- Notifications
- OTA Updates
- AI & Analytics
- Services (Service Layer)

**Relasi:**

- Association (1-to-many, many-to-many)
- Inheritance
- Dependency

## 🚀 Cara Menggunakan

### Prasyarat

Install PlantUML extension di VS Code:

1. Buka VS Code
2. Go to Extensions (Ctrl+Shift+X)
3. Search "PlantUML"
4. Install extension by jebbs

### Generate Diagram

#### Metode 1: Preview di VS Code

1. Buka file `.puml`
2. Press `Alt+D` untuk preview
3. Atau klik kanan → "Preview Current Diagram"

#### Metode 2: Export ke Image

1. Buka file `.puml`
2. Press `Ctrl+Shift+P`
3. Ketik "PlantUML: Export Current Diagram"
4. Pilih format (PNG, SVG, PDF)

#### Metode 3: Export Semua Diagram

```bash
# Install PlantUML CLI
npm install -g node-plantuml

# Generate semua diagram
plantuml diagrams/*.puml -o output/
```

### Online Viewer

Jika tidak ingin install extension, bisa gunakan online viewer:

1. Copy isi file `.puml`
2. Buka http://www.plantuml.com/plantuml/uml/
3. Paste dan view

## 📝 Konvensi

### Naming

- File: `kebab-case.puml`
- Class: `PascalCase`
- Attribute/Method: `camelCase`
- Enum: `UPPER_CASE`

### Colors

- Primary Key: Red
- Foreign Key: Blue
- Unique Key: Green
- Entity: Light Red (#FFAAAA)

### Stereotypes

- `<< (T,#FFAAAA) >>` untuk Table/Entity
- `<< (E,#FFEEAA) >>` untuk Enum
- `<< (S,#AAFFAA) >>` untuk Service

## 🔄 Update Diagram

Ketika ada perubahan pada sistem:

1. **Database Schema Changes**
   - Update `erd.puml`
   - Update `class-diagram.puml` (domain models)

2. **New Features**
   - Update `usecase.puml` (tambah use case baru)
   - Buat sequence diagram baru jika perlu
   - Update `class-diagram.puml` (tambah class/method baru)

3. **Process Changes**
   - Update activity diagram yang relevan
   - Update sequence diagram yang relevan

## 📚 Referensi

- [PlantUML Official Documentation](https://plantuml.com/)
- [PlantUML Class Diagram](https://plantuml.com/class-diagram)
- [PlantUML Sequence Diagram](https://plantuml.com/sequence-diagram)
- [PlantUML Activity Diagram](https://plantuml.com/activity-diagram-beta)
- [PlantUML Use Case Diagram](https://plantuml.com/use-case-diagram)

## 📄 License

Diagram ini adalah bagian dari dokumentasi Smart Home System.
