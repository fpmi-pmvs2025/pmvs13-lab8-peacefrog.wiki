# Application Structure

## Overview
The application uses MVVM architecture and basic Android development components.

## File Structure
```
guess_the_car/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/guess_the_car/
│   │   │   │   ├── data/
│   │   │   │   │   ├── repository/
│   │   │   │   │   └── local/
│   │   │   │   ├── ui/
│   │   │   │   │   ├── theme/
│   │   │   │   │   └── screens/
│   │   │   │   └── viewmodel/
│   │   │   └── res/
│   │   └── test/
│   └── build.gradle.kts
└── data/
    ├── Car_Logo_Dataset/
    └── cars.json
```

## Main Components

### Data Layer
- **Repository**: Data operations
- **Local**: Room database

### UI Layer
- **Theme**: Styles and themes
- **Screens**: Application screens

### ViewModel
- State management
- Business logic 