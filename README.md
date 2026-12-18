# CRUD de Productos con Docker Compose y MariaDB (Primary + Réplica)

Aplicación web distribuida para gestionar un catálogo de productos (crear, listar, editar y eliminar) con **separación de lecturas y escrituras** sobre MariaDB replicado, orquestada íntegramente con Docker Compose.

- **Frontend:** HTML + CSS + Vanilla JavaScript servido con Nginx (`http://localhost:3000`).
- **Backend:** API REST en Node.js + Express (`http://localhost:8080`) que envía escrituras al nodo primario y lecturas a la réplica.
- **Base de datos:** Dos instancias de MariaDB 11 (`db-primary` en el puerto `3306` y `db-replica` en solo lectura en el puerto `3307`) sincronizadas mediante replicación GTID.

---

## Arquitectura

```mermaid
flowchart LR
    U["Navegador"] -->|"GET :3000"| FE["frontend (nginx:alpine)"]
    U -->|"fetch :8080/products"| BE["backend (node:22-alpine)"]
    BE -->|"POST / PUT / DELETE (primaryPool)"| PRI[("db-primary :3306")]
    BE -->|"GET (replicaPool)"| REP[("db-replica :3306 / host :3307")]
    PRI -->|"Binlog ROW + GTID"| REP
```

| Servicio | Origen / Imagen | Tecnología | Puerto host → contenedor | Responsabilidad |
|---|---|---|---|---|
| `frontend` | `./frontend/Dockerfile` (`nginx:alpine`) | HTML / Vanilla JS | `3000` → `80` | Servir la interfaz web estática |
| `backend` | `./backend/Dockerfile` (`node:22-alpine`) | Node.js + Express 5 + `mysql2` | `8080` → `8080` | Exponer la API REST `/products` |
| `db-primary` | `mariadb:11` | MariaDB (lectura/escritura) | `3306` → `3306` | Recibir `INSERT`, `UPDATE`, `DELETE` y emitir binlog |
| `db-replica` | `mariadb:11` | MariaDB (`--read-only=1`) | `3307` → `3306` | Atender consultas `SELECT` replicadas desde `db-primary` |

---

## Estructura del proyecto

```text
repaso_productos_sencilla/
├── docker-compose.yml                # Orquestación de los 4 servicios y volúmenes persistentes
├── README.md                         # Documentación del proyecto
├── db/
│   ├── init-primary/
│   │   ├── 01-replica-user.sql       # Usuario 'repl' con privilegios REPLICATION SLAVE
│   │   └── schema.sql                # Definición de la tabla products
│   └── init-replica/
│       └── 01-setup-replica.sh       # Configuración CHANGE MASTER TO y START SLAVE
├── backend/
│   ├── .dockerignore                 # Excluye node_modules del contexto de build
│   ├── Dockerfile                    # Imagen Node 22 Alpine para la API
│   ├── package.json                  # Dependencias (express, mysql2, cors) y script start
│   ├── package-lock.json             # Versiones exactas de dependencias
│   ├── db.js                         # Pools primaryPool y replicaPool
│   └── index.js                      # Rutas CRUD y validación de productos
└── frontend/
    ├── Dockerfile                    # Imagen Nginx Alpine para servir archivos estáticos
    ├── index.html                    # Formulario y tabla de productos
    └── main.js                       # Lógica cliente con fetch hacia la API
```

---

## Inicio rápido

### Requisitos previos

- Docker y Docker Compose v2 (`docker compose`).

### Pasos para ejecutar

1. Construir las imágenes y levantar los contenedores en segundo plano:

```sh
docker compose up -d --build
```

> [!NOTE]
> Cuando los volúmenes `primary_data` y `replica_data` están vacíos (primer arranque), MariaDB ejecuta automáticamente los archivos montados en `/docker-entrypoint-initdb.d/`:
> - En `db-primary`: `01-replica-user.sql` y `schema.sql`.
> - En `db-replica`: `01-setup-replica.sh`.

2. Si los volúmenes ya existían y necesitas aplicar el esquema manualmente en `db-primary`:

```sh
docker compose exec db-primary mariadb -u app -psecret appdb -e "source /docker-entrypoint-initdb.d/schema.sql"
```

3. Abrir la interfaz web en el navegador:

```text
http://localhost:3000
```

4. Para detener los servicios (o limpiar volúmenes y empezar desde cero):

```sh
# Detener manteniendo los datos
docker compose down

# Detener y eliminar volúmenes (reinicia la inicialización de las bases)
docker compose down -v
```

---

## Creación de la aplicación paso a paso

Esta sección explica cómo se construyó cada capa de la aplicación desde cero.

### Paso 1: Scripts de inicialización de base de datos (`db/`)

