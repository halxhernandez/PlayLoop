# Diccionario de datos

> Nota: los tipos indicados son los detectados por pandas durante el perfilamiento (`str`, `int64`, `float64`). No representan necesariamente el tipo objetivo final. Los conteos de nulos y valores únicos provienen del perfilamiento entregado.

---

## Tabla Compras

**Descripción:** Registro de compras de productos dentro de la app (IAP).
**Granularidad:** 1 fila = 1 compra.
**Clave primaria:** `compra_id`.
**Claves foráneas:** `user_id` → `Usuarios.user_id`; `producto_id` → `Productos_IAP.producto_id`.

| Columna | Tipo | Descripción | Ejemplo | Nulos permitidos | Observaciones |
|---|---|---|---|---|---|
| compra_id | int64 | Identificador único de compra | 30004059 | No (0%) | PK. 4,558 valores únicos para 4,558 filas. |
| user_id | int64 | Identificador del usuario que realizó la compra | 7541 | No (0%) | 107 valores únicos. FK a Usuarios. |
| producto_id | int64 | Identificador del producto IAP comprado | 3 | No (0%) | 12 valores únicos. FK a Productos_IAP. |
| fecha | str | Fecha de la compra | 6 jun 2024 | No (0%) | 162 valores únicos. Texto con formatos mixtos (`6 jun 2024`, `25/06/2024`, `2024-07-03`). Convertir a fecha. |
| importe | str | Importe de la compra | 4,99 € | No (0%) | 22 valores únicos. Texto con símbolo `€` y coma decimal. Convertir a numérico. |
| moneda | str | Moneda de la compra | eur | No (0%) | 4 valores únicos. Variantes de mayúsculas/minúsculas (`eur`, `EUR`). Normalizar a ISO. |
| plataforma | str | Plataforma desde la que se realizó la compra | Android | No (0%) | 6 valores únicos. Variantes `Android`, `android`, `iOS`, `ios`. Normalizar. |
| reembolso | int64 | Indicador de reembolso de la compra | 0 | No (0%) | 2 valores únicos. Validar que esté en `{0, 1}`. |

---

## Tabla Gasto_UA

**Descripción:** Gasto de marketing y métricas de adquisición por canal y fecha.
**Granularidad:** 1 fila = registro de gasto/métricas de un canal en una fecha.
**Clave primaria:** Posible clave compuesta (`canal`, `fecha`), a validar *(en el diagrama figura `canal` como PK/FK)*.
**Claves foráneas:** `canal` → `Usuarios.canal_adquisicion` *(según relación en el diagrama; validar integridad tras normalizar canales)*.

| Columna | Tipo | Descripción | Ejemplo | Nulos permitidos | Observaciones |
|---|---|---|---|---|---|
| canal | str | Canal de adquisición o marketing | apple search | No (0%) | 23 valores únicos. Contiene alias y variantes (`coin_rush`, `coinrush`, `Facebook`, `organic`). Normalizar; PK/FK vinculada a `Usuarios.canal_adquisicion` en el diagrama. |
| fecha | str | Fecha del registro de gasto | 2024-06-22 | No (0%) | 120 valores únicos. Texto con formatos mixtos. Convertir a fecha. |
| gasto | str | Gasto del canal en la fecha | 11,53 € | No (0%) | 227 valores únicos. Texto con símbolo `€` y coma decimal. Convertir a numérico. |
| instalaciones | int64 | Número de instalaciones atribuidas | 11 | No (0%) | 78 valores únicos. Validar `>= 0`. |
| impresiones | int64 | Número de impresiones | 1294 | No (0%) | 275 valores únicos. Validar `>= 0`. |
| clics | float64 | Número de clics | 29.0 | Sí (3.93%) | 11 nulos de 280 filas. 114 valores únicos. Revisar si el nulo significa 0 o dato no disponible. Validar `clics <= impresiones`. |

---

## Tabla Ingresos_Ads

**Descripción:** Registro de ingresos generados por anuncios mostrados en la app.
**Granularidad:** 1 fila = 1 evento de ingreso publicitario.
**Clave primaria:** `id`.
**Claves foráneas:** `user_id` → `Usuarios.user_id`.

| Columna | Tipo | Descripción | Ejemplo | Nulos permitidos | Observaciones |
|---|---|---|---|---|---|
| id | int64 | Identificador único del registro de ingreso | 40002095 | No (0%) | PK. 19,999 valores únicos para 19,999 filas. |
| user_id | int64 | Identificador del usuario | 2403 | No (0%) | 6,582 valores únicos. FK a Usuarios. |
| fecha | str | Fecha del ingreso publicitario | 2024-07-06 | No (0%) | 168 valores únicos. Texto con formatos mixtos. Convertir a fecha. |
| tipo_ad | str | Tipo de anuncio | Interstitial | No (0%) | 7 valores únicos. Variantes (`Interstitial`, `rewarded`, `Rewarded`, `recompensado`). Normalizar. |
| red_ad | str | Red publicitaria | admob | No (0%) | 4 valores únicos. Variantes (`admob`, `AdMob`, `ironsource`). Normalizar. |
| ingreso | float64 | Ingreso generado por el anuncio | 0.0797 | Sí (3.0%) | 600 nulos de 19,999 filas. 5,589 valores únicos. Definir regla para nulos. Validar `>= 0`. |

---

## Tabla Partidas

**Descripción:** Registro de partidas jugadas por los usuarios.
**Granularidad:** 1 fila = 1 partida (tras eliminar duplicados exactos).
**Clave primaria:** `partida_id`.
**Claves foráneas:** `user_id` → `Usuarios.user_id`.

