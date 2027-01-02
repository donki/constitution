# Constitución — Mobile

> Amplía la [constitución general](CONSTITUCION-GENERAL.md). El detalle técnico está en
> [constitucion.md](constitucion.md), **Anexo A**.
>
> Alcance: las aplicaciones de `Mobile/`. Cada una tiene por objetivo **Android, Windows o los dos**,
> con el mismo proyecto (Anexo A.1); lo de Android se aplica a las que van a Android y lo de Windows
> (EXE + MSIX, Microsoft Store, carpeta en OneDrive) a las que van a Windows.
>
> Lo que es de una sola aplicación está en el `CONSTITUCION.md` de su repositorio
> ([General §10](CONSTITUCION-GENERAL.md)).
>
> **Última actualización: 2027-01-02**

---

## 1. Estructura

- Una carpeta por app dentro de `Mobile/`, con su propio repositorio git.
- `Mobile/Shared/` contiene la firma y el código común. Se referencia con `..\Shared\...`.
  **No mover ninguna app fuera de `Mobile/`** o se rompen esas rutas.
- `Mobile/GooglePlayConsole/<app>/` guarda la ficha (`ficha.md`), el icono 512, la imagen destacada
  y las capturas de cada app.
- `Mobile/PlayConsole-Videos/` guarda los vídeos de demostración que pide Google.

## 2. Firma

- **Todas las apps se firman con la misma clave que File Manager**, sin excepciones:
  `Mobile/Shared/socratic.keystore`, alias `smsforwarder`
  (SHA1 `C1:CF:43:32:98:3B:A0:DA:B5:70:7C:13:DF:98:7A:DC:CD:60:E2:A4`). Las 8 apps la usan, Music
  Player incluido. **Ninguna app tiene *upload key* propia** (salvo las excepciones de abajo): si
  alguna aparece firmada con otra
  clave, se corrige para que use la de File Manager — nunca al revés — y se comprueba que su csproj
  importe `..\Shared\signing.props` sin sobrescribir `AndroidSigningKeyStore` ni
  `AndroidSigningKeyAlias`.
- **Keystores que NO se usan.** Quedan dos copias sueltas que no valen para firmar:
  `Mobile/Shared/socratic-musicplayer-upload.keystore` (intento descartado de clave propia para
  Music Player) y `Mobile/Hiker/Hiker/socratic.keystore` (copia antigua, distinta de la compartida;
  su `keystore.password.txt` es de Hiker y no abre la clave común). La única válida es la que
  referencia `signing.props`.
- **Apps nuevas: que usen la clave de File Manager desde el alta** (Josep, 2026-09-28). La clave
  compartida es la **clave de firma** de las apps ya publicadas; si una app nueva se deja con la
  firma que genera Google, Play rechaza el primer bundle firmado con la compartida con *"APK signed
  with a key that is also used to sign an APK that is delivered to users. Because this app is
  enrolled in App Signing, you should create a different key"*, y reintentar no sirve (Credentials,
  2026-09-28, tres intentos; Task Manager y TDT Online, 2026-09-08/13). **No se crea ninguna clave
  nueva.** Antes de subir la primera versión, en Play Console › la app › *Probar y publicar ›
  Configuración de la app › Firma de aplicaciones* (*App signing*) se elige **usar la misma clave
  de firma que otra app de la cuenta: File Manager**. Solo se puede mientras la app no tenga
  ninguna versión subida y no hay API para hacerlo: lo hace Josep en la consola. Después, el AAB
  firmado con la compartida sube por la API como en el resto.
- **Excepciones**: dos aplicaciones se dieron de alta con clave de subida propia antes de esta regla y
  en Play ya no se puede cambiar. Cada una lo dice en su `CONSTITUCION.md`; no se repite en ninguna más.
