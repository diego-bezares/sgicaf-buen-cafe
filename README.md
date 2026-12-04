# sgicaf-buen-cafe

esta es la estructura que gemini me recomendo

sgicaf-buen-cafe/
├── backend/                              # Proyecto Spring Boot con Gradle
│   ├── gradle/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/buencafe/sgicaf/
│   │   │   │   ├── config/               # CORS, Seguridad, Swagger
│   │   │   │   ├── controller/           # Endpoints REST (ComandaController, etc.)
│   │   │   │   ├── dto/                  # Objetos de transferencia (Request/Response)
│   │   │   │   ├── model/                # Entidades JPA (Comanda, Producto, Mesa, etc.)
│   │   │   │   ├── repository/           # Interfaces Spring Data JPA
│   │   │   │   └── service/              # Lógica de negocio (derivación cocina/barra)
│   │   │   └── resources/
│   │   │       ├── application.properties.example  # Plantilla sin claves reales
│   │   │       └── application.properties          # Ignorado en Git (claves locales)
│   │   └── test/                         # Pruebas unitarias (JUnit)
│   ├── build.gradle
│   ├── gradlew
│   ├── gradlew.bat
│   └── settings.gradle
├── frontend/                             # Proyecto Vue 3 (Vite)
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/                   # Componentes reutilizables (TicketCard, etc.)
│   │   ├── router/                       # Vue Router (rutas por rol)
│   │   ├── services/                     # Llamadas Axios a la API Spring Boot
│   │   ├── stores/                       # Pinia (estado de sesión y carrito/comanda)
│   │   └── views/                        # Pantallas (MeseroView, CocinaView, CajaView)
│   ├── .env.example
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── database/                             # Requisito de entrega final (Hito 3 y 4)
│   ├── 01_schema.sql                     # Creación de tablas en MySQL
│   └── 02_seed.sql                       # Datos de prueba (20 mesas, 5 meseros, productos)
├── docs/                                 # Informes y diagramas de Hitos 1, 2 y 3
├── .gitignore
└── README.md
