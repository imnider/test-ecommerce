# 🛒 Test E-Commerce — Angular

Aplicación e-commerce construida con **Angular** (standalone components), que implementa una arquitectura clara separada en zonas pública y privada, con autenticación basada en JWT, interceptores HTTP, guards de ruta y un servicio genérico reutilizable.

---

## 📁 Estructura del Proyecto

```
src/
├── app/
│   ├── core/
│   │   ├── guards/           # Protección de rutas
│   │   ├── interceptors/     # Interceptores HTTP (auth + errores)
│   │   ├── layout/
│   │   │   ├── public/       # Layout público (header, navbar, footer)
│   │   │   └── private/      # Layout privado (sidebar, topbar)
│   │   └── services/         # Servicio genérico base
│   ├── features/
│   │   ├── interfaces/       # Interfaces TypeScript (Product, Cart, Login)
│   │   ├── pages/
│   │   │   ├── public/       # Páginas públicas (Home, Login, Products, About, Contact)
│   │   │   └── private/      # Páginas privadas (Dashboard, Products CRUD, Carts CRUD)
│   │   └── services/         # Servicios de negocio (Auth, Product, Cart)
│   └── shared/
│       ├── constants/        # Constantes (brands, categories)
│       └── helpers/          # Helpers reutilizables (handleRequest)
├── environment/
│   └── environment.ts        # Variables de entorno
└── styles.scss               # Estilos globales
```

---

## 🔐 Autenticación y Guard

### `auth.guard.ts`

Ubicado en `src/app/core/guards/auth.guard.ts`, este guard es una función funcional (`CanActivateFn`) que protege las rutas del área privada (`/admin/**`).

**¿Cómo funciona?**

1. Lee el token JWT del `localStorage` usando la clave definida en `environment.tokenKey`.
2. Si el token existe, permite el acceso (`return true`).
3. Si no existe, redirige al usuario a `/login` usando `router.createUrlTree`.

```typescript
export const authGuard: CanActivateFn = () => {
  const router = inject(Router);
  const token = localStorage.getItem(environment.tokenKey);

  if (token) {
    return true;
  }

  return router.createUrlTree(['/login']);
};
```

> ✅ Usa el patrón moderno de Angular con `inject()` en lugar de constructor injection, compatible con standalone components.

---

## 🔁 Interceptores HTTP

Ubicados en `src/app/core/interceptors/`, hay dos interceptores:

### `auth.interceptor.ts`

Añade automáticamente el token JWT al header `Authorization` de cada petición HTTP saliente.

- Lee el token del `AuthService`.
- Clona la request original y agrega `Authorization: Bearer <token>`.
- Esto evita tener que añadir el header manualmente en cada llamada al API.

### `error.interceptor.ts`

Intercepta las respuestas HTTP con errores y centraliza su manejo.

- Captura errores HTTP (4xx, 5xx).
- Puede manejar el `401 Unauthorized` para redirigir al login automáticamente.
- Devuelve un observable con el error para que los componentes puedan reaccionar si lo necesitan.

> 💡 Ambos interceptores están registrados en `app.config.ts` usando `provideHttpClient(withInterceptors([...]))`, el enfoque funcional de Angular 17+.

---

## 🧩 Layouts

El proyecto usa dos layouts distintos que actúan como "envolturas" para las páginas.

### Layout Público — `PublicLayoutComponent`

Ubicado en `src/app/core/layout/public/public-layout/`.

Contiene:

- **`PublicHeaderComponent`** — Encabezado con logo y acciones (ej. carrito, login).
- **`PublicNavbarComponent`** — Barra de navegación con links a Home, Products, About, Contact.
- **`PublicFooterComponent`** — Pie de página con información general.
- Un `<router-outlet>` central donde se renderizan las páginas públicas.

### Layout Privado — `PrivateLayout`

Ubicado en `src/app/core/layout/private/private-layout/`.

Contiene:

- **`SidebarComponent`** — Menú lateral con navegación al Dashboard, Products y Carts.
- **`TopbarComponent`** — Barra superior con info del usuario y botón de logout.
- Un `<router-outlet>` para las páginas del panel de administración.

---

## 🛣️ Enrutamiento

### `app.routes.ts`

El enrutamiento está dividido en dos grandes zonas:

#### Zona Pública (`/`)

| Ruta        | Componente           |
| ----------- | -------------------- |
| `/home`     | `HomeComponent`      |
| `/about`    | `AboutUsComponent`   |
| `/contact`  | `ContactUsComponent` |
| `/products` | `ProductList`        |
| `/login`    | `LoginComponent`     |

#### Zona Privada (`/admin`) — Protegida por `authGuard`

| Ruta               | Componente           |
| ------------------ | -------------------- |
| `/admin/dashboard` | `DashboardComponent` |
| `/admin/products`  | `PrivateProductList` |
| `/admin/carts`     | `PrivateCartList`    |
| `/admin/carts/:id` | `CartDetail`         |

> ⚡ Todas las rutas usan **lazy loading** (`loadComponent`) para cargar los componentes solo cuando se navega a ellos, optimizando el bundle inicial.

---

## ⚙️ Servicios

### `GenericService<T>` — `src/app/core/services/generic.service.ts`

Clase abstracta genérica que encapsula las operaciones CRUD básicas. Todos los servicios de entidades la extienden.

