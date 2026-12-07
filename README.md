# Óvalo Fans - Frontend

Portal web oficial del Autódromo "Ciudad de Rafaela" y sistema de membresías **Óvalo Fans**.

> 🚧 **Estado:** MVP en desarrollo. Aún no está en producción.

## Visión

Hasta hoy, el fanático viene, paga su entrada y se va. Con Óvalo Fans, el fan se queda conectado con el club todo el año, lo que permite generar un ingreso constante durante las 52 semanas, independientemente del calendario de competencias.

## Niveles de membresía

| Nivel | Perfil | Descripción |
|-------|--------|-------------|
| **P3 fan** | El ahorro | Público local y socios del club. Los socios del Club Atlético de Rafaela acceden automáticamente. |
| **P2 fan** | La experiencia | Fanático tradicional que asiste a las carreras grandes. |
| **P1 fan** | La exclusividad | Fanático VIP / corporativo con trato especial. |

## Capturas

### Portal público

| Home | Calendario de eventos |
|:----:|:---------------------:|
| ![Home](docs/screenshots/home.png) | ![Calendario](docs/screenshots/calendario.png) |

| Noticias | Galería |
|:--------:|:-------:|
| ![Noticias](docs/screenshots/noticias.png) | ![Galería](docs/screenshots/galeria.png) |

### Registro y membresías

| Login / Registro | Elección de nivel |
|:----------------:|:-----------------:|
| ![Login](docs/screenshots/login.png) | ![Niveles](docs/screenshots/niveles.png) |

### Panel de administración

| Super Admin | Administrativo | Prensa |
|:-----------:|:--------------:|:------:|
| ![Super Admin](docs/screenshots/admin-superadmin.png) | ![Administrativo](docs/screenshots/admin-financiero.png) | ![Prensa](docs/screenshots/admin-prensa.png) | ![Prensa](docs/screenshots/admin-prensa-2.png) |

### Versión mobile

<p align="center">
  <img src="docs/screenshots/mobile-galeria.png" width="250" alt="Galeria mobile" />
  <img src="docs/screenshots/mobile-niveles.png" width="250" alt="Niveles mobile" />
</p>

## Funcionalidades (MVP)

**Portal web**
- Sitio institucional responsive: home, noticias, calendario dinámico, historia y galería de fotos.
- Registro y autenticación de usuarios.
- Elección del nivel de membresía y pago.
- Secciones exclusivas según nivel de membresía o permisos de usuario.

**Membresías y pagos**
- Flujo de alta y pago en no más de 4 pasos.
- Integración con Mercado Pago (link o QR dinámico, o suscripción mensual recurrente).

**Backoffice con tres roles**
- **Super Admin (técnico):** usuarios, seguridad y roles.
- **Administrativo (financiero):** planes, clientes, ingresos y validación manual de pagos.
- **Prensa (contenido):** noticias, fotos, calendario e historia.

## Tecnologías

- [React](https://react.dev/) + TypeScript
- [Vite](https://vitejs.dev/)
- ESLint
- [Otras librerías: React Router, Axios, Tailwind, etc.]

## Requisitos previos

- Node.js >= [versión, ej. 20]
- npm
- API del backend en ejecución (repositorio privado)

## Instalación

```bash
git clone  https://github.com/mardigitals/front-ovalo-fans
cd [carpeta]
npm install
```

## Variables de entorno

```bash
cp .env.example .env
```

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `VITE_API_URL` | URL base de la API | `http://localhost:3000` |
| `VITE_MP_PUBLIC_KEY` | Public key de Mercado Pago (si aplica) | `TEST-xxxxxxxx` |

> No subas el archivo `.env` al repositorio.

## Scripts

| Comando | Descripción |
|---------|-------------|
| `npm run dev` | Servidor de desarrollo con HMR |
| `npm run build` | Build de producción en `dist/` |
| `npm run preview` | Previsualiza el build localmente |
| `npm run lint` | Ejecuta ESLint |

## Estructura del proyecto

```
src/
├── assets/        # Imágenes y estáticos
├── components/    # Componentes reutilizables
├── pages/         # Vistas
├── services/      # Llamadas a la API
├── hooks/         # Custom hooks
└── main.tsx       # Punto de entrada
```

## Fuera del alcance de esta fase (V2)

- Shop (e-commerce de merchandising)
- Alquileres (reservas online del predio)
- Pago con tarjetas de crédito/débito
- Pago online de alquileres, entradas y merchandising

## Backend

La API está en un repositorio privado.

## Autor

Mario Ricotti - MAR Digitals - [LinkedIn](https://ar.linkedin.com/in/mario-ricotti)
