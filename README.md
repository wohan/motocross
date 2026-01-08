my-app
├── backend
│   ├── src
│   │   ├── main
│   │   │   ├── java
│   │   │   │   └── com.example.backend
│   │   │   │       ├── BackendApplication.java
│   │   │   │       ├── controllers
│   │   │   │       │   ├── BackendController.java
│   │   │   │       │   ├── CompetitionController.java
│   │   │   │       │   └── SportsTrackController.java
│   │   │   │       ├── entities
│   │   │   │       │   ├── Competition.java
│   │   │   │       │   ├── PointImage.java
│   │   │   │       │   ├── Role.java
│   │   │   │       │   ├── SportsTrack.java
│   │   │   │       │   └── User.java
│   │   │   │       ├── exceptions
│   │   │   │       │   └── InvalidDataException.java
│   │   │   │       ├── repositories
│   │   │   │       │   ├── CompetitionRepository.java
│   │   │   │       │   ├── PointImageRepository.java
│   │   │   │       │   ├── SportsTrackRepository.java
│   │   │   │       │   └── UserRepository.java
│   │   │   │       ├── security
│   │   │   │       │   ├── JwtAuthenticationEntryPoint.java
│   │   │   │       │   ├── JwtTokenFilter.java
│   │   │   │       │   ├── JwtTokenProvider.java
│   │   │   │       │   └── UserPrincipal.java
│   │   │   │       └── services
│   │   │   │           ├── CompetitionService.java
│   │   │   │           ├── PointImageService.java
│   │   │   │           ├── SportsTrackService.java
│   │   │   │           └── UserService.java
│   │   │   └── resources
│   │   │       ├── application.properties
│   │   │       └── messages.properties
│   │   └── test
│   │       └── java
│   ├── pom.xml
│   └── Dockerfile
├── frontend
│   ├── src
│   │   ├── assets
│   │   ├── components
│   │   │   ├── App.jsx
│   │   │   ├── Competition.jsx
│   │   │   ├── CompetitionForm.jsx
│   │   │   ├── CompetitionList.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── LanguageSwitch.jsx
│   │   │   ├── LoginForm.jsx
│   │   │   ├── Map.jsx
│   │   │   ├── Navbar.jsx
│   │   │   ├── Point.jsx
│   │   │   ├── PointForm.jsx
│   │   │   ├── PointList.jsx
│   │   │   ├── Rating.jsx
│   │   │   ├── RegisterForm.jsx
│   │   │   └── Warning.jsx
│   │   ├── mobx
│   │   │   ├── competitionStore.js
│   │   │   ├── pointStore.js
│   │   │   └── userStore.js
│   │   ├── services
│   │   │   ├── competitionService.js
│   │   │   ├── pointService.js
│   │   │   └── userService.js
│   │   ├── utils
│   │   │  
