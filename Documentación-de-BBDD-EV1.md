## Estructura BBDD
![image](https://github.com/user-attachments/assets/3d6756d5-c186-448e-8c25-751e2f51815d)

## Tablas

### 1. `nosotros`
Esta tabla almacena información sobre la visión y misión de la organización.

| Columna   | Tipo                | Atributos                     | Descripción                |
|-----------|---------------------|-------------------------------|----------------------------|
| `id`      | BIGINT UNSIGNED     | NOT NULL, AUTO_INCREMENT, PK  | Identificador único        |
| `vision`  | VARCHAR(255)        | NOT NULL                      | Visión de la organización  |
| `mision`  | VARCHAR(255)        | NOT NULL                      | Misión de la organización  |

---

### 2. `servicios`
Esta tabla almacena detalles sobre los servicios ofrecidos.

| Columna    | Tipo                | Atributos                     | Descripción                |
|------------|---------------------|-------------------------------|----------------------------|
| `id`       | BIGINT UNSIGNED     | NOT NULL, AUTO_INCREMENT, PK  | Identificador único        |
| `nombre`   | VARCHAR(255)        | NOT NULL                      | Nombre del servicio        |
| `costo`    | BIGINT              | NOT NULL                      | Costo del servicio         |
| `duracion` | BIGINT              | NOT NULL                      | Duración del servicio      |
| `tipo`     | BIGINT              | NOT NULL                      | Tipo del servicio          |

---

### 3. `serviciosciudades`
Esta tabla vincula los servicios con las ciudades donde están disponibles.

| Columna       | Tipo                | Atributos                     | Descripción                          |
|---------------|---------------------|-------------------------------|--------------------------------------|
| `id`          | BIGINT UNSIGNED     | NOT NULL, AUTO_INCREMENT, PK  | Identificador único                  |
| `idservicio`  | BIGINT UNSIGNED     | NOT NULL, FK                  | Clave foránea que referencia `servicios` |
| `idciudad`    | BIGINT UNSIGNED     | NOT NULL, FK                  | Clave foránea que referencia `ciudades`  |

**Claves Foráneas:**
- `idciudad` → `ciudades(id)`
- `idservicio` → `servicios(id)`

---

### 4. `ciudades`
Esta tabla almacena información sobre las ciudades.

| Columna   | Tipo                | Atributos                     | Descripción                |
|-----------|---------------------|-------------------------------|----------------------------|
| `id`      | BIGINT UNSIGNED     | NOT NULL, AUTO_INCREMENT, PK  | Identificador único        |
| `nombre`  | VARCHAR(255)        | NOT NULL                      | Nombre de la ciudad        |

---

## Relaciones

1. **Tabla `serviciosciudades`:**
   - Vincula las tablas `servicios` y `ciudades`.
   - Cada servicio puede estar disponible en múltiples ciudades, y cada ciudad puede tener múltiples servicios.

## Restricciones

- **Claves Primarias:**
  - `nosotros(id)`
  - `servicios(id)`
  - `serviciosciudades(id)`
  - `ciudades(id)`

- **Claves Foráneas:**
  - `serviciosciudades.idciudad` → `ciudades.id`
  - `serviciosciudades.idservicio` → `servicios.id`

## Notas

- Todas las columnas `id` son `BIGINT UNSIGNED` para permitir un gran número de entradas únicas.
- La restricción `NOT NULL` asegura que los campos críticos no puedan quedar vacíos.
- El atributo `AUTO_INCREMENT` se utiliza para las claves primarias para generar identificadores únicos automáticamente.