- **La clave no se puede perder.** Si se pierde hay que pedirle a Google un *upload key reset*,
  con la espera que eso supone. El certificado público para esa solicitud está exportado en
  `Mobile/Shared/upload_certificate.pem` y en
  `Mobile/GooglePlayConsole/upload_certificate_socratic.pem` (son el mismo):
  `keytool -export -rfc -keystore socratic.keystore -alias smsforwarder -file upload_certificate.pem`
- Configuración centralizada en `Mobile/Shared/signing.props`, importada por cada csproj:
  `<Import Project="..\Shared\signing.props" />`.
- La contraseña **no se guarda en el repositorio**: se pasa al compilar.
  ```
  dotnet publish <proj> -c Release -f <tfm> -p:AndroidPackageFormat=aab \
    -p:AndroidSigningStorePass=<pass> -p:AndroidSigningKeyPass=<pass>
  ```

## 3. Versionado

- `ApplicationVersion` (versionCode) con formato `AAAAMMDDNN` — p. ej. `2026073100`. Leído de otra
  forma: **fecha × 100 + número de compilación del día**.
- **El contador va con dos cifras, rellenado con cero**: `2026090701`, no `202609071`. El versionCode
  es un número, no una fecha: con una sola cifra, un día que llegue a la compilación 13
  (`2026090613`, diez cifras) deja al día siguiente sin sitio, porque `202609071` (nueve cifras) es
  **menor**. Android lo rechaza con `INSTALL_FAILED_VERSION_DOWNGRADE` y Play con `Version code
  must be greater than…`. *(Pasó el 2026-09-07 con Task Manager.)*
- `ApplicationDisplayVersion` con formato `AAAA.MM.DD.NN`, **con el contador a dos cifras**
  (`2026.09.07.01`), igual que el `versionCode`: así la versión legible y el código dicen lo mismo
  y no hay que traducir de uno a otro. *(Decisión de Josep del 2026-09-16; antes iba sin rellenar.)*
- Con dos cifras caben 99 compilaciones al día, que no se agotan; y el número sigue cabiendo en el
  máximo que admite Android (2 100 000 000) hasta el año 2099.
- Lo único que Android exige es que el número **suba**; que se lea como una fecha es comodidad
  nuestra.
- **El versionCode solo sube, nunca baja.** Antes de compilar una release hay que comprobar qué
  versionCode está publicado en Play; si el csproj tiene uno menor, se corrige primero.
- El versionCode del csproj y el del AAB publicado deben coincidir. Si se restaura el repositorio
  desde git, hay que revisarlo.

## 4. Permisos

- Se declara **el mínimo imprescindible**. Cada permiso del manifiesto tiene que corresponder a una
  función real y visible de la app.
- Los permisos con función asociada **deben estar promocionados en la ficha de Play Store**: es un
  requisito de política, no una recomendación.
- Los permisos restringidos (SMS, registro de llamadas, ubicación en segundo plano,
  `REQUEST_INSTALL_PACKAGES`, `MANAGE_EXTERNAL_STORAGE`) requieren declaración en la consola y, a
  menudo, un vídeo de demostración.

## 5. Política de Google Play

1. **Casos de uso de SMS/registro de llamadas.** Usar `SEND_SMS` para reenviar mensajes es un caso
   **prohibido** (*"Ineligible use case"*). La única vía válida es ser
   **app de SMS predeterminada** (*default SMS handler*), lo que obliga a implementar los 4
   componentes: `SMS_DELIVER`, `WAP_PUSH_DELIVER`, `SENDTO` y `RESPOND_VIA_MESSAGE`.
   - **El diálogo de gestor por defecto va antes que cualquier permiso.** Una app que es gestor por
     defecto (SMS, teléfono, navegador, asistente…) pide el rol con `RoleManager` **antes que ningún
     permiso en tiempo de ejecución**, notificaciones incluidas. Y ninguna página pide permisos a la
     vez: la primera pantalla se abre en paralelo con `OnCreate`, así que las páginas **esperan** a
     que termine el diálogo del rol. Se prueba quitando el rol y los permisos
     (`cmd role remove-role-holder`, `pm revoke`) y abriendo la app: solo sale el diálogo del rol.
     *(Play rechazó SMS Forwarder 2026.09.23.8 por esto, con el mismo código que aprobó en agosto;
     y el primer arreglo seguía sacando el permiso a la vez que el rol.)*