```typescript
export abstract class GenericService<T> {
  protected readonly http = inject(HttpClient);

  constructor(protected apiURL: string) {}

  getAll(): Observable<T[]>;
  getById(id: string): Observable<T>;
  create(payload: Partial<T>): Observable<T>;
  update(id: number, payload: Partial<T>): Observable<T>;
  delete(id: number): Observable<void>;
}
```

**Beneficios:**

- Evita duplicar código CRUD en cada servicio.
- Solo se pasa la URL del endpoint al constructor.
- Completamente tipado con genéricos TypeScript.

### `AuthService` — `src/app/features/services/auth.service.ts`

Servicio de autenticación que usa **Signals** de Angular para el estado reactivo.

```typescript
@Injectable({ providedIn: 'root' })
export class AuthService {
  private _token = signal<string | null>(localStorage.getItem(this.TOKEN_KEY));

  isAuthenticated = computed(() => !!this._token());
  token = computed(() => this._token());
  user = computed(() => this._user());
  payload = computed<JwtPayload | null>(() => /* decode JWT */);

  login(credentials: LoginRequest): Observable<LoginResponse>
  logout(router: any): void
  getToken(): string | null
}
```

**Características:**

- Usa `signal()` para el estado del token y usuario — reactivo y sin necesidad de BehaviorSubject.
- `isAuthenticated` es un `computed()` que se actualiza automáticamente cuando el token cambia.
- Decodifica el JWT manualmente con `atob()` para extraer el payload sin librerías externas.
- Persiste el token en `localStorage` y lo sincroniza con el signal.

### `ProductService` y `CartService`

Extienden `GenericService<T>` pasando la URL correspondiente del API. Heredan todos los métodos CRUD sin necesidad de reimplementarlos.

---

## 🌐 Entorno

### `src/environment/environment.ts`

```typescript
export const environment = {
  production: false,
  apiUrl: 'https://dummyapi.codesmash.in/api',
  tokenKey: 'ecommerce',
};
```

La aplicación consume una **Dummy API** (`dummyapi.codesmash.in`) que simula un backend real con endpoints de autenticación, productos y carritos.

---

## 📐 Interfaces TypeScript

### `product.interface.ts`

Define la estructura de un producto (id, nombre, precio, categoría, imagen, etc.).

### `cart.interface.ts`

Define la estructura de un carrito de compras y sus items.

### `login.interface.ts`

Define `LoginRequest` (username + password) y `LoginResponse` (token + username), así como `JwtPayload` para el contenido decodificado del token.

---

## 📄 Páginas Públicas

| Página               | Descripción                                         |
| -------------------- | --------------------------------------------------- |
| `HomeComponent`      | Landing page con productos destacados               |
| `ProductList`        | Catálogo de productos visible para todos            |
| `LoginComponent`     | Formulario de autenticación con validación reactiva |
| `AboutUsComponent`   | Información de la empresa                           |
| `ContactUsComponent` | Formulario de contacto                              |

---

## 🔒 Páginas Privadas (Admin)

| Página               | Descripción                                            |
| -------------------- | ------------------------------------------------------ |
| `DashboardComponent` | Vista general del panel de administración              |
| `PrivateProductList` | Listado de productos con acciones CRUD                 |
| `ProductForm`        | Formulario para crear/editar productos                 |
| `ProductConfirm`     | Modal de confirmación para eliminar un producto        |
| `PrivateCartList`    | Listado de carritos con filtros y paginación           |
| `CartDetail`         | Detalle de un carrito con sus productos                |
| `CartForm`           | Formulario para crear/editar un carrito                |
| `CartProductForm`    | Formulario para agregar/editar productos en un carrito |
| `CartConfirm`        | Modal de confirmación para eliminar un carrito         |

---

## 🚀 Instalación y Uso

```bash
# Clonar el repositorio
git clone https://github.com/imnider/test-ecommerce.git
cd test-ecommerce

# Instalar dependencias
npm install

# Iniciar el servidor de desarrollo
npm start
# → http://localhost:4200
```

### Credenciales de prueba

Usar las credenciales aceptadas por `https://dummyapi.codesmash.in/api/auth/login`.

---

## 🏗️ Tecnologías

| Tecnología          | Uso                                      |
| ------------------- | ---------------------------------------- |
| **Angular 17+**     | Framework principal                      |
| **TypeScript**      | Tipado estático                          |
| **RxJS**            | Programación reactiva (HTTP, operadores) |
| **Angular Signals** | Estado reactivo en `AuthService`         |
| **Angular Router**  | Navegación y lazy loading                |
| **HttpClient**      | Peticiones HTTP al API                   |
| **SCSS**            | Estilos por componente                   |

---

## 🗂️ Constantes Compartidas

- **`brands.constants.ts`** — Lista de marcas disponibles para los productos.
- **`categories.constants.ts`** — Categorías de productos usadas en filtros y formularios.

---

## 📌 Patrones y Buenas Prácticas

- **Standalone Components** — Sin NgModules, cada componente se importa directamente.
- **Lazy Loading** — Todos los componentes se cargan bajo demanda.
- **Functional Guards & Interceptors** — Siguiendo el estilo moderno de Angular.
- **Señales (Signals)** — Para estado reactivo sin overhead de observables.
- **Genéricos TypeScript** — `GenericService<T>` elimina duplicación en servicios CRUD.
- **Separación Public/Private** — Layouts, rutas y páginas claramente separados por zona de acceso.