1. **Usuario de replicación en el primario (`db/init-primary/01-replica-user.sql`)**
   Crea el usuario `'repl'@'%'` (contraseña `secret`) con permiso `REPLICATION SLAVE` para que la réplica pueda leer el log binario del nodo primario:

   ```sql
   CREATE USER IF NOT EXISTS 'repl'@'%' IDENTIFIED BY 'secret';
   GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
   FLUSH PRIVILEGES;
   ```

2. **Esquema de datos (`db/init-primary/schema.sql`)**
   Define la tabla `products` con restricciones de integridad para precio y stock no negativos:

   ```sql
   CREATE TABLE IF NOT EXISTS products (
       id         INT AUTO_INCREMENT PRIMARY KEY,
       name       VARCHAR(120) NOT NULL,
       price      DECIMAL(10, 2) NOT NULL CHECK (price >= 0),
       stock      INT NOT NULL DEFAULT 0 CHECK (stock >= 0),
       created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
   );
   ```

3. **Configuración de la réplica (`db/init-replica/01-setup-replica.sh`)**
   Conecta `db-replica` contra el hostname interno `db-primary` usando GTID (`MASTER_USE_GTID=slave_pos`) e inicia el hilo de replicación:

   ```sh
   #!/bin/sh
   mariadb -u root -p"$MARIADB_ROOT_PASSWORD" <<-EOSQL
     CHANGE MASTER TO
       MASTER_HOST='db-primary',
       MASTER_USER='repl',
       MASTER_PASSWORD='secret',
       MASTER_USE_GTID=slave_pos;
     START SLAVE;
   EOSQL
   ```

---

### Paso 2: Backend API REST (`backend/`)

1. **Configuración del paquete (`backend/package.json`)**
   Se habilita soporte nativo de ES Modules (`"type": "module"`), el script `"start": "node index.js"` y tres dependencias de producción:
   - `express` (`^5.3.0`): servidor HTTP y enrutamiento REST.
   - `mysql2` (`^3.26.6`): cliente MySQL/MariaDB con soporte `mysql2/promise` y pools de conexiones.
   - `cors` (`^2.8.6`): habilita peticiones cross-origin desde el frontend en `http://localhost:3000`.

2. **Pools de conexión (`backend/db.js`)**
   Separa el acceso a datos en dos pools independientes mediante variables de entorno:
   - `primaryPool`: usa `DATABASE_URL` (por defecto `mysql://app:secret@localhost:3306/appdb` fuera de Docker).
   - `replicaPool`: usa `REPLICA_URL`, con respaldo a `DATABASE_URL` o `mysql://app:secret@localhost:3307/appdb`.

3. **Servidor y endpoints (`backend/index.js`)**
   - Registra los middlewares `cors()` y `express.json()`.
   - Valida las entradas con `parseProduct(body)`: exige `name` como texto no vacío (con `.trim()`), `price` numérico `>= 0` y `stock` entero `>= 0` (si `stock` es `undefined`, toma `0`).
   - Enruta lecturas (`GET /products`, `GET /products/:id`) hacia `replicaPool`.
   - Enruta escrituras (`POST /products`, `PUT /products/:id`, `DELETE /products/:id`) hacia `primaryPool` usando consultas parametrizadas (`?`).
   - Escucha en `process.env.PORT || 8080`.

4. **Contenedor del backend (`backend/Dockerfile` y `backend/.dockerignore`)**
   Parte de `node:22-alpine`, copia `package*.json`, instala dependencias con `npm ci --omit=dev`, copia el código fuente (ignorando `node_modules` locales vía `.dockerignore`), expone el puerto `8080` y ejecuta `npm start`.

---

### Paso 3: Frontend web (`frontend/`)

1. **Interfaz HTML (`frontend/index.html`)**
   Define una vista sencilla en español (`<html lang="es">`) con estilos inline y dos bloques principales:
   - Formulario `#product-form` con campos `#name`, `#price`, `#stock`, botones `#submit-btn` ("Crear" / "Guardar cambios") y `#cancel-btn` (oculto por defecto), y párrafo `#status` para mensajes al usuario.
   - Tabla con cuerpo `#products-body` para listar `ID`, `Nombre`, `Precio`, `Stock` y botones de acción.

2. **Lógica en el navegador (`frontend/main.js`)**
   Apunta a `const API_URL = "http://localhost:8080/products"` y coordina el ciclo CRUD:
   - `loadProducts()`: ejecuta `GET /products` y reconstruye `tbody` con `renderRow(product)`.
   - `setEditMode(product)`: alterna la variable `editingId` entre creación (`null`) y edición (`product.id`), precargando el formulario y mostrando `#cancel-btn`.
   - Envío del formulario: si `editingId` tiene valor envía `PUT /products/:id`, de lo contrario `POST /products`; luego limpia el modo edición y recarga la tabla.
   - `deleteProduct(id)`: envía `DELETE /products/:id`, limpia el formulario si se estaba editando ese producto y recarga el listado.