| Columna | Tipo | Descripción | Ejemplo | Nulos permitidos | Observaciones |
|---|---|---|---|---|---|
| partida_id | int64 | Identificador de la partida | 20051872 | No (0%) | 61,409 valores únicos para 61,716 filas. Hay 307 duplicados exactos; tras deduplicar debería ser único. |
| user_id | int64 | Identificador del usuario | 7029 | No (0%) | 8,000 valores únicos. FK a Usuarios. |
| nivel | int64 | Nivel jugado | 6 | No (0%) | 15 valores únicos. Validar rango esperado (1–15). |
| fecha | str | Fecha de la partida | 2024-07-11 | No (0%) | 168 valores únicos. Texto con formatos mixtos. Convertir a fecha. |
| resultado | str | Resultado de la partida | fail | No (0%) | 6 valores únicos. Variantes (`fail`, `win`, `ganada`). Normalizar a categorías controladas. |
| movimientos | int64 | Número de movimientos realizados | 12 | No (0%) | 53 valores únicos. Validar `>= 0`. |
| boosters_usados | float64 | Boosters usados en la partida | 0.0 | Sí (3.0%) | 1,854 nulos de 61,716 filas. 4 valores únicos. Revisar si el nulo significa 0 o dato no registrado. |

---

## Tabla Productos_IAP

**Descripción:** Catálogo de productos de compra dentro de la app.
**Granularidad:** 1 fila = 1 producto IAP.
**Clave primaria:** `producto_id`.
**Claves foráneas:** No tiene.

| Columna | Tipo | Descripción | Ejemplo | Nulos permitidos | Observaciones |
|---|---|---|---|---|---|
| producto_id | int64 | Identificador único del producto IAP | 1 | No (0%) | PK. 14 valores únicos para 14 filas. |
| nombre | str | Nombre comercial del producto | Pack Monedas S | No (0%) | 14 valores únicos. |
| tipo | str | Tipo de producto | Monedas | No (0%) | 4 valores únicos. Variantes (`Monedas`, `monedas`). Normalizar. |
| precio_base | str | Precio base del producto | 0,99 € | No (0%) | 12 valores únicos. Texto con símbolo `€` y coma decimal. Convertir a numérico. |
| monedas | float64 | Cantidad de monedas otorgadas | 100.0 | Sí (21.43%) | 3 nulos de 14 filas. 11 valores únicos. Revisar si el nulo indica producto sin monedas o dato faltante. |

---

## Tabla Sesiones

**Descripción:** Registro de sesiones o eventos de uso de la app.
**Granularidad:** 1 fila = 1 sesión/evento (tras eliminar duplicados exactos).
**Clave primaria:** `evento_id`.
**Claves foráneas:** `user_id` → `Usuarios.user_id`.

| Columna | Tipo | Descripción | Ejemplo | Nulos permitidos | Observaciones |
|---|---|---|---|---|---|
| evento_id | int64 | Identificador único de sesión/evento | 10020515 | No (0%) | 44,633 valores únicos para 44,945 filas. Hay 312 duplicados exactos; tras deduplicar debería ser único. |
| user_id | int64 | Identificador del usuario | 4475 | No (0%) | 8,000 valores únicos. FK a Usuarios. |
| fecha | str | Fecha de la sesión | 14 jul 2024 | No (0%) | 168 valores únicos. Texto con formatos mixtos. Convertir a fecha. |
| duracion_segundos | int64 | Duración de la sesión en segundos | 263 | No (0%) | 540 valores únicos. Validar `>= 0`. |
| plataforma | str | Plataforma de la sesión | Android | No (0%) | 6 valores únicos. Variantes (`Android`, `android`, `IOS`, `iOS`). Normalizar. |

---

## Tabla Usuarios

**Descripción:** Registro de usuarios de la app y su información de instalación/adquisición.
**Granularidad:** 1 fila = 1 usuario (tras eliminar duplicados exactos y validar duplicados por `user_id`).
**Clave primaria:** `user_id` (candidata; requiere validación).
**Claves foráneas:** No tiene *(en el diagrama, `canal_adquisicion` se vincula hacia `Gasto_UA.canal`)*.

| Columna | Tipo | Descripción | Ejemplo | Nulos permitidos | Observaciones |
|---|---|---|---|---|---|
| user_id | int64 | Identificador de usuario | 1474 | No (0%) | 8,000 valores únicos para 8,040 filas. Hay 1 duplicado exacto y posibles duplicados adicionales por `user_id`. Validar unicidad. |
| fecha_instalacion | str | Fecha de instalación de la app | 9 jul 2024 | No (0%) | 165 valores únicos. Texto con formatos mixtos. Convertir a fecha. |
| canal_adquisicion | str | Canal de adquisición del usuario | coinrush | No (0%) | 23 valores únicos. Alias y variantes (`coinrush`, `CoinRush`, `google`). Normalizar; vinculada a `Gasto_UA.canal` en el diagrama. |
| pais | str | País del usuario | es | No (0%) | 12 valores únicos. Variantes (`es`, `ES`, `México`, `mexico`). Normalizar. |
| plataforma | str | Plataforma del usuario | Android | No (0%) | 6 valores únicos. Variantes (`Android`, `android`, `ios`, `iOS`). Normalizar. |
| version_app | str | Versión de la app instalada | 3.0.1 | Sí (3.69%) | 297 nulos de 8,040 filas. 6 valores únicos. Revisar nulos. |