2. **API objetivo (`targetSdk`): es obligatoria, no una recomendación.** Ninguna app se compila
   ni se sube con una API objetivo por debajo de la que exige Google Play en ese momento.
   - **Hoy la exigencia es API 36 (Android 16)**: desde el **31-ago-2026** se aplica a las apps
     nuevas y a **cualquier actualización** de una app ya publicada. El 35 es otro requisito
     distinto: es el mínimo para que una app *ya publicada* siga siendo visible a usuarios nuevos
     en dispositivos con Android reciente.
   - **Se fija en dos sitios a la vez**, y los dos tienen que decir lo mismo: el TFM con versión
     (`net9.0-android36.0`, nunca `net9.0-android` a secas, que resuelve a la que le apetezca al
     SDK instalado) y `<TargetSdkVersion>36</TargetSdkVersion>` explícito en el csproj.
   - **Se comprueba en el manifiesto generado**, no en el csproj:
     `obj/Release/**/android/AndroidManifest.xml` → `android:targetSdkVersion`. Es el único sitio
     donde consta lo que de verdad se sube.
   - **Antes de cada publicación** se revisa si Google ha movido la exigencia; si la ha movido, se
     sube la API objetivo **antes** de compilar el AAB, no después del rechazo.
   - Hay **prórroga solicitable hasta el 1-nov-2026** desde *Estado de las políticas* en la consola.
   - Referencia: https://support.google.com/googleplay/android-developer/answer/11926878

3. **Pista de prueba cerrada**: `alpha`. Todas las apps llevan los mismos grupos de testers.
4. **Vídeo de demostración**: sin cortes, mostrando el flujo completo que justifica los permisos.
4b. **Declaraciones de la consola que bloquean la subida.** Hay permisos que la API deja subir pero
   **no dejan cerrar el `commit`** hasta que se rellena un formulario en la consola web. No es un
   error del script: es política, y el mensaje lo dice tal cual.
   - **Servicios en primer plano** (`FOREGROUND_SERVICE_*`): *App content › Foreground service
     permissions*. Sin ella, el commit devuelve `403 You must let us know whether your app uses any
     Foreground Service permissions`. Le pasa a **Hiker** desde que graba rutas con servicio en
     primer plano, y le pasará a Music Player por la reproducción en segundo plano.
   - **`READ_SMS` y demás permisos restringidos**: declaración de permisos, con vídeo. Es lo que
     tiene bloqueado a SMS Forwarder.
   - **App en estado borrador** (alta nueva, sin ninguna publicación): las releases solo se pueden
     crear con `status: draft`; con `completed` la API responde
     `400 Only releases with status draft may be created on draft app`.
5. **Developer verification** (requisito nuevo, independiente del targetSdk). Para que una app se
   instale en un dispositivo Android certificado, su nombre de paquete debe estar registrado y
   vinculado a un desarrollador con identidad verificada.
   - **Las 8 publicadas quedan cubiertas de oficio**: al crear la app en Play Console el paquete se
     registra automáticamente, y la verificación de identidad que ya exigía Play sirve como
     verificación de desarrollador.
   - **Comprobar una vez** en la portada de Play Console que no hay avisos de paquetes sin registrar,
     y en *Configuración › Cuenta de desarrollador* que la identidad sigue verificada. Un paquete sin
     registrar el **30-sep-2026** puede suponer retirada **global** de la tienda, aunque el bloqueo de
     instalación aún no aplique en España.
   - **Fechas**: 30-sep-2026 en Brasil, Indonesia, Singapur y Tailandia; global en 2027.
   - **APK firmados con `socratic.keystore`**: esa firma **no** está registrada — lo que se distribuye
     por Play va firmado con la clave de Play. Instalar por `adb` seguirá funcionando siempre, pero si
     algún día se reparten APK fuera de Play habrá que registrar los paquetes con la clave propia en
     la Android Developer Console, aportando un APK firmado con ella
     (certificado en `GooglePlayConsole/upload_certificate_socratic.pem`).
   - Referencia: https://developer.android.com/developer-verification/guides/google-play-console
