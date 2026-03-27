# 1. Recursos del Sistema (Entidades)

Para garantizar la integridad de los datos y resolver los conflictos de nombres no únicos, se ha definido que cada recurso cuente con un identificador único global (**UUID**). Esto permite que existan múltiples registros con el mismo nombre pero identidad distinta.

```mermaid
classDiagram
    direction LR

    class Artist {
        +UUID id
        +String nombre
        +String pais_orig
        +String biografia
    }

    class Album {
        +UUID id
        +String titulo
        +int anio_lanzamiento
        +Boolean es_va
        +UUID artista_principal_id
    }

    class Track {
        +UUID id
        +String titulo
        +int duracion_seg
        +int numero_pista
        +UUID album_id
        +UUID artista_id
    }

    Artist "1" --> "0..*" Album : crea
    Album "1" *-- "1..*" Track : contiene
    Artist "1" ..> "0..*" Track : interpreta (solo en VA)
```

---

## 1.1 Artista (Artist)
Representa a la entidad creadora (solista o banda). La distinción entre artistas con el mismo nombre se gestiona mediante su `id` y metadatos adicionales.

* **Descripción:** Almacena la información básica del autor.
* **Campos clave:** `id` (UUID), `nombre`, `pais_orig`, `biografia`.

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "nombre": "Carin León",
  "pais_orig": "México",
  "biografia": "Cantante y compositor del género regional mexicano."
}
```

---

## 1.2 Álbum (Album)
Representa una colección de pistas. Para resolver el desafío de los lanzamientos colaborativos, se incluye un campo tipo bandera (`es_va`) para identificar álbumes de "Varios Artistas". Cuando `es_va` es `true`, `artista_principal_id` puede ser nulo y la autoría se delega a nivel de cada pista.

* **Descripción:** Agrupador de canciones. Puede pertenecer a un solo artista o ser un trabajo colaborativo.
* **Campos clave:** `id` (UUID), `titulo`, `anio_lanzamiento`, `es_va` (booleano), `artista_principal_id` (UUID, nullable si `es_va = true`).

```json
{
  "id": "a3b2c1d0-4e5f-6g7h-8i9j-k1l2m3n4o5p6",
  "titulo": "Boca Chueca, Vol. 1",
  "anio_lanzamiento": 2024,
  "es_va": false,
  "artista_principal_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

---

## 1.3 Canción (Track)
Representa una pista individual dentro de un álbum. Para manejar la excepción de múltiples pistas sin título en un mismo álbum, el campo `titulo` puede ser nulo y la identidad siempre recae en el `id`. En álbumes VA, cada pista declara explícitamente su `artista_id`; en álbumes normales este campo replica al artista principal del álbum.

* **Descripción:** Unidad mínima de contenido musical.
* **Campos clave:** `id` (UUID), `titulo` (nullable), `duracion_seg`, `numero_pista`, `album_id` (UUID), `artista_id` (UUID).

```json
{
  "id": "f1e2d3c4-b5a6-7890-abcd-ef1234567890",
  "titulo": null,
  "duracion_seg": 214,
  "numero_pista": 3,
  "album_id": "a3b2c1d0-4e5f-6g7h-8i9j-k1l2m3n4o5p6",
  "artista_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

---

# 2. Diseño del Servicio

Se propone un **único microservicio** (`music-metadata-service`) que centraliza la gestión de los tres recursos. Esta decisión se justifica por la alta cohesión entre artistas, álbumes y canciones: las tres entidades forman un dominio acotado y las operaciones frecuentemente atraviesan más de un nivel (p. ej., listar las canciones de un artista). Separarlos en tres servicios distintos generaría acoplamiento por red innecesario sin beneficio operativo real a esta escala.

```mermaid
flowchart TD
    CL["🖥️ Clientes\n(web · móvil · otros servicios)"]

    subgraph SVC["music-metadata-service"]
        A["/artists"]
        B["/albums"]
        C["/tracks"]
    end

    DB[("Base de datos\nPostgreSQL / MongoDB")]

    CL <-->|REST / JSON| SVC
    A --> DB
    B --> DB
    C --> DB
```

### Decisiones de diseño destacadas

| Desafío | Solución adoptada |
|---|---|
| Nombres de artistas/álbumes no únicos | Identificación siempre por UUID; el nombre es solo metadato de búsqueda |
| Múltiples pistas sin título en un álbum | `titulo` es nullable; el UUID garantiza unicidad |
| Álbumes de Varios Artistas (VA) | Flag `es_va` en el álbum + campo `artista_id` obligatorio en cada pista |

---

# 3. Tabla de APIs

## 3.1 Artistas — `/artists`

| Recurso | URI | Método | Descripción | Parámetros |
|---|---|---|---|---|
| Listar artistas | `/artists` | **GET** | Devuelve lista paginada de artistas | `?nombre=` (filtro), `?pais=`, `?page=`, `?limit=` |
| Crear artista | `/artists` | **POST** | Crea un nuevo artista | Body: `nombre`\*, `pais_orig`, `biografia` |
| Obtener artista | `/artists/{id}` | **GET** | Devuelve un artista por UUID | Path: `id`\* |
| Actualizar artista | `/artists/{id}` | **PUT** | Reemplaza todos los campos del artista | Path: `id`\*; Body: `nombre`\*, `pais_orig`, `biografia` |
| Eliminar artista | `/artists/{id}` | **DELETE** | Elimina el artista (y en cascada sus álbumes y pistas) | Path: `id`\* |
| Álbumes del artista | `/artists/{id}/albums` | **GET** | Lista los álbumes de un artista | Path: `id`\*; `?page=`, `?limit=` |

### Ejemplo — GET `/artists?nombre=Carin+León`

```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "nombre": "Carin León",
    "pais_orig": "México",
    "biografia": "Cantante y compositor del género regional mexicano."
  }
]
```

### Ejemplo — POST `/artists`

```json
// Request body
{
  "nombre": "Bad Bunny",
  "pais_orig": "Puerto Rico",
  "biografia": "Artista de trap latino y reggaetón."
}

