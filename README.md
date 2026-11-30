# Cappucare Stock — Control inteligente y oportuno de existencias

Aplicación Android (Kotlin · Jetpack Compose · Material 3 · MVVM · Room · Retrofit) para el caso de **Cappucare**, organización dedicada a la venta de productos e insumos médicos. Permite controlar existencias, disponibilidad y movimientos (recepción, salidas y ventas), consultar el stock de cualquier producto y anticipar la reposición cuando un producto queda bajo su nivel mínimo.

**Asignatura:** DSY1105 – Desarrollo de Aplicaciones Móviles · Sección 001V (San Bernardo) · Evaluación Parcial 3 · **Datos:** íntegramente ficticios (RNF-04), sin conexión a sistemas reales (RNF-05).

**Integrantes:** Nicolás Ignacio Fuentes Fuentes · Manuel Sepúlveda

## Funcionalidades

- Inicio de sesión con dos perfiles (Personal encargado y Usuario autorizado) y permisos por perfil.
- Catálogo de productos: crear, consultar, editar, cambiar estado y **eliminar** (solo productos sin movimientos), con búsqueda, filtro por categoría y lectura de códigos QR con la cámara.
- Ingresos y salidas (incluidas las ventas) con responsable, fecha y actualización automática del stock en una sola transacción.
- Alertas de reposición de los productos bajo su nivel mínimo, con notificación local.
- Historial por producto o general, con saldo, resumen, filtro y exportación a CSV.
- **API externa (Retrofit):** indicadores económicos del día (dólar, euro, UF y UTM) desde mindicador.cl en el Panel, como apoyo para cotizar compras.

## Persistencia: base de datos local

Por indicación del docente (no hay backend para esta evaluación), la app trabaja con **SQLite local mediante Room**: todos los datos de productos, movimientos y usuarios se guardan en el equipo (archivo `cappucare_local.db`), sobreviven al cierre de la app y funcionan sin conexión. El CRUD completo (crear, leer, actualizar y eliminar) se hace contra esta base. Internet solo se usa para la API externa de indicadores; si no hay conexión, únicamente esa tarjeta muestra el error y el resto de la app sigue funcionando.

## Endpoints usados

| Tipo | Método y URL | Uso en la app | Dónde |
|---|---|---|---|
| API externa (pública) | `GET https://mindicador.cl/api` | Indicadores del día: se muestran dólar, euro, UF y UTM en la tarjeta "Indicadores del día" del Panel | `data/remote/ApiService.kt`, `RetrofitInstance.kt`, `data/repository/IndicadoresRepository.kt`, `viewmodel/IndicadoresViewModel.kt`, `ui/components/TarjetaIndicadores.kt` |
| Microservicio propio | — | No aplica: por indicación del docente se mantiene la versión con SQLite local (Room) | `data/repository/FuenteLocal.kt` |

## Perfiles y usuarios de prueba

| Perfil | Usuario | Clave | Puede |
|---|---|---|---|
| Personal encargado | `encargado@cappucare.cl` | `encargado123` | Todo: crear y editar productos, cambiar su estado, registrar movimientos, consultar, ver alertas e historial |
| Usuario autorizado | `ventas@cappucare.cl` | `ventas123` | Consultar disponibilidad, registrar ingresos y salidas, ver alertas e historial. **No** crea ni edita productos ni cambia su estado (RN-08, supuesto SUP-06) |

Las claves de prueba nunca se guardan en texto plano: la base almacena su resumen SHA-256 con sal (`reglas/Seguridad.kt`). El login es real (no existe modo de acceso alternativo) y el nombre y perfil del usuario con sesión quedan registrados como responsable de cada movimiento.

## Datos de ejemplo

Se cargan una sola vez al crear la base: 2 usuarios, 8 productos (P1 a P8, códigos `CUR-001`, `CUR-002`, `PRO-001`, `PRO-002`, `MED-001`, `MED-002`, `HIG-001`, `ORT-001`) y 11 movimientos (M1 a M11). Los movimientos están **cuadrados con el stock**: para cada producto, ingresos menos salidas es igual a su cantidad disponible (RN-01), y una prueba unitaria lo verifica. Con estos datos las alertas de reposición muestran P2 (8 de 15), P4 (3 de 10) y P6 (0 de 3).

---

## Requerimientos funcionales

