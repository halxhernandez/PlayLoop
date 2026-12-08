# Informe de calidad de datos

## 1. Resumen ejecutivo

El perfilamiento realizado con pandas sobre 7 tablas muestra datos **utilizables para análisis**, pero que requieren una etapa previa de **limpieza, normalización y validación** antes de construir KPIs, modelos o dashboards.

Los principales problemas detectados son:

- **Fechas almacenadas como texto (`str`) y con múltiples formatos** en todas las tablas que contienen fecha.
- **Importes, gastos y precios almacenados como texto**, con símbolo `€`, coma decimal y espacios.
- **Categóricas con variantes de mayúsculas, minúsculas, alias y errores de escritura** en columnas como `plataforma`, `moneda`, `canal`, `tipo_ad`, `red_ad`, `resultado`, `pais` y `tipo`.
- **Duplicados exactos** en `PARTIDAS` (307), `SESIONES` (312) y `USUARIOS` (1).
- **Nulos relevantes** en `clics` (3.93%), `ingreso` (3.0%), `boosters_usados` (3.0%), `monedas` (21.43%) y `version_app` (3.69%).
- **Posibles duplicados por clave** en `USUARIOS`: hay 8,040 filas y 8,000 `user_id` únicos; además del duplicado exacto, existen filas adicionales con el mismo `user_id` pero posiblemente distintos atributos.
- **Integridad referencial no validada** entre tablas transaccionales y `USUARIOS` / `PRODUCTOS_IAP`.

**Conclusión:** el dataset es apto para análisis después de aplicar reglas de limpieza. Se recomienda construir una capa de datos limpia con fechas tipadas, importes numéricos, categóricas normalizadas, duplicados tratados y reglas de negocio explícitas para los nulos.

---

## 2. Resumen por tabla

| Tabla | Filas | Columnas | Duplicados exactos | Nulos relevantes | Clave candidata | Estado general |
|---|---:|---:|---:|---|---|---|
| `COMPRAS` | 4,558 | 8 | 0 | Ninguno | `compra_id` | Aceptable; requiere normalización de fecha, importe, moneda y plataforma |
| `GASTO_UA` | 280 | 6 | 0 | `clics`: 11 (3.93%) | No evidente; validar (`canal`, `fecha`) | Requiere normalización y revisión de nulos |
| `INGRESOS_ADS` | 19,999 | 6 | 0 | `ingreso`: 600 (3.0%) | `id` | Requiere normalización y tratamiento de nulos |
| `PARTIDAS` | 61,716 | 7 | 307 | `boosters_usados`: 1,854 (3.0%) | `partida_id` | Duplicados exactos a eliminar |
| `PRODUCTOS_IAP` | 14 | 5 | 0 | `monedas`: 3 (21.43%) | `producto_id` | Revisar nulos y normalizar `tipo` / `precio_base` |
| `SESIONES` | 44,945 | 5 | 312 | Ninguno | `evento_id` | Duplicados exactos a eliminar |
| `USUARIOS` | 8,040 | 6 | 1 | `version_app`: 297 (3.69%) | `user_id` | Duplicado exacto y posibles duplicados por `user_id` |

---

## 3. Evaluación por dimensiones de calidad

| Dimensión | Evaluación | Evidencia |
|---|---|---|
| Completitud | Media | Hay nulos en `clics`, `ingreso`, `boosters_usados`, `monedas` y `version_app`. |
| Unicidad | Baja/Media | Duplicados exactos en `PARTIDAS`, `SESIONES` y `USUARIOS`; posibles duplicados por `user_id`. |
| Consistencia | Baja | Fechas, monedas, plataformas, canales y resultados con múltiples representaciones. |
| Validez | Media | Importes y fechas no están tipados; categóricas sin catálogo controlado. |
| Precisión | No evaluable aún | No se dispone de reglas de negocio ni fuente maestra para contrastar. |
| Integridad referencial | No validada | No se ha comprobado que `user_id` y `producto_id` existan en sus tablas maestras. |
| Uniformidad | Baja | Formatos mixtos en fechas, importes y categóricas. |

