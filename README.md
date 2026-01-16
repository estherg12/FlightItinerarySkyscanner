# Hoen Scanner: Flight Itinerary App ✈️

This repository contains the mobile component of the Hoen Scanner project, a travel itinerary application built for Android using the **Skyscanner Backpack UI library**.

## 📱 Project Overview
The goal of this task was to create a visually appealing and functional flight itinerary screen. The app displays real-time flight data in a structured, mobile-first format.

### Key Features:
* **Backpack Integration**: Utilizes Skyscanner's [Backpack Android](https://backpack.github.io/android-components/) library for a consistent brand experience.
* **Structured Itinerary**: Displays essential flight details including Flight Number, Departure information, and Arrival information.
* **Modern UI Design**: Uses a card-based layout with a clear visual hierarchy and a "Route" timeline view.

## Technical Stack
* **Language**: Kotlin
* **IDE**: Android Studio
* **Minimum SDK**: API 33 (Android Tiramisu)
* **UI Framework**: XML with ConstraintLayout and LinearLayout
* **Design System**: Skyscanner Backpack

## UI Components Used
* **BpkCardView**: Used to wrap flight segments in modern, elevated containers.
* **BpkText**: Used for typography, applying Skyscanner's heading and body styles.
* **Custom Layouts**: Nesting layouts to create a professional "Departure → Arrival" horizontal flow.

## How to Run the App
1.  Open this project in **Android Studio**.
2.  Ensure you have an **Android Emulator** (API 33+) configured.
3.  Click the **Green Play Arrow** in the top toolbar to build and run the application.
4.  The flight itinerary will appear on the virtual device screen.

## 🔗 Useful Resources
* [Backpack Android Documentation](https://backpack.github.io/components/card/android)
* [Android Developer Guides](https://developer.android.com/guide)
* [Kotlin Programming Language](https://kotlinlang.org/)