| Código | Requerimiento | Estado | Dónde |
|---|---|---|---|
| RF-00 | Inicio de sesión del personal (campos obligatorios, credenciales, mensaje genérico, cerrar sesión, recordar el último usuario con DataStore) | Implementado | `LoginScreen`, `CappucareViewModel.login()/logout()`, `Validaciones.validarLogin()`, `Seguridad`, `PreferenciasSesion` |
| RF-01 | Ingresar y editar un producto (código, nombre, descripción, categoría, unidad, nivel mínimo, ubicación) con validación por campo y código único | Implementado | `ProductoFormScreen`, `Validaciones.validarProducto()`, `FuenteLocal.guardarProducto()` |
| RF-02 | Clasificar y filtrar productos por categoría | Implementado | `ProductosScreen` (selector de categoría), `ReglasInventario.filtrarProductos()` |
| RF-03 | Actualizar el estado de un producto (confirmación antes de "Dado de baja"; el estado debe ser coherente con la cantidad) | Implementado | `ProductoDetalleScreen`, `ReglasInventario.validarCambioEstado()`, `CappucareViewModel.cambiarEstado()` |
| RF-04 | Registrar un ingreso (recepción de mercadería) con cantidad y fecha | Implementado | `RegistrarMovimientoScreen`, `Validaciones.validarMovimiento()`, `FuenteLocal.registrarMovimiento()` |
| RF-05 | Registrar una salida (incluidas las ventas) con cantidad, motivo y fecha | Implementado | `RegistrarMovimientoScreen` (motivo con chips), `Validaciones.validarMovimiento()` |
| RF-06 | Registrar el responsable (nombre y perfil) de cada movimiento, tomado de la sesión | Implementado | `CappucareViewModel.registrarMovimiento()`, `Movimiento.responsable/responsablePerfil`, `HistorialMovimientosScreen` |
| RF-07 | Actualizar automáticamente la cantidad disponible (y pasar a Agotado / Disponible al llegar a 0 o reponer) | Implementado | `ReglasInventario.aplicarMovimiento()`, transacción en `FuenteLocal.registrarMovimiento()` |
| RF-08 | Consultar la disponibilidad de cualquier producto: búsqueda por nombre o código mientras se escribe, o escaneando su QR | Implementado | `ProductosScreen`, `ProductoDetalleScreen`, `BotonEscanearCodigo`, `ReglasInventario.buscarPorCodigo()` |
| RF-09 | Identificar productos bajo su nivel mínimo (alertas, contador del Panel, marca en la lista, aviso en el detalle) | Implementado | `ReglaReposicion`, `ReposicionScreen`, `PanelScreen`, `ProductosScreen`, `ProductoDetalleScreen` |
| CRUD | Eliminar un producto **sin movimientos** (por ejemplo, uno creado por error), con confirmación y solo para el Personal encargado. Si tiene historial se da de baja (RN-06) | Implementado | `ProductoDetalleScreen`, `CappucareViewModel.eliminarProducto()`, `FuenteLocal.eliminarProducto()`, `ProductoDao.eliminarPorId()` |
| RF-10 | Historial comprensible por producto o general, del más reciente al más antiguo, con saldo, resumen y filtro por tipo; exportable a CSV | Implementado | `ReglasHistorial`, `HistorialMovimientosScreen` |

### Reglas de negocio

| Código | Regla | Cómo se cumple |
|---|---|---|
| RN-01 | La cantidad disponible se deriva de los movimientos | El formulario de producto no tiene cantidad; solo cambia en la transacción de `registrarMovimiento()`; al editar se conserva |
| RN-02 | Toda salida tiene motivo; las ventas, motivo "Venta" | `Validaciones.validarMovimiento()` ("Elige el motivo de la salida"); el motivo solo se guarda en salidas |
| RN-03 | El stock nunca queda negativo | Validación en el formulario ("Solo hay N disponibles") y segunda barrera en el repositorio, dentro de la transacción |
| RN-04 | El código de producto es único | Validación sin distinguir mayúsculas + índice único en Room + código guardado en mayúsculas |
| RN-05 | Todo movimiento tiene responsable, fecha y hora | Los asigna el ViewModel/repositorio; no se escriben a mano |
| RN-06 | Los movimientos no se editan ni se eliminan | El DAO de movimientos solo tiene `@Insert` y consultas; la pantalla es de solo lectura |
| RN-07 | "Bajo el mínimo" = disponible **menor estricto** que el mínimo, sin los dados de baja | Una sola implementación (`ReglaReposicion.estaBajoMinimo`) para todas las pantallas |
| RN-08 | Permisos según el perfil | `Perfil.puedeEditarCatalogo`; crear, editar, cambiar estado y eliminar solo para el encargado; se ocultan las acciones y el ViewModel lo vuelve a verificar ("No tienes permiso para realizar esta acción.") |