6. **Una aplicación de Play no se actualiza sola por otra vía** (2027-01-02). `REQUEST_INSTALL_PACKAGES`
   no se puede usar para actualizarse a sí misma ni para llevar otros APK dentro. El aviso de versión
   nueva ([General §6.16](CONSTITUCION-GENERAL.md)) abre la ficha de Play en el paquete de Play; la
   descarga del APK va solo en el paquete de GitHub, y se separa **al compilar**, no con una comprobación
   en marcha.
   - Referencia: https://support.google.com/googleplay/android-developer/answer/16558241

## 6. Publicación

Orden estándar:

1. Bump de versión en el csproj.
2. `dotnet publish` firmado → AAB.
3. Verificar el `versionCode` real en `obj/Release/**/android/AndroidManifest.xml`.
4. Subir con el script de Python (service account `hiker-433118`) a `alpha` + `internal`.
5. Probar en dispositivo real.
6. Promover a producción solo tras el re-test.

Notas de la API:
- El flag `changesNotSentForReview=True` lo exigen unas apps y lo prohíben otras según tengan o no
  cambios pendientes de revisión. **Probar sin él primero.**
- `edits().testers().update()` **reemplaza** la lista de grupos: hay que leer la actual y hacer
  merge, nunca sobrescribir.

## 7. Interfaz

- Se aplica el sistema de diseño índigo común y `ModernDialog` en vez de los diálogos del sistema.
- **Botones con iconos**, no con palabras, y los iconos **siempre planos**: SVG de línea de 24×24 en
  `Resources/Images/ic_*.svg`, nunca emoji (ver [General §6.2](CONSTITUCION-GENERAL.md)).
- Pantalla **About** homogénea en todas (logo, versión, contacto, idioma, licencia).
- Las que sincronizan enseñan **quién ha entrado** y con qué cuenta, en Ajustes, y permiten salir.
- **Botón de atrás del móvil** *(regla del 2026-09-26)*:
  - En cualquier pantalla que no sea la de inicio, **vuelve a la pantalla anterior**, igual que la
    flecha de la barra superior. Si hay algo abierto encima (un menú lateral, un diálogo, un modo de
    selección, un buscador), primero se cierra eso.
  - En la **pantalla de inicio**, la aplicación **se oculta y se ve la pantalla del sistema**
    (`MoveTaskToBack(true)`), sin cerrarse ni preguntar: al volver sigue donde estaba.
  - Ojo: si `MainActivity` sobrescribe `OnBackPressed`, el Shell y las páginas **no ven** el botón.
    La decisión «¿hay pantalla anterior?» la toma quien sí lo sabe (la navegación del Shell); solo
    cuando no la hay se llama a `MoveTaskToBack`.
  - **Abierta desde otra app** («Abrir con», regla del 2026-10-31): si la pantalla se abrió por un
    `ACTION_VIEW` de otra aplicación, atrás **vuelve a esa aplicación** (`Finish()` de la actividad),
    no a la pantalla de inicio propia ni al escritorio. `MoveTaskToBack(true)` no sirve aquí: la
    actividad vive en la tarea de la otra app y se iría al fondo la tarea entera. La decisión va en
    `MainActivity` (`AppPlatform.ReturnToCaller`); referencia: PDF Reader y TXT Reader.
  - **Android 16 con `targetSdk 36` activa el «atrás predictivo»** y el botón deja de llegar a
    `Page.OnBackButtonPressed` y al Shell: la aplicación se cierra desde cualquier pantalla. Hasta
    que MAUI lo soporte, en el `<application>` del manifiesto va
    `android:enableOnBackInvokedCallback="false"`. En el emulador con Android 14 no se ve: hay que
    probarlo en el Xiaomi (File Manager, 2026-09-26).
  - Con menú lateral (Shell), Configuración o Acerca de abiertas desde el menú vuelven a Inicio con
    atrás: `AppShell.OnBackButtonPressed` (referencia: `Mobile/FileManager/AppShell.xaml.cs`).
  - Se prueba en el móvil con el gesto y con el botón de atrás, en cada pantalla.

