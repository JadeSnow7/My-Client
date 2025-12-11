# Personal Assistant & Performance Monitoring SDK

This project is a comprehensive Android application developed as a final assignment for a four-part Android Training Camp. It integrates multiple core concepts of modern Android development into a single, coherent app, demonstrating a wide range of skills from basic UI to advanced performance monitoring.

## 🌟 Features

This application is a "Personal Assistant" that combines user authentication, profile management, and real-time weather data, all while being monitored by a custom-built performance SDK.

### Core App Features
- **Splash Screen**: A simple "Hello World" entry point for the application.
- **User Authentication**: A login screen that validates user credentials against a local SQLite database.
  - A test account (`admin`/`123`) is automatically pre-seeded on the first launch.
- **User Profile**: A personal center screen that displays user information.
  - User's signature is stored and retrieved using `SharedPreferences`.
  - Interactive menu items (Settings, Favorites, etc.) with `Toast` feedback.
- **Real-time Weather**: The lower half of the main screen displays a real-time weather forecast for a specified city.
  - Fetches data from the Amap Web Service API.
  - Asynchronous network calls are handled using OkHttp and Kotlin Coroutines.
  - JSON response is parsed using `kotlinx.serialization`.
  - UI is built with a mix of cards and a `LazyColumn` (RecyclerView equivalent in Compose).

### Performance Monitoring SDK Features
- **Modular Design**: The SDK is built as a completely separate `:performance-sdk` library module, decoupled from the main app logic.
- **FPS Monitoring**: Tracks and logs the application's UI rendering frame rate (Frames Per Second) using `Choreographer.FrameCallback`.
- **ANR Monitoring**: Detects Application Not Responding (ANR) events in the main thread using a background `WatchDog` mechanism.
- **Live Demo**: The main app initializes the SDK and acts as a live demonstration of its monitoring capabilities. All SDK output is printed to Logcat.

## 🏛️ Architecture & Tech Stack

This project follows modern Android architecture principles, emphasizing separation of concerns, scalability, and maintainability.

### Architecture
- **Multi-Module**: The project is split into two modules:
  - `:app`: The main application module containing all UI and business logic.
  - `:performance-sdk`: A standalone Android library module for performance monitoring.
- **MVVM-like Pattern**: The UI (View) is built with Jetpack Compose, and the state is managed within Composable functions and hoisted where necessary. Data operations (Model) are handled in dedicated service and database classes.
- **Repository Pattern**: Data sources are abstracted away from the UI. For instance, `WeatherService` acts as a repository for weather data, and `AppDatabase` for user data.

### Tech Stack
- **UI**: 100% [Jetpack Compose](https://developer.android.com/jetpack/compose) for building the user interface.
- **Language**: 100% [Kotlin](https://kotlinlang.org/), including [Coroutines](https://kotlinlang.org/docs/coroutines-overview.html) for asynchronous operations.
- **Database**: [Room](https://developer.android.com/jetpack/androidx/releases/room) Persistence Library for local SQLite storage.
- **Networking**: [OkHttp](https://square.github.io/okhttp/) for making HTTP requests.
- **JSON Parsing**: [Kotlinx Serialization](https://github.com/Kotlin/kotlinx.serialization) for efficient JSON parsing.
- **Performance Monitoring**: Custom implementation using `Choreographer` and `Thread` management (`WatchDog`).
- **Build System**: [Gradle](https://gradle.org/) with the modern Version Catalogs (`libs.versions.toml`) for dependency management.

## 🛠️ Setup & Installation

To build and run this project, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone [Your-Repository-URL]
    ```

2.  **Create `local.properties` file:**
    In the root directory of the project, create a file named `local.properties`.

3.  **Add Amap API Key:**
    Open the `local.properties` file and add your Amap Web Service API Key in the following format:
    ```properties
    amap.key=YOUR_API_KEY_HERE
    ```

4.  **Open in Android Studio:**
    Open the project in a recent version of Android Studio.

5.  **Sync & Run:**
    Let Gradle sync the dependencies, then build and run the app on an emulator or a physical device.

## 🚀 Usage

- **Login**: Use the pre-seeded credentials to log in:
  - **Username**: `admin`
  - **Password**: `123`

- **View Performance Logs**: Open the **Logcat** window in Android Studio and filter by the tag `PerformanceSDK`. You will see real-time FPS and dropped frame counts printed every second.

- **Test ANR Monitoring**: On the main screen (after logging in), click the **[Trigger ANR]** button. The app UI will freeze for 8 seconds. After about 5 seconds, an ANR error message, including the main thread's stack trace, will be printed to Logcat (filter by `PerformanceSDK`).

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for details.
# My-Client
# My-Client