### Requisitos no funcionales y restricciones

| Código | Estado | Detalle |
|---|---|---|
| RNF-01 / RT-02 | Implementado | Room: los datos sobreviven al cierre de la app y funcionan sin conexión |
| RNF-02 | Implementado | Producto preseleccionado desde el detalle; registrar una venta son 4 toques más la cantidad; búsqueda en vivo; errores bajo cada campo |
| RNF-03 | Implementado | Movimiento y cantidad en una sola `@Transaction` (`withTransaction`) |
| RNF-04 / RNF-05 | Implementado | Solo datos ficticios; sin URLs ni credenciales de sistemas reales; el acceso a datos está en el repositorio |
| RNF-06 (opcional) | Implementado | Cámara con ZXing para leer QR o código de barras; el permiso se pide al tocar el ícono (con el catálogo guardado en el equipo, también sin conexión) |
| RNF-07 (opcional) | Implementado | Notificación local solo cuando un movimiento hace cruzar el mínimo; `POST_NOTIFICATIONS` en Android 13+ desde Alertas de reposición |
| RNF-08 | Implementado | Clave oculta por defecto, claves como SHA-256 con sal, cierre de sesión que limpia la pila y vuelta al login si la app se restaura sin sesión |
| RNF-09 | Implementado | minSdk 24; Room fuera del hilo principal (`suspend`/`Flow`); listas con `LazyColumn`; una prueba verifica la búsqueda con 200 productos |
| RNF-10 / RT-01 | Implementado | MVVM: un ViewModel, un repositorio, reglas en Kotlin puro; pantallas que solo dibujan |

### Recursos nativos

1. **Cámara** (QR y códigos de barras): buscar o elegir un producto sin escribir.
2. **Notificaciones locales** con permiso en tiempo de ejecución: aviso de reposición.
3. **Selector de archivos del sistema (SAF)**: exportar el historial a CSV sin permisos de almacenamiento.

### Supuestos y decisiones de diseño (pendientes de confirmar con el CITT)

- Categorías, estados (disponible, agotado, vencido, dado de baja) y motivos de salida son propuestas ajustables en los enums de `model/`.
- Un solo punto de almacenamiento (SUP-05); nivel mínimo fijo por producto (SUP-07); datos solo en el dispositivo (SUP-08).
- Al llegar a 0 un producto Disponible pasa a Agotado y vuelve a Disponible con un ingreso; Vencido y Dado de baja no cambian solos.
- No se vende un producto Vencido o Dado de baja; un producto Dado de baja no recibe ingresos (sí salidas de ajuste, merma, vencimiento u otro).
- Agotado solo se puede elegir a mano con 0 unidades y Disponible solo con al menos 1.

---

## Arquitectura

```
Pantalla (Compose) → CappucareViewModel → FuenteDatos (repositorio) → FuenteLocal → AlmacenRoom → DAO → Room "cappucare_local.db"
      ↑ collectAsState()     StateFlow                                       └── reglas/ (Kotlin puro, probadas con JUnit)

Tarjeta del Panel → IndicadoresViewModel → IndicadoresRepository → ApiService (Retrofit + Gson) → https://mindicador.cl/api
```

La API externa tiene su propio ViewModel y repositorio: no se mezcla con los datos del inventario.

Paquete base `com.cappucare.app`:

| Paquete | Contenido |
|---|---|
| `model/` | `Producto`, `Movimiento`, `Usuario`, `Perfil`, `Indicador`, enums y clases de errores de formulario |
| `reglas/` | Reglas de negocio y validaciones en Kotlin puro: `Validaciones`, `ReglasInventario`, `ReglaReposicion`, `ReglasHistorial`, `Seguridad`, `FormatoIndicadores` |
| `data/` | `MockData` (datos ficticios de ejemplo) |
| `data/local/` | Room: `Entidades`, `Daos`, `AppDatabase` (versión 1, carga inicial), `AlmacenLocal`/`AlmacenRoom`, `Mapeos`; DataStore: `PreferenciasSesion` (último usuario) |
| `data/remote/` | API externa: `ApiService`, `RetrofitInstance`, `IndicadoresDto`; `ApiResult` (resultado de las operaciones) |
| `data/repository/` | `FuenteDatos` (interfaz que usa el ViewModel), `FuenteLocal` (reglas de negocio sobre Room, transacción movimiento + stock), `IndicadoresRepository` (API externa) |
| `viewmodel/` | `CappucareViewModel` (estado con StateFlow, validación y mensajes) e `IndicadoresViewModel` (Cargando / Éxito / Error) |
| `navigation/` | Rutas, NavHost con transiciones animadas, Snackbar global y guardia de sesión |
| `notificacion/` | Notificación de stock mínimo |
| `ui/components/`, `ui/screen/`, `ui/theme/` | Componentes reutilizables (incluida `TarjetaIndicadores`), pantallas por módulo y tema Material 3 |

