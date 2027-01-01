# NeoSaver

**24/7 Emergency Ambulance Booking & Real-Time GPS Tracking Mobile Application for Bangladesh**

Founded by **Dhilon Ray** (Founder & CEO, [NeoSaver](https://neosaverbd.com/)) · Live Platform: [neosaverbd.com](https://neosaverbd.com/)

NeoSaver is an emergency healthcare dispatch platform built with **Flutter**, **Firebase**, and **Google Maps Platform** to connect patients in Bangladesh with verified ambulance providers using real-time location tracking and streamlined booking workflows.

---

## Key Capabilities

- **Live Map & Location Tracking:** Current-location detection, destination lookup, map markers, and route polylines powered by Google Maps Flutter, Geolocator, Geocoding, and Google Places.
- **Verified Ambulance Services Directory:** Browse available ambulance partners and submit dispatch requests directly from the app.
- **Dual User & Partner Order Flows:** Separate views for patients tracking requests (`user_order_page.dart`) and ambulance partners managing incoming orders (`partners_orders_page.dart`, `partner.dart`).
- **SOS Messaging & Alerts:** Built-in SOS chat screen (`sos_chat_page.dart`) and push-notification permission setup via Firebase Cloud Messaging (FCM).
- **Firebase Authentication & Sync:** Auth-gated session handling using Firebase Auth and real-time data persistence via Cloud Firestore.

> The production NeoSaver platform at [neosaverbd.com](https://neosaverbd.com/) also integrates **Nirva AI** emergency guidance, a 20+ ambulance network, and a <8-minute response target across Khulna and Bangladesh.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework & Language** | Flutter (Material 3), Dart (`^3.5.3`) |
| **Maps & Geolocation** | `google_maps_flutter`, `geolocator`, `geocoding`, `google_places_flutter`, `google_maps_webservice` |
| **Backend & Messaging** | `firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_messaging` |
| **Utilities** | `http`, `intl`, `url_launcher`, `cupertino_icons` |

---

## Repository Structure

```text
lib/
├── main.dart                     # Firebase initialization, FCM permission setup, auth routing
├── home.dart                     # Live Google Map, geolocation, destination search, polylines
├── ambulance_services_page.dart  # Ambulance provider listing and order submission
├── user_order_page.dart          # Patient order tracking
├── partner.dart                  # Ambulance partner dashboard/workflow
├── partners_orders_page.dart     # Incoming partner dispatch orders
├── sos_chat_page.dart            # Emergency SOS messaging interface
├── login_screen.dart             # Firebase Authentication sign-in
├── signup.dart                   # User registration flow
├── userid.dart                   # User identity helper
└── aboutus.dart                  # NeoSaver mission and contact overview
```

---

## Getting Started

```bash
git clone https://github.com/DhilonRay/Saver.git
cd Saver
flutter pub get
flutter run
```

> **Note:** Running this project requires configuring your own Firebase project (`google-services.json` / `GoogleService-Info.plist`) and Google Maps API keys for Android and iOS.

---

## Press & Recognition

- [NeoSaver Receives Startup Grant to Advance AI-Powered Emergency Healthcare Solutions in Bangladesh](https://www.start-upnews.com/articles/neosaver-receives-startup-grant-to-advance-ai-powered-emergency-healthcare-solutions-in-bangladesh) — *Start-Up News* (July 17, 2026)

---

## Founder & Maintainer

**Dhilon Ray** — Founder & CEO, [NeoSaver](https://neosaverbd.com/)

- Website: [dhilonray.github.io](https://dhilonray.github.io/)
- GitHub: [@DhilonRay](https://github.com/DhilonRay)
- LinkedIn: [linkedin.com/in/dhilonray](https://www.linkedin.com/in/dhilonray/)
- X: [@dhilon_ray](https://x.com/dhilon_ray)
- Email: [roydhilon@gmail.com](mailto:roydhilon@gmail.com)
