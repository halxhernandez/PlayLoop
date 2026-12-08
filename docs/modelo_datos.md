## Modelo Relacional

El siguiente diagrama muestra la estructura de la base de datos (Modelo Entidad-Relación) de **PlayLoop**, detallando las claves primarias (PK), claves fóraneas (FK) y los tipos de datos de cada campo.

![Modelo Relacional PlayLoop](./img/modelo_datos.svg)

### Descripción General del Modelo

El modelo está diseñado bajo un esquema relacional para analizar adquisición de usuarios, jugabilidad, engagement y monetización, dividiendo la información en tres grupos funcionales:

* **Tablas Maestras (Dimensiones):** `usuarios` y `productos_iap`. Contienen los atributos descriptivos y de catálogo de cada entidad.
* **Tablas Transaccionales y de Actividad (Hechos):** `sesiones`, `partidas`, `compras` e `ingresos_ads`. Registran la actividad del usuario, el progreso del juego, las compras *in-app* y los ingresos por anuncios.
* **Tabla de Adquisición (*User Acquisition*):** `gasto_ua`. Almacena métricas agregadas de marketing por canal (gasto, instalaciones, impresiones y clics).

### Relaciones Principales (Foreign Keys)

* `sesiones.user_id` ➔ `usuarios.user_id`
* `partidas.user_id` ➔ `usuarios.user_id`
* `compras.user_id` ➔ `usuarios.user_id`
* `compras.product_id` ➔ `productos_iap.producto_id`
* `ingresos_ads.user_id` ➔ `usuarios.user_id`
* `gasto_ua.canal` ➔ `usuarios.canal_adquisicion`

### Notas Técnicas del Modelo

* **Monetización híbrida:** Separa los ingresos por compras *in-app* (`compras`, vinculada al catálogo `productos_iap` y con indicador booleano de `reembolso`) de los ingresos publicitarios (`ingresos_ads`, desglosados por `tipo_ad` y `red_ad`), permitiendo analizar ambas fuentes de ingreso por usuario y fecha.
* **Cruce con `gasto_ua`:** En el diagrama, `gasto_ua` figura con `canal` como clave primaria/foránea vinculada a `usuarios.canal_adquisicion`; al evaluar inversión y adquisición a nivel diario, conviene verificar la granularidad temporal de `gasto_ua` (`fecha`) antes de hacer *joins* para evitar duplicidades o agregaciones imprecisas.