Tablas: `usuarios` (índice único en `usuario`), `productos` (índice único en `codigo`) y `movimientos` (clave foránea a `productos` con RESTRICT: no se puede borrar un producto con historial).

Flujo de pantallas:

```
LOGIN ──(login OK)──> PANEL (con la tarjeta de indicadores de la API externa)
PANEL ──> PRODUCTOS ──> DETALLE ──> FORMULARIO (editar) | ELIMINAR (sin movimientos)
                    │           ├─> REGISTRAR MOVIMIENTO
                    │           └─> HISTORIAL (de ese producto)
                    └─> FORMULARIO (nuevo, botón +)
PANEL ──> REGISTRAR MOVIMIENTO | ALERTAS DE REPOSICIÓN | HISTORIAL (todos)
Cerrar sesión ──> LOGIN
```

---

## Cómo ejecutar

1. Android Studio (Koala o superior) con **JDK 17 o 21** como Gradle JVM.
2. **File > Open…** y seleccionar la carpeta que contiene `settings.gradle.kts`. Esperar el Gradle Sync (la primera vez necesita internet).
3. Ejecutar ▶ **Run 'app'** en un emulador o dispositivo con Android 7.0 (API 24) o superior.
4. Ingresar con alguno de los usuarios de prueba. Para la tarjeta de indicadores el equipo necesita internet.

Si Android Studio sugiere actualizar Gradle o el Android Gradle Plugin, **no aceptar**: las versiones están fijadas (Kotlin 2.0.0, KSP 2.0.0-1.0.24, AGP 8.5.2, Gradle 8.7, Room 2.6.1, Compose BOM 2024.09.00).

"Restablecer datos de ejemplo" (en el Login, con confirmación) vuelve a los 8 productos y 11 movimientos de ejemplo. Para probar la cámara usar `docs/qr/hoja_QR_productos.png` (o los PNG individuales) en pantalla.

## Pruebas unitarias y cobertura

Pruebas JVM (no necesitan emulador) en `app/src/test/java/com/cappucare/app/`, con **JUnit 4, MockK y kotlinx-coroutines-test**:

| Archivo | Qué prueba |
|---|---|
| `viewmodel/CappucareViewModelTest.kt` | El ViewModel real: login, permisos por perfil, crear/editar/cambiar estado/eliminar, movimientos y aviso de stock mínimo, historial y errores del repositorio (repositorio simulado con MockK o base en memoria) |
| `viewmodel/IndicadoresViewModelTest.kt` | Estados Cargando / Éxito / Error de la API externa (sin internet, error HTTP, respuesta inválida, reintentar), con el repositorio simulado con MockK |
| `repository/FuenteLocalTest.kt` | Repositorio sobre una base en memoria: login con hash, reglas de negocio, transacción, eliminar solo sin movimientos |
| `repository/IndicadoresRepositoryTest.kt` | Que el repositorio llame a la API correcta y convierta el JSON al modelo (`ApiService` simulado con MockK) |
| `reglas/*Test.kt` | Validaciones, cantidad automática, estados, búsqueda, historial y CSV, reposición, seguridad, datos de ejemplo y formato de los indicadores |

**Cómo ejecutarlas:**

- **Android Studio:** elegir la configuración **Pruebas unitarias** (arriba, junto al botón ▶) y ejecutarla. Corre la tarea Gradle `testDebugUnitTest` y, al terminar, genera automáticamente el reporte de cobertura.
- **Terminal:** `.\gradlew reporteCobertura` (pruebas + cobertura). Si pide Java: `$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"`.
- **Informes:** pruebas en `app/build/reports/tests/testDebugUnitTest/index.html`; cobertura (JaCoCo) en `app/build/reports/jacoco/reporteCobertura/html/index.html`.
- **Prueba de interfaz** (emulador o dispositivo): `app/src/androidTest/.../ui/LoginScreenTest.kt` (título, errores con campos vacíos y mensaje con clave incorrecta).

