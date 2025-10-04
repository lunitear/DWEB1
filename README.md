
```
ProyectoLlaveros
├─ backend-CDW
│  ├─ .mvn
│  │  └─ wrapper
│  │     └─ maven-wrapper.properties
│  ├─ credencial-test.pdf
│  ├─ mvnw
│  ├─ mvnw.cmd
│  ├─ pom.xml
│  ├─ src
│  │  ├─ main
│  │  │  ├─ java
│  │  │  │  └─ com
│  │  │  │     └─ example
│  │  │  │        └─ cybermercado
│  │  │  │           ├─ application
│  │  │  │           │  ├─ dto
│  │  │  │           │  │  ├─ AuthenticationRequest.java
│  │  │  │           │  │  ├─ AuthenticationResponse.java
│  │  │  │           │  │  ├─ biometric
│  │  │  │           │  │  │  ├─ BiometricRequest.java
│  │  │  │           │  │  │  └─ BiometricResponse.java
│  │  │  │           │  │  ├─ ErrorResponse.java
│  │  │  │           │  │  ├─ mapper
│  │  │  │           │  │  │  └─ ProductoMapper.java
│  │  │  │           │  │  ├─ notificacion
│  │  │  │           │  │  │  ├─ AsignacionMetodoRequest.java
│  │  │  │           │  │  │  └─ AsignacionMetodoResponse.java
│  │  │  │           │  │  ├─ ProductoDTO.java
│  │  │  │           │  │  ├─ RegisterRequest.java
│  │  │  │           │  │  ├─ StoredProcedureResult.java
│  │  │  │           │  │  └─ UserDto.java
│  │  │  │           │  ├─ exceptions
│  │  │  │           │  │  ├─ BiometricAuthenticationException.java
│  │  │  │           │  │  ├─ InvalidImageFormatException.java
│  │  │  │           │  │  ├─ ResourceNotFoundException.java
│  │  │  │           │  │  └─ UserRegistrationException.java
│  │  │  │           │  └─ services
│  │  │  │           │     ├─ AsignacionMetodoService.java
│  │  │  │           │     ├─ AuthenticationService.java
│  │  │  │           │     ├─ EmailService.java
│  │  │  │           │     ├─ JwtService.java
│  │  │  │           │     ├─ PdfService.java
│  │  │  │           │     ├─ ProductoService.java
│  │  │  │           │     └─ UserDetailsServiceImpl.java
│  │  │  │           ├─ CybermercadoApplication.java
│  │  │  │           ├─ domain
│  │  │  │           │  ├─ model
│  │  │  │           │  │  ├─ AsignacionMetodoNotificacion.java
│  │  │  │           │  │  ├─ EstadoProducto.java
│  │  │  │           │  │  ├─ MetodoNotificacion.java
│  │  │  │           │  │  ├─ Producto.java
│  │  │  │           │  │  ├─ Roles.java
│  │  │  │           │  │  └─ User.java
│  │  │  │           │  └─ repository
│  │  │  │           │     ├─ AsignacionMetodoNotificacionRepository.java
│  │  │  │           │     ├─ MetodoNotificacionRepository.java
│  │  │  │           │     ├─ ProductoRepository.java
│  │  │  │           │     ├─ RolesRepository.java
│  │  │  │           │     ├─ UserRepository.java
│  │  │  │           │     ├─ UserRepositoryCustom.java
│  │  │  │           │     └─ UserRepositoryImpl.java
│  │  │  │           ├─ infrastructure
│  │  │  │           │  ├─ config
│  │  │  │           │  │  ├─ AppConfig.java
│  │  │  │           │  │  ├─ JwtAuthenticationFilter.java
│  │  │  │           │  │  └─ SecurityConfig.java
│  │  │  │           │  └─ web
│  │  │  │           │     └─ controller
│  │  │  │           │        ├─ AsignacionMetodoController.java
│  │  │  │           │        ├─ AuthController.java
│  │  │  │           │        ├─ GlobalExceptionHandler.java
│  │  │  │           │        └─ ProductoController.java
│  │  │  │           └─ PdfValidator.java
│  │  │  └─ resources
│  │  │     ├─ application.properties
│  │  │     └─ static
│  │  │        └─ user1.jpg
│  │  └─ test
│  │     └─ java
│  │        └─ com
│  │           └─ example
│  │              └─ cybermercado
│  │                 ├─ BcryptTest.java
│  │                 ├─ CybermercadoApplicationTests.java
│  │                 └─ PdfServiceTest.java
│  └─ target
│     ├─ classes
│     │  ├─ application.properties
│     │  ├─ com
│     │  │  └─ example
│     │  │     └─ cybermercado
│     │  │        ├─ application
│     │  │        │  ├─ dto
│     │  │        │  │  ├─ AuthenticationRequest$AuthenticationRequestBuilder.class
│     │  │        │  │  ├─ AuthenticationRequest.class
│     │  │        │  │  ├─ AuthenticationResponse$AuthenticationResponseBuilder.class
│     │  │        │  │  ├─ AuthenticationResponse.class
│     │  │        │  │  ├─ biometric
│     │  │        │  │  │  ├─ BiometricRequest$BiometricRequestBuilder.class
│     │  │        │  │  │  ├─ BiometricRequest.class
│     │  │        │  │  │  ├─ BiometricResponse$BiometricResponseBuilder.class
│     │  │        │  │  │  └─ BiometricResponse.class
│     │  │        │  │  ├─ ErrorResponse$ErrorResponseBuilder.class
│     │  │        │  │  ├─ ErrorResponse.class
│     │  │        │  │  ├─ mapper
│     │  │        │  │  │  └─ ProductoMapper.class
│     │  │        │  │  ├─ notificacion
│     │  │        │  │  │  ├─ AsignacionMetodoRequest$AsignacionMetodoRequestBuilder.class
│     │  │        │  │  │  ├─ AsignacionMetodoRequest.class
│     │  │        │  │  │  ├─ AsignacionMetodoResponse$AsignacionMetodoResponseBuilder.class
│     │  │        │  │  │  └─ AsignacionMetodoResponse.class
│     │  │        │  │  ├─ ProductoDTO.class
│     │  │        │  │  ├─ RegisterRequest$RegisterRequestBuilder.class
│     │  │        │  │  ├─ RegisterRequest.class
│     │  │        │  │  ├─ StoredProcedureResult$StoredProcedureResultBuilder.class
│     │  │        │  │  ├─ StoredProcedureResult.class
│     │  │        │  │  ├─ UserDto$UserDtoBuilder.class
│     │  │        │  │  └─ UserDto.class
│     │  │        │  ├─ exceptions
│     │  │        │  │  ├─ BiometricAuthenticationException.class
│     │  │        │  │  ├─ InvalidImageFormatException.class
│     │  │        │  │  ├─ ResourceNotFoundException.class
│     │  │        │  │  └─ UserRegistrationException.class
│     │  │        │  └─ services
│     │  │        │     ├─ AsignacionMetodoService.class
│     │  │        │     ├─ AuthenticationService.class
│     │  │        │     ├─ EmailService.class
│     │  │        │     ├─ JwtService.class
│     │  │        │     ├─ PdfService.class
│     │  │        │     ├─ ProductoService.class
│     │  │        │     └─ UserDetailsServiceImpl.class
│     │  │        ├─ CybermercadoApplication.class
│     │  │        ├─ domain
│     │  │        │  ├─ model
│     │  │        │  │  ├─ AsignacionMetodoNotificacion$AsignacionMetodoNotificacionBuilder.class
│     │  │        │  │  ├─ AsignacionMetodoNotificacion.class
│     │  │        │  │  ├─ EstadoProducto.class
│     │  │        │  │  ├─ MetodoNotificacion$MetodoNotificacionBuilder.class
│     │  │        │  │  ├─ MetodoNotificacion.class
│     │  │        │  │  ├─ Producto$ProductoBuilder.class
│     │  │        │  │  ├─ Producto.class
│     │  │        │  │  ├─ Roles$RolesBuilder.class
│     │  │        │  │  ├─ Roles.class
│     │  │        │  │  ├─ User$UserBuilder.class
│     │  │        │  │  └─ User.class
│     │  │        │  └─ repository
│     │  │        │     ├─ AsignacionMetodoNotificacionRepository.class
│     │  │        │     ├─ MetodoNotificacionRepository.class
│     │  │        │     ├─ ProductoRepository.class
│     │  │        │     ├─ RolesRepository.class
│     │  │        │     ├─ UserRepository.class
│     │  │        │     ├─ UserRepositoryCustom.class
│     │  │        │     └─ UserRepositoryImpl.class
│     │  │        ├─ infrastructure
│     │  │        │  ├─ config
│     │  │        │  │  ├─ AppConfig.class
│     │  │        │  │  ├─ JwtAuthenticationFilter.class
│     │  │        │  │  └─ SecurityConfig.class
│     │  │        │  └─ web
│     │  │        │     └─ controller
│     │  │        │        ├─ AsignacionMetodoController.class
│     │  │        │        ├─ AuthController.class
│     │  │        │        ├─ GlobalExceptionHandler.class
│     │  │        │        └─ ProductoController.class
│     │  │        └─ PdfValidator.class
│     │  └─ static
│     │     └─ user1.jpg
│     ├─ generated-sources
│     │  └─ annotations
│     ├─ generated-test-sources
│     │  └─ test-annotations
│     └─ test-classes
│        └─ com
│           └─ example
│              └─ cybermercado
│                 ├─ BcryptTest.class
│                 ├─ CybermercadoApplicationTests.class
│                 └─ PdfServiceTest.class
└─ frontend-CDW
   ├─ .editorconfig
   ├─ .postcssrc.json
   ├─ angular.json
   ├─ package-lock.json
   ├─ package.json
   ├─ public
   │  ├─ biometric-icon.png
   │  ├─ biometric-icon.svg
   │  ├─ favicon.ico
   │  └─ filtro1.png
   ├─ README.md
   ├─ src
   │  ├─ app
   │  │  ├─ app.config.ts
   │  │  ├─ app.css
   │  │  ├─ app.html
   │  │  ├─ app.routes.ts
   │  │  ├─ app.spec.ts
   │  │  ├─ app.ts
   │  │  ├─ auth
   │  │  │  └─ login
   │  │  │     └─ login.html
   │  │  ├─ components
   │  │  │  ├─ navbar
   │  │  │  │  ├─ navbar.css
   │  │  │  │  ├─ navbar.html
   │  │  │  │  ├─ navbar.spec.ts
   │  │  │  │  └─ navbar.ts
   │  │  │  ├─ product-card
   │  │  │  │  ├─ product-card.css
   │  │  │  │  ├─ product-card.html
   │  │  │  │  ├─ product-card.spec.ts
   │  │  │  │  └─ product-card.ts
   │  │  │  └─ shopping-cart
   │  │  │     ├─ shopping-cart.css
   │  │  │     ├─ shopping-cart.html
   │  │  │     ├─ shopping-cart.spec.ts
   │  │  │     └─ shopping-cart.ts
   │  │  ├─ dtos
   │  │  │  ├─ entities
   │  │  │  │  ├─ paginate-response.entity.ts
   │  │  │  │  ├─ product.entity.ts
   │  │  │  │  └─ user.entity.ts
   │  │  │  └─ response
   │  │  │     └─ login.response.ts
   │  │  ├─ guards
   │  │  │  ├─ auth-guard.spec.ts
   │  │  │  ├─ auth-guard.ts
   │  │  │  ├─ public-guard.ts
   │  │  │  ├─ verify-token-guard.spec.ts
   │  │  │  └─ verify-token-guard.ts
   │  │  ├─ pages
   │  │  │  ├─ admin
   │  │  │  │  └─ dashboard
   │  │  │  │     ├─ dashboard.css
   │  │  │  │     ├─ dashboard.html
   │  │  │  │     ├─ dashboard.spec.ts
   │  │  │  │     └─ dashboard.ts
   │  │  │  ├─ auth
   │  │  │  │  ├─ login
   │  │  │  │  │  ├─ login.css
   │  │  │  │  │  ├─ login.html
   │  │  │  │  │  ├─ login.spec.ts
   │  │  │  │  │  └─ login.ts
   │  │  │  │  ├─ not-found
   │  │  │  │  │  ├─ not-found.css
   │  │  │  │  │  ├─ not-found.html
   │  │  │  │  │  ├─ not-found.spec.ts
   │  │  │  │  │  └─ not-found.ts
   │  │  │  │  └─ register
   │  │  │  │     ├─ register.css
   │  │  │  │     ├─ register.html
   │  │  │  │     ├─ register.spec.ts
   │  │  │  │     └─ register.ts
   │  │  │  └─ store
   │  │  │     ├─ checkout
   │  │  │     │  ├─ checkout.css
   │  │  │     │  ├─ checkout.html
   │  │  │     │  └─ checkout.ts
   │  │  │     └─ home
   │  │  │        ├─ home.css
   │  │  │        ├─ home.html
   │  │  │        ├─ home.spec.ts
   │  │  │        └─ home.ts
   │  │  └─ services
   │  │     ├─ auth.interceptor.ts
   │  │     ├─ auth.spec.ts
   │  │     ├─ auth.ts
   │  │     ├─ cart.ts
   │  │     ├─ product.service.ts
   │  │     ├─ storage.spec.ts
   │  │     └─ storage.ts
   │  ├─ environments
   │  │  ├─ environment.prod.ts
   │  │  └─ environment.ts
   │  ├─ index.html
   │  ├─ main.ts
   │  └─ styles.css
   ├─ tailwind.config.js
   ├─ tsconfig.app.json
   ├─ tsconfig.json
   └─ tsconfig.spec.json

```# DWEB1
