# Monitoring UNCP — Infrastructure Setup

## 📌 Project Overview
Monitoring UNCP merupakan proyek aplikasi berbasis Laravel yang dikembangkan secara kolaboratif untuk kebutuhan monitoring layanan.

Project ini dikerjakan oleh tim dengan pembagian tanggung jawab sebagai berikut:

- Fullstack Team → Backend & Frontend Development
- Infrastructure & Runtime Environment → Ibnu Alwan Maulana

Repository ini merepresentasikan implementasi environment server, container runtime, dan automation dasar menggunakan Docker serta CI/CD pipeline.

---

## 🧑‍💻 My Role — Infrastructure & Container Environment

Pada project ini saya bertanggung jawab pada sisi **infrastructure preparation dan application runtime**, meliputi:

### ✅ VPS Environment Setup
- Setup dan konfigurasi VPS Linux
- Persiapan environment server untuk menjalankan aplikasi
- Konfigurasi networking dasar

### ✅ Containerization
- Menjalankan aplikasi menggunakan Docker
- Container runtime management
- Service isolation menggunakan container
- Persistent data handling

### ✅ Database Runtime
- Menjalankan service MySQL dalam container
- Integrasi service database dengan aplikasi Laravel

### ✅ CI/CD Basic Implementation
- Implementasi pipeline dasar menggunakan GitHub Actions
- Automasi proses build dan update service
- Workflow sederhana untuk menjalankan aplikasi pada server

### ✅ Service Operation
- Menjalankan dan memastikan container berjalan stabil
- Validasi service availability
- Troubleshooting runtime issue

---

## 🏗️ System Architecture

User
 ↓
Reverse Proxy
 ↓
Laravel Application (Docker Container)
 ↓
MySQL Container
 ↓
HTTP Availability Monitoring

---

## 🧰 Technology Stack

### Infrastructure
- Linux VPS
- Docker

### Application Stack
- Laravel
- MySQL

### Automation
- GitHub Actions (Basic CI/CD)

### Monitoring
- HTTP Probe (Status 200 Check)

---

## 🚀 Infrastructure Workflow

1. VPS preparation
2. Container runtime setup
3. Application container execution
4. Database container setup
5. CI/CD workflow execution
6. Service validation

---

## 📚 Learning Outcomes
Melalui project ini saya memperoleh pengalaman dalam:

- Managing application runtime using Docker
- Preparing production-like VPS environment
- Basic CI/CD automation
- Container-based service operation
- Infrastructure troubleshooting

---

## 👨‍💻 Infrastructure Engineer
**Ibnu Alwan Maulana**

GitHub: https://github.com/WannSkyy  
LinkedIn: (add later)
