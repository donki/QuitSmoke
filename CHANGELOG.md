# Changelog

Todos los cambios relevantes de QuitSmoke se documentan en este fichero.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y el versionado las reglas de la [Constitución del proyecto](constitution/constitucion.md) (§6):
`ApplicationDisplayVersion` (legible) y `ApplicationVersion` (entero incremental) se
actualizan en sincronía antes de cada publicación.

## [2026.10.24.0] — 2026-10-24

`versionCode`: 2026102400

### Cambiado
- Versión nueva para la prueba cerrada de Google Play; sin cambios en la aplicación.

## [2026.10.02.0] — 2026-10-02

`versionCode`: 2026100200 (sustituye a la 2026.09.30.0, que no llegó a subirse a Play)

### Cambiado
- **La lógica sale de las pantallas** (constitución General 8.6, mínimo 90 % de toda la app):
  Inicio, Histórico, Configuración y Acerca de pasan a *view models* (`ViewModels/`) que se prueban
  sin móvil; las páginas enlazan sus etiquetas y solo leen y rellenan los campos. La comprobación
  de versión y el botón «Fumar» de la notificación también se prueban.
- Banco: 73 pruebas; cobertura de toda la app del 58 % al 79 % (con el método nuevo, que cuenta las
  líneas ejecutables de verdad; con el anterior, la 2026.09.30.0 salía con un 46 %).

### Quitado
- Código muerto: el gráfico del Histórico (no se usaba), un conversor sin usar y el servicio de
  pantalla encendida, registrado pero nunca llamado.

### EN
- Screen logic moved out of the pages into tested view models (Home, History, Settings, About),
  plus the update check and the notification's "Smoke" button. 73 tests; whole-app coverage
  58 % → 79 %. Removed unused code (history chart, a converter, the keep-screen-on service).

## [2026.09.30.0] — 2026-09-30

`versionCode`: 2026093000

### Corregido
- **El idioma elegido en la app no mandaba hasta pedir el primer texto.** Si un aviso arrancaba la
  app estando cerrada, el consejo salía en el idioma del teléfono aunque en Configuración se hubiera
  elegido el otro. Ahora el idioma guardado se aplica al crear el servicio de textos. Lo encontró la
  prueba nueva `ElIdiomaGuardadoMandaDesdeElPrincipio`.
- `appcast.json` anunciaba la versión «1.10.0», que nunca parecía más nueva que la instalada: el
  aviso de versión nueva no salía nunca. Ahora anuncia esta versión.

### Añadido
- **Pruebas automáticas** (`QuitSmoke.Tests`, xUnit): plan de reducción (horas despierto,
  intervalo, próximo cigarro), precios y ahorro, cambio de día e historial en disco, estadísticas
  del Histórico, divisas, consejos es/en (y que exista su icono), consejos ya vistos y textos es/en.
- Las cuentas del Histórico salen de `Services/HistoryStatistics.cs` y el «hace cuánto» de
  `Helpers/TimeFormat.cs` (antes dentro de las páginas); el resultado en pantalla es el mismo.

## [2026.09.29.0] — 2026-09-29

`versionCode`: 2026092900

### Cambiado
- **Fuera los emoji** (General §6.2): los consejos, los relojes de último y próximo cigarro, las
  tarjetas de Historial y los títulos de Acerca de llevan iconos planos de línea (SVG 24×24, trazo
  índigo) en vez de emoji, que cambiaban de dibujo según el teléfono y se cortaban con la letra
  grande. Cada consejo muestra el icono de su categoría (salud, dinero, familia, motivación…).
- Los botones de idioma llevan la **bandera dibujada** (España / Estados Unidos) junto al nombre,
  uno por fila para que con la letra grande no se corte el nombre; el botón del correo de contacto
  tampoco se corta.
- Las notificaciones quedan solo con texto: «Puedes fumar ahora», «Próximo cigarro» y el botón
  «Fumar» (Android no dibuja imágenes dentro del texto de una acción).
- El botón Actualizar de Historial lleva su icono.

### English
- No more emoji: tips, the last/next cigarette clocks, the History cards and the About headings use
  flat line icons; each tip shows the icon of its category.