---

## 4. Hallazgos de calidad por tabla

### 4.1 `COMPRAS`

- Dimensiones: **4,558 filas x 8 columnas**.
- Duplicados exactos: **0**.
- Sin nulos.
- `compra_id` es único: **4,558 valores únicos**.
- `user_id`: 107 valores únicos.
- `producto_id`: 12 valores únicos.
- `fecha`: almacenada como `str` y con formatos mixtos: `6 jun 2024`, `25/06/2024`, `2024-07-03`.
- `importe`: almacenado como `str`, con coma decimal y símbolo `€`.
- `moneda`: 4 valores únicos, con variantes como `eur` y `EUR`.
- `plataforma`: 6 valores únicos, con variantes como `Android`, `android`, `iOS`, `ios`.
- `reembolso`: 2 valores únicos, presumiblemente 0/1.

**Riesgos:**
- Imposibilidad de sumar importes directamente.
- Series temporales inconsistentes por fechas no tipadas.
- Fragmentación de agregaciones por plataforma y moneda.

**Recomendaciones:**
- Convertir `fecha` a `datetime`.
- Convertir `importe` a numérico y normalizar `moneda`.
- Normalizar `moneda` a código ISO, por ejemplo `EUR`.
- Normalizar `plataforma` a categorías controladas: `Android`, `iOS`.
- Validar que `reembolso` esté en `{0, 1}`.
- Validar que `producto_id` exista en `PRODUCTOS_IAP`.
- Validar que `user_id` exista en `USUARIOS`, si el alcance del dataset lo permite.

---

### 4.2 `GASTO_UA`

- Dimensiones: **280 filas x 6 columnas**.
- Duplicados exactos: **0**.
- `clics`: 11 nulos (**3.93%**).
- `canal`: 23 valores únicos, con posibles alias: `coin_rush`, `coinrush`, `Facebook`, `organic`, etc.
- `fecha`: texto con formatos mixtos.
- `gasto`: texto con símbolo `€` y coma decimal.
- `instalaciones` e `impresiones`: enteros.
- `clics`: `float64` por presencia de nulos.

**Riesgos:**
- Métricas de campaña no sumables directamente.
- Canales duplicados lógicamente.
- Nulos en clics que pueden afectar el cálculo de CTR.
- Posible inconsistencia si `clics > impresiones`.

**Recomendaciones:**
- Normalizar `canal`.
- Convertir `fecha` a `datetime`.
- Convertir `gasto` a numérico.
- Revisar si los nulos de `clics` significan 0, dato no disponible o error de registro. No imputar automáticamente sin regla de negocio.
- Validar que `clics <= impresiones` cuando ambos existan.
- Validar que `gasto`, `instalaciones`, `impresiones` y `clics` sean `>= 0`.
- Validar unicidad lógica de `canal` + `fecha` si se usará como granularidad.

---

### 4.3 `INGRESOS_ADS`

- Dimensiones: **19,999 filas x 6 columnas**.
- Duplicados exactos: **0**.
- `id`: 19,999 valores únicos.
- `user_id`: 6,582 valores únicos.
- `ingreso`: 600 nulos (**3.0%**).
- `fecha`: texto con formatos mixtos.
- `tipo_ad`: 7 valores únicos, con variantes como `Interstitial`, `rewarded`, `Rewarded`, `recompensado`.
- `red_ad`: 4 valores únicos, con variantes como `admob`, `AdMob`, `ironsource`.

**Riesgos:**
- Ingresos no sumables si se dejan nulos sin criterio.
- Categorías fragmentadas para análisis por tipo de anuncio o red.
- Posibles ingresos negativos o inválidos no detectados.

**Recomendaciones:**
- Normalizar `tipo_ad` y `red_ad`.
- Convertir `fecha` a `datetime`.
- Definir regla para `ingreso` nulo: excluir del cálculo, imputar 0 si significa “sin ingreso”, o marcar como dato no disponible.
- Validar que `ingreso >= 0`.
- Validar que `user_id` exista en `USUARIOS`, si el alcance del dataset lo permite.