// Response 201 Created
{
  "id": "9f8e7d6c-5b4a-3210-fedc-ba9876543210",
  "nombre": "Bad Bunny",
  "pais_orig": "Puerto Rico",
  "biografia": "Artista de trap latino y reggaetón."
}
```

---

## 3.2 Álbumes — `/albums`

| Recurso | URI | Método | Descripción | Parámetros |
|---|---|---|---|---|
| Listar álbumes | `/albums` | **GET** | Devuelve lista paginada de álbumes | `?titulo=`, `?anio=`, `?es_va=`, `?page=`, `?limit=` |
| Crear álbum | `/albums` | **POST** | Crea un nuevo álbum | Body: `titulo`\*, `anio_lanzamiento`\*, `es_va`\*, `artista_principal_id` (requerido si `es_va=false`) |
| Obtener álbum | `/albums/{id}` | **GET** | Devuelve un álbum por UUID | Path: `id`\* |
| Actualizar álbum | `/albums/{id}` | **PUT** | Reemplaza todos los campos del álbum | Path: `id`\*; Body: `titulo`\*, `anio_lanzamiento`\*, `es_va`\* |
| Eliminar álbum | `/albums/{id}` | **DELETE** | Elimina el álbum y sus pistas | Path: `id`\* |
| Pistas del álbum | `/albums/{id}/tracks` | **GET** | Lista las canciones de un álbum | Path: `id`\*; `?page=`, `?limit=` |

### Ejemplo — POST `/albums`

```json
// Request body (álbum normal)
{
  "titulo": "Boca Chueca, Vol. 1",
  "anio_lanzamiento": 2024,
  "es_va": false,
  "artista_principal_id": "550e8400-e29b-41d4-a716-446655440000"
}

// Request body (álbum VA)
{
  "titulo": "Hits Colaborativos 2024",
  "anio_lanzamiento": 2024,
  "es_va": true,
  "artista_principal_id": null
}
```

---

## 3.3 Canciones — `/tracks`

| Recurso | URI | Método | Descripción | Parámetros |
|---|---|---|---|---|
| Listar canciones | `/tracks` | **GET** | Devuelve lista paginada de canciones | `?titulo=`, `?album_id=`, `?artista_id=`, `?page=`, `?limit=` |
| Crear canción | `/tracks` | **POST** | Crea una nueva pista | Body: `album_id`\*, `artista_id`\*, `numero_pista`\*, `duracion_seg`\*, `titulo` (nullable) |
| Obtener canción | `/tracks/{id}` | **GET** | Devuelve una pista por UUID | Path: `id`\* |
| Actualizar canción | `/tracks/{id}` | **PUT** | Reemplaza todos los campos de la pista | Path: `id`\*; Body: `titulo`, `duracion_seg`\*, `numero_pista`\*, `artista_id`\* |
| Eliminar canción | `/tracks/{id}` | **DELETE** | Elimina la pista | Path: `id`\* |

### Ejemplo — POST `/tracks` (pista sin título en álbum VA)

```json
// Request body
{
  "album_id": "a3b2c1d0-4e5f-6g7h-8i9j-k1l2m3n4o5p6",
  "artista_id": "9f8e7d6c-5b4a-3210-fedc-ba9876543210",
  "numero_pista": 3,
  "duracion_seg": 214,
  "titulo": null
}

// Response 201 Created
{
  "id": "f1e2d3c4-b5a6-7890-abcd-ef1234567890",
  "titulo": null,
  "duracion_seg": 214,
  "numero_pista": 3,
  "album_id": "a3b2c1d0-4e5f-6g7h-8i9j-k1l2m3n4o5p6",
  "artista_id": "9f8e7d6c-5b4a-3210-fedc-ba9876543210"
}
```

---

> **Convención:** Los campos marcados con `*` son obligatorios. Todos los endpoints devuelven `application/json`. Los códigos de respuesta estándar son: `200 OK`, `201 Created`, `400 Bad Request`, `404 Not Found`, `409 Conflict` (nombre duplicado donde aplique), `500 Internal Server Error`.