### Resultados

**140 pruebas unitarias, 0 fallas (100 %):** 84 de reglas de negocio, 24 del repositorio y 32 de los ViewModel.

![Resumen de las 140 pruebas unitarias](docs/capturas/pruebas_unitarias.png)

**Cobertura de la lógica** (`viewmodel`, `data/repository` y `reglas`), medida con JaCoCo. Supera el 80 % exigido:

| Paquete | Instrucciones | Ramas | Líneas |
|---|---|---|---|
| `viewmodel` | 91 % | 86 % | 98 % (162 de 165) |
| `data/repository` | 91 % | 88 % | 95 % (118 de 124) |
| `reglas` | 98 % | 91 % | 100 % (157 de 157) |
| **Total** | **94 %** | **90 %** | **98 % (437 de 446)** |

![Reporte de cobertura JaCoCo](docs/capturas/cobertura.png)

La medición excluye las pantallas (Compose), la base Room y los modelos de datos porque no tienen lógica propia. Las pantallas se prueban con la prueba de interfaz de `androidTest`.

## APK firmado

| Archivo | Ubicación |
|---|---|
| APK firmado (release, versión 3.1) | [`app/release/app-release.apk`](app/release/app-release.apk) |
| Llave de firma | [`firma/cappucare-release.jks`](firma/cappucare-release.jks) (alias `cappucare`) |
| Bitácora de firma (certificado, huellas, fechas y pasos) | [`firma/BITACORA_FIRMA.md`](firma/BITACORA_FIRMA.md) |

Las contraseñas de la llave **no** están en el repositorio.

**Cómo se generó (Guía 16, asistente de Android Studio):**

1. **Build > Generate Signed App Bundle or APK… > APK > Create new…**: se creó la llave `firma/cappucare-release.jks` con el alias `cappucare` (RSA 2048, válida por 25 años) y los datos del certificado (`CN=Nicolas Fuentes, OU=DSY1105-001V, O=Duoc UC, L=San Bernardo, C=CL`).
2. Variante **release** > **Create**. El APK queda en `app/release/app-release.apk`.
3. Esta versión de Android Studio ya no muestra las casillas V1/V2 y, como la app parte en Android 7.0 (`minSdk 24`), firma solo con V2. Para cumplir **V1 + V2**, se firmó el mismo APK con `apksigner`, que es la herramienta oficial del SDK:
   ```
   apksigner sign --ks firma\cappucare-release.jks --ks-key-alias cappucare --v1-signing-enabled true --v2-signing-enabled true app\release\app-release.apk
   ```
4. Verificación de la firma (V1, V2 y V3 en `true`, firmado con el certificado propio):
   ```
   apksigner verify --min-sdk-version 23 --verbose --print-certs app\release\app-release.apk
   ```

![Verificación del APK firmado con apksigner](docs/capturas/apk_firmado.png)

La llave `.jks` y el APK firmado en el proyecto:

![Llave .jks y APK firmado en el proyecto](docs/capturas/jks_y_apk.png)

**Instalar el APK:** copiarlo al teléfono o tableta, abrirlo y permitir la instalación de apps de origen desconocido. También se puede usar `adb install app\release\app-release.apk`.

## Control de versiones

Repositorio en GitHub con una rama por cada cambio y merge a `main` (`git merge --no-ff`, para que cada cambio quede visible en el historial). El primer commit es la plantilla de la Experiencia 3 entregada por el docente, sin cambios.

| Rama | Cambio |
|---|---|
| `main` | Plantilla base de la Experiencia 3 y los merges de cada rama |
| `refactor/solo-modo-local` | Solo persistencia local (Room/SQLite), por indicación del docente |
| `feature/eliminar-producto` | Eliminar productos sin movimientos (completa el CRUD) |
| `feature/api-externa-indicadores` | API externa con Retrofit (mindicador.cl) en el Panel |
| `prueba/viewmodel-cobertura` | Pruebas del ViewModel y de la API externa (MockK) y reporte de cobertura JaCoCo |
| `documentacion/apk-firmado-readme` | APK firmado, llave `.jks`, bitácora de firma y este README con capturas |