- Language buttons show a drawn flag next to the language name, one per row so the name is not
  cut off with large text; the contact e-mail button is no longer cut off either.
- Notifications are text only: "You can smoke now", "Next cigarette" and the "Smoke" button.
- The History refresh button has its icon.

## [2026.09.28.0] — 2026-09-28

`versionCode`: 2026092800

### Añadido
- **Gestor global de excepciones** (General §6.12) con la pieza común `Mobile/Shared/CrashGuard.cs`:
  un error inesperado ya no cierra la aplicación; se registra con su traza en `crash.log` y se
  avisa en el idioma elegido en la app (es/en).

### Corregido
- **Botón de atrás** (Mobile §7): con targetSdk 36 Android 16 activa el «atrás predictivo» y el
  botón no llegaba a la app; se desactiva (`enableOnBackInvokedCallback="false"`). Ahora atrás
  cierra primero el menú lateral o el diálogo abierto; en Historial, Configuración o Acerca de
  vuelve a Inicio; y en Inicio la aplicación pasa a segundo plano en vez de cerrarse.
- Configuración guarda al salir de la pantalla: volver con atrás mientras se escribe en un campo
  ya no pierde lo escrito.

### English
- Global exception handler: an unexpected error no longer closes the app; it is logged and you
  are told in the app's language.
- Back button: closes the side menu or an open dialog first, returns Home from History, Settings
  and About, and on Home sends the app to the background instead of closing it. Settings are saved
  when you leave the screen.

## [2026.09.27.0] — 2026-09-27

`versionCode`: 2026092700

### Corregido
- **Divisas traducidas (General §7)**: los nombres de las 14 divisas de `Currency` salen de
  `ILocalizationService` (claves `currency_<código>` en es/en); con el móvil en inglés ya no se
  ven en castellano. El selector de Configuración rehace la lista al cambiar de idioma y elige la
  divisa guardada de la misma lista que muestra.
- **Correo de contacto traducido**: el asunto («Contacto desde QuitSmoke» / «Contact from
  QuitSmoke») y el cuerpo del correo de Acerca de pasan a las claves `email_subject` y `email_body`;
  el título del selector de aplicaciones de correo y el error sin actividad, a `email_chooser_title`
  y `email_no_activity`. Los avisos de error de Acerca de usan las claves `error` y `ok`.
- **Notificaciones**: el nombre del canal «Estado» (visible en los ajustes de Android) y el botón
  «🚬 Fumar» de la notificación persistente se resuelven por `ILocalizationService`
  (`notif_channel_status`, `notif_smoke_action`) en vez de texto fijo.
- **Configuración**: los estados iniciales «Sin verificar» y «Manual» de batería y autoinicio se
  traducen (`settings_unverified`, `settings_manual`); antes salían siempre en castellano.
- **Sin textos en castellano en el XAML**: se quitan los textos provisionales de `MainPage`,
  `HistoryPage`, `SettingsPage` y `AboutPage` (títulos, etiquetas y botones que el código ya
  rellena), para que no asomen en castellano antes de aplicar el idioma.

## [2026.07.27.0] — 2026-07-27

`versionCode`: 202607270

### Añadido
- **Consejos traducidos (es/en)**: `SmokingTips` pasa a tener catálogo en español e inglés y
  `GetAllTips(lang)` devuelve el del idioma configurado. La pantalla principal usa ahora el catálogo
  completo localizado (antes 5 consejos fijos en español) y las notificaciones también.

### Corregido
- **Notificaciones traducidas (§8 i18n)**: los textos de las notificaciones ("Puedes fumar ahora",
  "Próximo cigarro", estado, "Límite diario alcanzado", botón "Fumar") se resuelven por
  `ILocalizationService` (claves `notif_*` en es/en), inyectado en `NotificationService`.
- **Ajustes se autoguardan**: al editar un campo o cambiar un selector en Configuración se guarda
  solo; el botón "Guardar" queda oculto.
- **Barra de estado ya no tapa el reloj**: `MainActivity` deja de dibujar edge-to-edge bajo la barra
  de estado (`SetDecorFitsSystemWindows(true)` + color de marca).
