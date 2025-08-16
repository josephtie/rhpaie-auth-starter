# rhpaie-auth-starter
rhpaie-auth-starter/
 ├── .gitignore
 ├── README.md
 ├── pom.xml
 └── src/
     └── main/
         ├── java/com/cgeci/rhpaie/
         │   ├── RhPaieAuthApplication.java
         │   ├── config/
         │   │   └── DataInitializer.java
         │   ├── controller/
         │   │   └── AuthController.java
         │   ├── dto/
         │   │   ├── LoginRequest.java
         │   │   ├── RegisterRequest.java
         │   │   ├── RefreshRequest.java
         │   │   ├── AuthResponse.java
         │   │   └── ProfileDto.java
         │   ├── entity/
         │   │   ├── Role.java
         │   │   ├── RoleName.java
         │   │   ├── Utilisateur.java
         │   │   └── UtilisateurRole.java
         │   ├── repository/
         │   │   ├── UtilisateurRepository.java
         │   │   ├── RoleRepository.java
         │   │   └── UtilisateurRoleRepository.java
         │   ├── security/
         │   │   ├── JwtUtils.java
         │   │   ├── JwtAuthFilter.java
         │   │   ├── CustomUserDetailsService.java
         │   │   └── SecurityConfig.java
         │   └── service/
         │       └── AuthService.java
         └── resources/
             ├── application.yml
