# Arquitectura del proyecto

## Diagrama de relaciones

```mermaid
flowchart LR
    subgraph Navegador["Navegador (usuarios por rol)"]
        U1["Admin / manager"]
        U2["Cocinero / camarero"]
        U3["Cliente"]
    end

    subgraph Frontends["Frontends Angular 21"]
        A["web-admin<br/>localhost:4200"]
        E["web-empleados<br/>localhost:4201"]
        C["web-clientes<br/>localhost:4202"]
        S["web-shared<br/>(librería compartida:<br/>auth, interceptor, guards, RegisterComponent)"]
    end

    API["API Express 5<br/>localhost:3000/api/v1<br/>authenticate + authorize por rol"]

    subgraph Backend["Dentro de la API"]
        EMP["contexts/employee<br/>(hexagonal: login, registro)"]
        LAY["restaurant · dish · ingredient · order<br/>(routes → controllers → services → repos)"]
    end

    DB[("SQLite<br/>packages/api/resttek.db")]

    U1 -->|"HTTP"| A
    U2 -->|"HTTP"| E
    U3 -->|"HTTP"| C

    A -->|"proxy /api"| API
    E -->|"proxy /api"| API
    C -->|"proxy /api"| API

    S -.->|"importado desde src"| A
    S -.->|"importado desde src"| E
    S -.->|"importado desde src"| C

    API --> EMP
    API --> LAY
    EMP --> DB
    LAY --> DB
```

## URLs (con el servidor en marcha)

| Aplicación    | URL para abrir en el navegador | Rol / vistas                                              |
|---------------|--------------------------------|-----------------------------------------------------------|
| web-admin     | http://localhost:4200          | Restaurantes, platos, ingredientes, empleados, dashboard  |
| web-empleados | http://localhost:4201          | Cocina `/cocina`, barra `/barra`, salón `/salon`          |
| web-clientes  | http://localhost:4202          | Explorar restaurantes, menú, carrito, mis pedidos         |
| API           | http://localhost:3000/api/v1   | No se abre en el navegador; los frontends la llaman vía `/api` |

Abre siempre los frontends por su puerto. La API debe estar levantada, porque el proxy de cada app reenvía `/api` a `localhost:3000`.

## Comandos para lanzarlo

Desde la raíz del repo:

```bash
# 1. Instalar dependencias (una sola vez, en la raíz)
npm install

# 2. Cargar datos de prueba (idempotente, opcional)
npm run seed

# 3. Levantar la API (terminal 1)
npm run dev:api

# 4. Levantar los frontends que necesites (terminales 2, 3 y 4)
npm run dev:admin        # http://localhost:4200
npm run dev:empleados    # http://localhost:4201
npm run dev:clientes     # http://localhost:4202
```

Las credenciales de prueba están en el README. La contraseña es igual al email.