---

### 4.4 `PARTIDAS`

- Dimensiones: **61,716 filas x 7 columnas**.
- Duplicados exactos: **307**.
- `partida_id`: 61,409 valores únicos. Al restar los 307 duplicados exactos, coincide con las filas restantes, por lo que los duplicados exactos explican la duplicidad de `partida_id`.
- `boosters_usados`: 1,854 nulos (**3.0%**).
- `resultado`: 6 valores únicos, con variantes como `fail`, `win`, `ganada`.
- `fecha`: texto con formatos mixtos.
- `nivel`: 15 valores únicos.
- `movimientos`: 53 valores únicos.

**Riesgos:**
- Conteos de partidas inflados por duplicados.
- Resultados inconsistentes que afectan tasas de victoria.
- Nulos en boosters que pueden sesgar análisis de uso.
- Posibles valores negativos no detectados.

**Recomendaciones:**
- Eliminar duplicados exactos.
- Validar unicidad de `partida_id` después de deduplicar.
- Normalizar `resultado` a categorías controladas, por ejemplo `win` / `loss` o `ganada` / `perdida`.
- Convertir `fecha` a `datetime`.
- Revisar nulos de `boosters_usados`: podrían significar 0 o dato no registrado.
- Validar que `nivel`, `movimientos` y `boosters_usados` sean `>= 0`.
- Validar que `user_id` exista en `USUARIOS`, si el alcance del dataset lo permite.

---

### 4.5 `PRODUCTOS_IAP`

- Dimensiones: **14 filas x 5 columnas**.
- Duplicados exactos: **0**.
- `producto_id`: 14 valores únicos.
- `monedas`: 3 nulos (**21.43%**).
- `tipo`: 4 valores únicos, con variantes como `Monedas` y `monedas`.
- `precio_base`: texto con símbolo `€` y coma decimal.

**Riesgos:**
- Nulos altos en `monedas`.
- Precios no numéricos.
- Tipos de producto fragmentados.

**Recomendaciones:**
- Normalizar `tipo`.
- Convertir `precio_base` a numérico.
- Revisar los 3 registros con `monedas` nulo: pueden ser productos que no otorgan monedas o datos faltantes.
- Validar que `producto_id` sea clave primaria.
- Validar que `precio_base >= 0` y `monedas >= 0` cuando existan.

---

### 4.6 `SESIONES`

- Dimensiones: **44,945 filas x 5 columnas**.
- Duplicados exactos: **312**.
- `evento_id`: 44,633 valores únicos. Al restar los 312 duplicados exactos, coincide con las filas restantes, por lo que los duplicados exactos explican la duplicidad de `evento_id`.
- Sin nulos.
- `fecha`: texto con formatos mixtos.
- `plataforma`: 6 valores únicos, con variantes de mayúsculas/minúsculas.

**Riesgos:**
- Duración de sesiones y conteos de eventos inflados por duplicados.
- Plataformas fragmentadas.

**Recomendaciones:**
- Eliminar duplicados exactos.
- Validar unicidad de `evento_id`.
- Convertir `fecha` a `datetime`.
- Normalizar `plataforma`.
- Validar que `duracion_segundos >= 0`.
- Validar que `user_id` exista en `USUARIOS`, si el alcance del dataset lo permite.

---

### 4.7 `USUARIOS`

- Dimensiones: **8,040 filas x 6 columnas**.
- Duplicados exactos: **1**.
- `user_id`: 8,000 valores únicos para 8,040 filas. Además del duplicado exacto, podrían existir duplicados adicionales por `user_id` (40 filas por encima de los 8,000 únicos; 1 explicada por duplicado exacto).
- `version_app`: 297 nulos (**3.69%**).
- `fecha_instalacion`: texto con formatos mixtos.
- `canal_adquisicion`: 23 valores únicos, con alias y variantes.
- `pais`: 12 valores únicos, con variantes como `es`, `ES`, `México`, `mexico`.
- `plataforma`: 6 valores únicos, con variantes.