3. **Contenedor del frontend (`frontend/Dockerfile`)**
   Usa `nginx:alpine`, copia los archivos estáticos (`index.html`, `main.js`) en `/usr/share/nginx/html` y expone el puerto `80`.

---

### Paso 4: Orquestación con Docker Compose (`docker-compose.yml`)

Conecta los cuatro servicios en la red interna por defecto de Compose:

- `db-primary`:
  - Comando: `--server-id=1 --log-bin=mariadb-bin --binlog-format=ROW` (activa el binlog en formato `ROW` necesario para replicación).
  - Crea la base `appdb` y el usuario `app` (`secret`), y monta `./db/init-primary` en `/docker-entrypoint-initdb.d:ro` junto con el volumen `primary_data`.
- `db-replica`:
  - `depends_on: [db-primary]`.
  - Comando: `--server-id=2 --read-only=1` (ID único distinto al primario y modo solo lectura).
  - Monta `./db/init-replica` en `/docker-entrypoint-initdb.d:ro` y el volumen `replica_data`.
- `backend`:
  - `depends_on: [db-primary, db-replica]`.
  - Inyecta `DATABASE_URL=mysql://app:secret@db-primary:3306/appdb` y `REPLICA_URL=mysql://app:secret@db-replica:3306/appdb`.
- `frontend`:
  - `depends_on: [backend]`.
  - Publica el puerto `3000` del host apuntando al puerto `80` de Nginx.

---

## Referencia de la API

| Método | Ruta | Pool usado | Cuerpo de ejemplo | Respuesta esperada |
|---|---|---|---|---|
| `GET` | `/products` | `replicaPool` | — | `200` + arreglo JSON ordenado por `id DESC` |
| `GET` | `/products/:id` | `replicaPool` | — | `200` + producto (`400` ID inválido, `404` no existe) |
| `POST` | `/products` | `primaryPool` | `{"name": "Teclado", "price": 25.5, "stock": 10}` | `201` + producto creado (`400` datos inválidos) |
| `PUT` | `/products/:id` | `primaryPool` | `{"name": "Teclado Mecánico", "price": 45, "stock": 8}` | `200` + producto actualizado (`400` / `404`) |
| `DELETE` | `/products/:id` | `primaryPool` | — | `200` + `{"deleted": true, "id": 1}` (`400` / `404`) |

---

## Verificación de funcionamiento y replicación

### 1. Probar la API desde consola

```sh
# Crear un producto (escribe en db-primary)
curl -X POST http://localhost:8080/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Teclado","price":25.5,"stock":10}'

# Listar productos (lee desde db-replica)
curl http://localhost:8080/products
```

### 2. Comprobar los datos en primario y réplica

```sh
# Consultar en db-primary
docker compose exec db-primary mariadb -u app -psecret appdb -e "SELECT * FROM products;"

# Consultar en db-replica
docker compose exec db-replica mariadb -u app -psecret appdb -e "SELECT * FROM products;"
```

### 3. Comprobar el estado de la replicación

```sh
docker compose exec db-replica mariadb -u root -psecret -e "SHOW SLAVE STATUS\G"
```

Verifica que `Slave_IO_Running: Yes` y `Slave_SQL_Running: Yes` aparezcan activos.

---

## Notas sobre el estado actual del código

Al revisar los archivos fuente actuales se identificaron los siguientes detalles a tener en cuenta:

- **Duplicado en `backend/index.js`:** existe un segundo manejador `app.delete("/products/:id", ...)` (líneas 107–121) que nunca llega a ejecutarse porque el primero (líneas 91–104) ya responde a la ruta; además, `json` en la línea 1 se importa sin usarse.
- **Listeners duplicados en `frontend/main.js`:** `form.addEventListener("submit", ...)` está registrado tres veces (líneas 68–94, 96–124 y 127–153), por lo que al enviar el formulario se disparan tres peticiones seguidas (la tercera incluso tiene el header `"Content-Type": "appplication/json"` mal escrito). Conviene conservar solo el primer listener si se limpia el código.
- **Arranque inicial sin `healthcheck`:** en `docker-compose.yml`, `depends_on` solo espera a que los contenedores inicien, no a que MariaDB termine de inicializar usuarios y tablas. Si en el primer arranque `db-replica` o `backend` fallan al conectar antes de que `db-primary` esté listo, basta con reiniciar esos servicios (`docker compose restart db-replica backend`) o agregar un `healthcheck` a `db-primary`.



<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CRUD PRODUCTOS</title>
    <style>
        form{display: grid; }
        .row{display: flex;}
        button { cursor: pointer; }

    </style>