## 8. *(Movida)*

Cuenta, servidor y cifrado de Task Manager: en el `CONSTITUCION.md` de su repositorio.

## 9. Pruebas en dispositivo

- Dispositivos de referencia: Xiaomi `24090RA29G` (Android 16) y tablet Samsung `SM-X130`.
- El material de pruebas va en `testing/<app>/`, con `testing/PRUEBAS.md` como índice.
- **Instalar por adb en Xiaomi/HyperOS**: además de activar *"Install via USB"* en las opciones de
  desarrollador, aparece un diálogo en pantalla con cuenta atrás de **6 segundos** que se
  auto-deniega. Hay que pulsar **Install** dentro de ese margen; si no, el error es
  `INSTALL_FAILED_USER_RESTRICTED`, que despista porque parece un problema de permisos.
- Instalar un APK firmado localmente sobre una app instalada desde Play da
  `INSTALL_FAILED_UPDATE_INCOMPATIBLE` (firma de Play ≠ upload key). Hay que desinstalar primero.


## 10. *(Movida)*

Usuario anónimo, servidor, avisos y ubicación de Family Together: en el `CONSTITUCION.md` de su
repositorio.

## 11. Paso a producción en Google Play: el cuestionario, preparado en cada app

*(Josep, 2026-10-01.)* Para pasar de la prueba cerrada a producción, Play Console (Panel › Solicitar
acceso a producción) pide un cuestionario. Cada app de Play lleva sus respuestas preparadas en
**`docs/PLAY-PRODUCCION.md`** de su repositorio, en el idioma de la consola (catalán), con cada texto
de **300 caracteres como máximo** (su longitud entre paréntesis), listas para pegar.
Referencia: `Mobile/PDFReader/docs/PLAY-PRODUCCION.md`. Las preguntas:

- **Informació sobre la prova tancada**
  1. Com has reclutat usuaris per a la prova tancada? (300) — los cuatro grupos públicos de
     verificadores (`GRUPOS-VERIFICADORES.md` en la raíz de proyectos), sin proveedores de pago, y
     las pruebas propias en dispositivo real.
  2. Fins a quin punt t'ha resultat fàcil reclutar verificadors? (Molt difícil … Molt fàcil).
  3. Descriu la implicació dels verificadors: si han fet servir totes les funcions i si l'ús és
     coherent amb el d'un usuari real; si no, quines diferències esperaries. (300)
  4. Resum dels suggeriments rebuts i com els has recollit. (300)