- **Permisos justificados (§A.3)**: cada `uses-permission` lleva su justificación y se retira
  `ACCESS_NETWORK_STATE` (no se usa).
- **DI (§5/§7)**: `AboutPage` resuelve `ILocalizationService` por el contenedor en vez de instanciarlo.
- Consejo con "pesos" corregido a texto neutro (la moneda por defecto es €).

## [2026.07.26.0] — 2026-07-26

`versionCode`: 202607260

### Añadido
- **Marcar "🚬 Fumar" desde la notificación**: la notificación de estado persistente (con el
  recuento de hoy) lleva ahora un botón de acción **Fumar**. Al pulsarlo se registra un cigarro
  **sin abrir la app** y la notificación se actualiza en el momento. Implementado con la categoría
  `Status` de `Plugin.LocalNotification` (registrada en `MauiProgram`) y el manejador
  `App.OnNotificationActionTapped`. La notificación persistente se muestra/actualiza al arrancar y
  tras cada registro.
- `EmbedAssembliesIntoApk=true` para Android: evita que un APK Debug instalado suelto aborte al
  arrancar por *fast deployment* (ensamblados fuera del APK).

### Corregido
- **Versión al esquema CalVer de la constitución (§A.4)**: pasa de `1.10.0`/`110` (semver, no
  conforme) a `2026.07.26.0`/`202607260` (`AAAA.MM.DD.N` + `versionCode AAAAMMDDN`).
- **Texto del menú lateral invisible**: dentro de un `Shell.ItemTemplate` los `{StaticResource}`
  de color no resolvían en runtime y las etiquetas de navegación salían sin color. Se fijan
  colores literales `AppThemeBinding` (claro `#2C3E50`, oscuro `#E8ECF1`).

## [No publicado]

### Añadido
- Aviso legal de exención de responsabilidad (software "tal como está", sin
  garantías, uso bajo propio riesgo) en la pantalla "Acerca de", localizado en
  español e inglés (Constitución §6).
- `THIRD-PARTY-NOTICES.md` con el inventario de dependencias de terceros y sus
  licencias (todas MIT) (Constitución §4).

### Cambiado
- Eliminada la arquitectura MVVM por ser demasiado pesada para esta app: se
  retiran los ViewModels y la dependencia `CommunityToolkit.Mvvm`. La interfaz
  pasa a code-behind ligero que delega en los servicios (Constitución §7).
  `SettingsPage` ahora carga y guarda la configuración directamente contra
  `ISmokingDataService` (corrige además que los datos no se cargaban en los
  controles por falta de bindings).

### Seguridad
- Se dejan de versionar el keystore de firma, la contraseña del keystore y las
  claves (`*.keystore`, `keystore.password.txt`, `*.pem`); añadidos a `.gitignore`
  (Constitución §5). Los ficheros permanecen en disco para firmar localmente.

### Cambios técnicos / refactorización
- Restaurados los ViewModels (`MainPageViewModel`, `SettingsPageViewModel`,
  `HistoryPageViewModel`) que dejaban la solución sin compilar.
- Eliminada la `AboutPage` duplicada y muerta en `Views/`; la activa es `Pages/AboutPage`.
- Añadido el repositorio de gobernanza `constitution` como submódulo de git.
- Añadidos scripts reproducibles de compilación/firmado (`scripts/build.ps1`) y
  publicación a Google Play (`scripts/publish.ps1`).
- Documentada la justificación de cada permiso de Android (`docs/PERMISSIONS.md`).
- Alineada la versión mostrada en la interfaz con la del proyecto: `1.10.0`.

## [1.10.0] - 2025-09-18
### Añadido
- Configuración de "pantalla siempre encendida" cuando el dispositivo está conectado.
- Spinner de carga en la página de historial.
### Corregido
- Cálculos económicos del historial (gasto, ahorro y promedios).

## [1.x] - 2025-09-08
### Añadido
- Página de historial con estadísticas de 30 días.
### Cambiado
- Mejoras de interfaz de usuario.
- Actualización del SDK de .NET MAUI.

## [1.0.0] - 2025-08-31
### Añadido
- Primera versión: registro de cigarrillos, límite diario, notificaciones,
  seguimiento económico con soporte multidivisa y configuración de horarios.