**Riesgos:**
- Usuarios duplicados que inflan conteos y métricas.
- País y canal fragmentados.
- Nulos en versión de app.

**Recomendaciones:**
- Eliminar duplicados exactos.
- Validar y resolver duplicados por `user_id`.
- Convertir `fecha_instalacion` a `datetime`.
- Normalizar `canal_adquisicion`, `pais` y `plataforma`.
- Revisar nulos de `version_app`.
- Validar que `user_id` sea clave primaria después de la limpieza.

---

## 5. Matriz de prioridades de limpieza

| Prioridad | Acción | Tablas afectadas | Impacto |
|---:|---|---|---|
| 1 | Eliminar duplicados exactos | `PARTIDAS`, `SESIONES`, `USUARIOS` | Evita inflar conteos y métricas |
| 2 | Resolver duplicados por `user_id` | `USUARIOS` | Asegura clave única de usuario |
| 3 | Convertir fechas a `datetime` | Todas las tablas con fecha | Habilita series temporales y cruces |
| 4 | Convertir importes/gastos/precios a numérico | `COMPRAS`, `GASTO_UA`, `PRODUCTOS_IAP` | Habilita sumas y KPIs financieros |
| 5 | Normalizar categóricas | `plataforma`, `moneda`, `canal`, `tipo_ad`, `red_ad`, `resultado`, `pais`, `tipo` | Evita fragmentación en agregaciones |
| 6 | Definir tratamiento de nulos | `clics`, `ingreso`, `boosters_usados`, `monedas`, `version_app` | Evita sesgos en métricas |
| 7 | Validar integridad referencial | `user_id`, `producto_id` | Asegura consistencia entre tablas |

---

## 6. Reglas de validación sugeridas

- `compra_id`, `id`, `partida_id`, `evento_id` y `producto_id` deben ser únicos en sus tablas tras la limpieza.
- `user_id` debe ser único en `USUARIOS`.
- `producto_id` de `COMPRAS` debe existir en `PRODUCTOS_IAP`.
- `user_id` de `COMPRAS`, `INGRESOS_ADS`, `PARTIDAS` y `SESIONES` debe existir en `USUARIOS`, si el alcance del dataset lo permite.
- `reembolso` debe estar en `{0, 1}`.
- `importe`, `gasto`, `precio_base` e `ingreso` deben ser `>= 0`.
- `duracion_segundos`, `movimientos`, `boosters_usados`, `instalaciones`, `impresiones` y `clics` deben ser `>= 0`.
- `clics <= impresiones` cuando ambos estén informados.
- `nivel` debe estar dentro del rango esperado, observado entre 1 y 15.
- Las fechas deben estar dentro del rango temporal esperado del dataset, aparentemente junio–julio de 2024.
- `moneda` debe normalizarse a código ISO, por ejemplo `EUR`.
- `plataforma` debe normalizarse a `Android` / `iOS`.
- `pais` debe normalizarse a código o nombre controlado.
- `resultado` debe normalizarse a un catálogo controlado.
- `tipo_ad` y `red_ad` deben normalizarse a catálogos controlados.

---

## 7. Conclusión

La calidad de los datos es **aceptable para análisis exploratorio**, pero no está lista para reporting automatizado ni modelos sin una limpieza previa. Los problemas más críticos son los **duplicados**, la **falta de tipado de fechas e importes**, la **fragmentación de categóricas** y la **ausencia de validación de integridad referencial**.

Se recomienda implementar un pipeline de limpieza con las siguientes salidas:

1. Tablas deduplicadas.
2. Fechas en formato `datetime`.
3. Importes y métricas numéricas en tipo numérico.
4. Categóricas normalizadas con catálogos controlados.
5. Reglas documentadas para nulos.
6. Validaciones de integridad referencial y de rangos.