- **Informació sobre l'aplicació**
  5. A quin públic objectiu va dirigida? (300)
  6. Com proporciona valor als usuaris? (300)
  7. Quantes instal·lacions esperes el primer any? (0-10.000 · 10.000-100.000 · 100.000-1.000.000 ·
     Més d'1 milió · No ho sé).
- **Preparació per a la producció**
  8. Quins canvis has fet en funció del que has après durant la prova tancada? (300) — sale del
     CHANGELOG desde que la app entró en prueba cerrada.
  9. Com has decidit que està preparada per a producció? (300) — banco de pruebas (General §8.6),
     pruebas en dispositivo real (§9), Android Vitals sin fallos, ficha y seguridad de datos completas.

Reglas: **nunca inventar** lo que hicieron o dijeron los verificadores; lo que solo se sabe mirando la
consola (si la usaron, comentarios, fallos en Android Vitals) va marcado con ⚠ para que Josep lo
compruebe antes de enviarlo. El fichero se crea al subir una app nueva a la prueba cerrada y se pone
al día en cada versión que cambie lo que dice (cambios, número de pruebas).

## 12. Avisos técnicos de Google Play: barras, orientación y tamaño del DEX

Regla del 2026-12-13, tras el correo de Play del 2026-12-10 (plazo **15-2-2027**). Se cumple en toda
app de Android **antes de su primera versión en producción** y no se deshace después.

1. **Nada de atributos obsoletos de las barras del sistema.** Ni `android:statusBarColor` ni
   `android:navigationBarColor` en los `styles.xml`: desde Android 15 no hacen nada y Play los marca
   como obsoletos para «extremo a extremo». El contenido se coloca con *insets*.
2. **Orientación sin bloquear.** Ni `ScreenOrientation` en `[Activity]` ni `android:screenOrientation`
   en el manifiesto: en tablets y plegables con Android 16 el bloqueo se ignora. La actividad declara
   los `ConfigurationChanges` (`ScreenSize | Orientation | ScreenLayout | SmallestScreenSize`…) para
   que girar no la reinicie, y **todas las pantallas se repasan en horizontal**.
3. **R8 encendido y el DEX por debajo de 10 MB.** Play exige un 25 % de optimización, reducción y
   ofuscación a las apps con más de 10 MB de DEX
   ([requisito](https://support.google.com/googleplay/android-developer/answer/18852573)). En .NET no
   se puede ofuscar (el `proguard_xamarin.cfg` del SDK trae `-dontobfuscate`), así que el objetivo es
   **bajar de 10 MB**, lo que deja a la app fuera de la exigencia. Se mide con los `.dex` del AAB.
   Receta:
   - En el `PropertyGroup` de Release Android, `<AndroidLinkTool>r8</AndroidLinkTool>`.
   - Un `Platforms\Android\proguard.cfg` (solo `-dontwarn **`) metido con
     `<ProguardConfiguration Include="Platforms\Android\proguard.cfg" />`. Las clases puente
     (`crc64…`) y las enlazadas las conserva el SDK.
   - **`AndroidLinkMode` no puede ser `None`.** Con `None` el SDK no genera las reglas que conservan
     las clases Java enlazadas, y R8 quita `com.microsoft.maui.PlatformInterop`: la app compila y se
     cierra al abrirse. Se usa `SdkOnly`, que solo recorta el SDK de .NET, nunca el código de la app
     (Hiker, 2026-12-13).
   - **Si aun así no baja de 10 MB**, el culpable son las reglas `-keep` genéricas que el SDK escribe
     en `proguard_project_references.cfg` para cada clase enlazada. Un target
     `BeforeTargets="_CompileToDalvik"` borra con una expresión regular las de los paquetes que solo
     usa Java por dentro (Tink; en Family Together también `androidx.constraintlayout.core`).
     Plantilla: target `SocQuitarKeepTink` de `Mobile/FileManager/FileManager.csproj`.
   - **Una aplicación cerca del límite mide el DEX en cada versión**, antes de subir el AAB (la suma de
     los `base/dex/*.dex`): la cifra se apunta en el CHANGELOG y, si llega a 10 MB, no se sube hasta
     bajarla. Cuáles son lo dice su `CONSTITUCION.md`.
   - Se aprovecha para llevar también 32 bits:
     `<RuntimeIdentifiers>android-arm;android-arm64;android-x64</RuntimeIdentifiers>`.
   - **Prueba:** APK universal con bundletool desde el AAB firmado e instalado en un móvil real;
     repaso de **todas** las pantallas, en vertical y en horizontal. R8 rompe al ejecutar, no al
     compilar.
   - **Firma en Play:** las que tienen clave de subida propia (§2) firman el AAB sin firmar con
     `jarsigner` y su keystore, como dice su `CONSTITUCION.md`.
