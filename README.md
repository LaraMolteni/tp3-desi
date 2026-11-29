# Sistema de gestión para centro de distribución de alimentos

Aplicación web para el **Centro de distribución "El Jacaranda"**, que organiza la asistencia alimentaria a familias: registro de familias e integrantes, recetas, control de stock de ingredientes, preparaciones y entrega de raciones.

Trabajo práctico grupal de la **Tecnicatura Universitaria en Tecnologías de la Información (UTN – FRSF)**.

<!-- Agregá una captura del menú principal, por ejemplo:
![Menú principal](docs/menu-principal.png) -->

## Funcionalidades

- **Familias:** alta, edición y listado de familias asistidas y sus integrantes.
- **Ingredientes:** gestión del inventario con stock disponible.
- **Recetas:** definición de recetas con sus ingredientes y cantidades por ración.
- **Preparaciones:** registro de preparaciones, con validación de stock suficiente y descuento automático de ingredientes.
- **Entrega de alimentos:** registro de raciones entregadas a cada familia, con reglas de negocio:
  - la cantidad de raciones debe ser positiva;
  - una familia no puede recibir dos entregas el mismo día;
  - no se pueden entregar más raciones que integrantes activos tenga la familia;
  - no se puede entregar más de lo que queda disponible en la preparación.

## Tecnologías

- **Backend:** Java 21, Spring Boot 3 (Spring Web, Spring Data JPA)
- **Base de datos:** MySQL 8
- **Vistas:** Thymeleaf, Bulma CSS
- **Herramientas:** Maven, Docker / Docker Compose, Git

## Arquitectura

Organizado en capas:

```
src/main/java/desi/tp/
├── entidades/      # Modelo de dominio (JPA)
├── accesoDatos/    # Repositorios (Spring Data JPA)
├── servicios/      # Lógica de negocio y validaciones
├── presentacion/   # Controladores, formularios y DTOs
└── config/         # Carga inicial de datos
```

## Cómo ejecutarlo

**Requisitos:** Java 21, Maven y Docker (o MySQL 8 instalado).

1. Levantar la base de datos:
   ```sh
   docker compose up -d
   ```
2. Revisar los datos de conexión en `src/main/resources/application.properties` y ajustarlos a tu entorno si hace falta.
3. Ejecutar la aplicación:
   ```sh
   mvn spring-boot:run
   ```
4. Abrir [http://localhost:8080](http://localhost:8080).

## Equipo

Desarrollado en equipo junto a [@NicolasJEngler](https://github.com/NicolasJEngler), [@martinagorosito](https://github.com/martinagorosito) y [@martipg](https://github.com/martipg).

<!-- Opcional: agregá una sección "Mi aporte" con las partes que desarrollaste vos. -->