</head>
<body>
    <h1>Productos</h1>
    <form id="products-form">
        <input type="text" id="name" placeholder="Nombre" required>
        <div class="row">
            <input type="number" id="price" step="0.01" min="0" placeholder="Precio" required>
            <input type="number" id="stock" placeholder="Stock">
        </div>
        <div>
            <button type="submit" id="submit-btn">Crear</button>
            <button type="button" id="cancel-btn" hidden>Cancelar</button>
        </div>
        <p id="status"></p>
    </form>

    <table>
        <thead>
            <tr><th>ID</th><th>Nombre</th> <th>Precio</th> <th>Stock</th> <th>Acciones</th></tr>
        </thead>
        <tbody id="products-body"></tbody>
    </table>

    <script src="main.js"> </script>
</body>
</html>


const API_URL= "http://localhost:8080/products";

const form= document.getElementById("products-form");
const nameInput= document.getElementById("name");
const priceInput= document.getElementById("price");
const stockInput= document.getElementById("stock");
const submitBtn= document.getElementById("submit-btn");
const cancelBtn= document.getElementById("cancel-btn");
const statusEl= document.getElementById("status");
const tbody= document.getElementById("products-body")
let editingID= null;


function editiMode(product= null){
    editingID= product? product.id: null
    nameInput.value= product? product.name :""
    priceInput.value= product? product.price : ""
    stockInput.value= product? product.stock: 0
    submitBtn.textContent= product? "Guarda cambios ": "Crear"
    cancelBtn.hidden= !product
}

function renderRow(product){
    const tr= document.createElement("tr")
    for (const val of [product.id,product.name, `$${product.price}`, product.stock]){
        const td= document.createElement("td")
        td.textContent= val
        tr.appendChild(td)
    }
    const actionsD= document.createElement("td")
    const editB= document.createElement("button")
    editB.textContent="Editar"
    editB.onclick= () => editiMode(product)

    const delB= document.createElement("button")
    delB.textContent = "Eliminar"
    delB.onclick= () => deleteProduct(product.id)

    actionsD.append(editB," ",delB)
    tr.appendChild(actionsD)
    return tr;
}

async function loadProduct() {
    try{    
        const res= await fetch(API_URL);
        const list = await res.json();
        tbody.replaceChildren(...list.map(renderRow))
    }catch{
        statusEl.textContent= "No se pudo conectar a la api"
    }
}

async function deleteProduct(id) {
    try{
        const res= await fetch (`${API_URL}/${id}`, {method: "DELETE"})
        if(!res.ok) throw new Error()
        if (editingID === id) editiMode(null)
        await loadProduct()
    }catch{
        statusEl.textContent= "Error al eliminar el producto"
    }
}


form.addEventListener("submit", async(e) =>{
    e.preventDefault();
    const payload={
        name: nameInput.value.trim(),
        price: Number(priceInput.value),
        stock: Number(stockInput.value),
    } 
    const url= editingID? `${API_URL}/${editingID}`: API_URL
    const method= editingID? "PUT": "POST"

    try{
        const res= await fetch(url,{
            method,
            headers:{"Content-Type":"application/json"},
            body: JSON.stringify(payload)
        })
        const data = await res.json()
        if(!res.ok){
            statusEl.textContent= data.error || "Error al intentar guardar"
            return;
        }
        statusEl.textContent= editingID? `Producto actulizado con id ${data.id}`: `Producto creado con id ${data.id}`
        editiMode(null)
        await loadProduct()
    }catch{
        statusEl.textContent= "No se puedo conectar a la api"
    }
});

cancelBtn.addEventListener("click", () => editiMode(null))
loadProduct()


services:
  db-primary:
    image: mariadb:11
    environment:
      MARIADB_ROOT_PASSWORD: secret
      MARIADB_DATABASE: appdb
      MARIADB_USER: app
      MARIADB_PASSWORD: secret 
    command: --server-id=1 --log-bin=mariadb-bin --binlog-format=ROW
    ports:
      - "3306:3306"
    volumes:
      - primary_data:/var/lib/mysql
      - ./db/init-primary:/docker-entrypoint-initdb.d:ro

  db-replica:
    image: mariadb:11
    depends_on:
      - db-primary
    environment:
      MARIADB_ROOT_PASSWORD: secret
    command: --server-id=2 --read-only=1
    ports:
      - "3307:3306"
    volumes:
      - replica_data:/var/lib/mysql
      - ./db/init-replica:/docker-entrypoint-initdb.d:ro

  backend:
    build: ./backend
    depends_on:
      - db-primary
      - db-replica
    environment:
      DATABASE_URL: "mysql://app:secret@db-primary:3306/appdb"
      REPLICA_URL: "mysql://app:secret@db-replica:3306/appdb"
    ports:
      - "8080:8080"

  frontend:
    build: ./frontend
    depends_on:
      - backend
    ports:
      - "3000:80"

volumes:
  primary_data:
  replica_data:
  


