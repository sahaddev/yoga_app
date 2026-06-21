# Divyog - Flutter Yoga & Fitness App

Divyog is a comprehensive Yoga and Fitness application built with Flutter. It provides users with a complete ecosystem for their physical well-being, featuring guided asanas, customized diet plans, personal programs, and more.

## Features

- **Authentication & Onboarding**: Seamless sign-up, login, and profile completion flow.
- **Asanas & Yoga Programs**: Guided yoga sessions and personal training programs.
- **Diet Plans**: Customized nutritional and diet plans.
- **Events**: Stay updated with upcoming yoga events and retreats.
- **Video Player**: Built-in video player for guided yoga classes and tutorials.
- **Offline Downloads**: Download your favorite routines and watch them offline.
- **Subscription Plans**: Flexible pricing plans to access premium content.
- **Modern UI**: Beautiful glassmorphism effects, smooth animations, and a modern aesthetic.

## Tech Stack & Dependencies

This app leverages a modern Flutter tech stack, including:

- **State Management & Routing**: `get`
- **UI & Animations**: `flutter_animate`, `glassmorphism`, `curved_navigation_bar`, `smooth_page_indicator`, `carousel_slider`
- **Networking & API**: `dio`, `http`
- **Media & Player**: `video_player`, `chewie`, `vlc_flutter`, `image_picker`
- **Local Storage**: `shared_preferences`, `flutter_secure_storage`
- **Location & Permissions**: `geolocator`, `permission_handler`
- **Typography & Icons**: `google_fonts`, `line_awesome_flutter`, `cupertino_icons`

## Getting Started

### Prerequisites

- Flutter SDK (>=3.4.3 <4.0.0)
- Dart SDK

### Installation

1. Clone the repository:
   ```bash
   git clone <repository_url>
   ```

2. Install dependencies:
   ```bash
   flutter pub get
   ```

3. Run the app:
   ```bash
   flutter run
   ```

## Project Structure

- `lib/views/`: Contains all the UI screens (Home, Login, Profile, Asanas, Diets, etc.)
- `lib/controllers/`: Contains GetX controllers for state management.
- `lib/models/`: Data models for API responses and internal state.
- `lib/services/`: API services and business logic.
- `lib/utils/`: Helper functions, constants, and theme configuration.
