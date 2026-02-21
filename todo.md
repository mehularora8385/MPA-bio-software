# MPA Biometric Verification System - TODO

## Core Infrastructure
- [x] Docker setup (Dockerfile, docker-compose.yml)
- [ ] GitHub repository initialization and push
- [x] Environment configuration and secrets management
- [x] Database schema for all modules

## Admin Panel (HQ Control Panel)
- [ ] Admin Dashboard UI with exam filtering
- [x] Admin Dashboard API with real-time statistics
- [x] Exam Management APIs (Create, Edit, Delete, Activate/Stop)
- [ ] Secure password generation for APK data download
- [ ] Client login credentials generation
- [ ] Slot Management APIs (time-wise creation and mapping)
- [x] Centre Management APIs (Add, Edit, Delete, assign to exam)
- [x] Operator Management APIs (Create, Enable/Disable, device binding)
- [x] Candidate Master data management APIs
- [ ] Reports & Export functionality (Excel/CSV)
- [x] Biometric Exception Monitor API

## Operator Mobile Application (APK) - Backend APIs
- [x] Login Module API (operator validation, JWT authentication)
- [ ] Data Download Module API (centre/exam dropdowns, encrypted storage)
- [x] Attendance Module API (barcode scan, manual entry, timestamp capture)
- [x] Verification Module API (face capture, fingerprint integration, OMR scan)
- [x] Sync Module API (real-time sync, auto-sync every 1 minute)
- [ ] Operator Dashboard API (statistics, sync status) - PARTIAL
- [ ] APK Configuration API (dynamic biometric mode control, feature toggles) - NEEDS IMPLEMENTATION
- [ ] MDM Mode API (USB block, screenshot block, kiosk mode, auto wipe) - NEEDS IMPLEMENTATION

## Client Exam-Wise Dashboard
- [x] Role-based exam isolation API
- [ ] Read-only access portal UI
- [ ] Centre-wise live progress table UI
- [ ] Operator tracking table UI
- [ ] Candidate status filtering UI
- [ ] Graphical analytics UI

## Security & Biometric Integrity Module
- [ ] Invalid/Wrong Photo Detection (face detection, blur detection, dark image detection) - NEEDS IMPLEMENTATION
- [ ] Operator Self-Face Detection (prevent operator face verification) - NEEDS IMPLEMENTATION
- [ ] Duplicate Image Detection (hash-based duplicate prevention) - NEEDS IMPLEMENTATION
- [x] Face Mismatch Approval Alert API (with operator approval workflow)
- [ ] Rapid Verification Speed Alert (suspicious speed detection) - NEEDS IMPLEMENTATION
- [ ] Post-Exam Biometric Activity Alert (time-based monitoring) - NEEDS IMPLEMENTATION
- [ ] Device Time Manipulation Protection (clock tampering detection) - NEEDS IMPLEMENTATION
- [x] Offline + Online Alert Syncing (database structure ready)
- [x] Admin Configuration Controls (per-exam settings API)

## Integration & External Services
- [ ] Fingerprint Scanner Integration (MFS100/MFS110) - NEEDS IMPLEMENTATION
- [ ] AI Face Matching Integration - NEEDS IMPLEMENTATION
- [ ] OMR Scanner Integration - NEEDS IMPLEMENTATION
- [ ] Barcode Scanner Integration - NEEDS IMPLEMENTATION
- [ ] GPS Integration (optional) - NEEDS IMPLEMENTATION
- [ ] Aadhaar Verification Integration - NEEDS IMPLEMENTATION

## Testing & Deployment
- [ ] Unit tests for core APIs
- [ ] Integration tests for workflows
- [ ] Docker build and deployment testing
- [ ] Load testing for real-time sync
- [ ] Security testing (JWT, RBAC, data isolation)
