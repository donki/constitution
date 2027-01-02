# Constitución general — sOCratic

> Norma común a **todo** lo que hay en este repositorio: `Mobile/`, `Games/`, `Tools/` y `Web/`.
> Cada categoría añade la suya, que **amplía** esta pero nunca la contradice:
> [Mobile](CONSTITUCION-MOBILE.md) · [Games](CONSTITUCION-GAMES.md) ·
> [Tools](CONSTITUCION-TOOLS.md) · [Web](CONSTITUCION-WEB.md)
>
> El detalle técnico exhaustivo está al lado, en [constitucion.md](constitucion.md) (secciones 1-24
> + anexos A-D). Este documento es la capa de arriba: lo que aplica a todo el catálogo y lo que se ha
> aprendido trabajando.
>
> Lo que es de una sola aplicación está en el `CONSTITUCION.md` de su repositorio (sección 10).
>
> Los cuatro documentos viven en este repositorio, que cada aplicación monta como submódulo
> `constitution/`. **Se editan aquí**: una copia suelta en la carpeta de trabajo se queda vieja sin
> que nadie se entere.
>
> **Última actualización: 2027-01-02**

---

## 1. Principios no negociables

1. **Licencia MIT y uso comercial.** Todo el código propio y **todas** las dependencias deben ser
   MIT-compatibles y aptas para uso comercial. Si una biblioteca no lo es, se descarta: no se
   discute, se busca alternativa. *(Por eso XTTS quedó fuera y se usan Kokoro y Piper para TTS.)*
2. **Sin anuncios, sin rastreadores, sin analítica.** Esto no tiene excepción ni la tendrá. No se
   mide al usuario, no se le perfila y no se vende nada de lo suyo.
   *Avisos al momento (FCM):* cuando una función necesita que un aviso llegue enseguida con la app
   cerrada, se admite **Firebase Cloud Messaging y solo Messaging**: nada de Analytics, Crashlytics ni
   ningún otro módulo de Firebase. Los mensajes son solo de datos, sin texto legible, y su uso consta
   en la constitución de la aplicación, en la política de privacidad y en la ficha.
3. **Privacidad primero: local por defecto.** El procesamiento es local y las aplicaciones se usan
   sin cuenta. Nada sale del dispositivo salvo lo que el usuario configure explícitamente y
   entienda. Si un requisito choca con esto, gana la privacidad.
4. **Cuenta y servidor, solo cuando la función *es* esa.** Una aplicación puede exigir cuenta y
   guardar datos en un servidor cuando su razón de ser es compartir lo mismo entre varios
   dispositivos o entre varias personas. No es una excepción que se conceda por comodidad: si la app
   funcionaría igual sin cuenta, va sin cuenta. Cuando se aplica:
   - Se usa una cuenta que el usuario **ya tiene** (Google, Microsoft). Nunca una cuenta nuestra:
     así no custodiamos contraseñas.
   - El texto del usuario sale **cifrado** (sección 5). Legible en el servidor, nunca.
   - Se dice claro **qué sale y para qué**: en la pantalla de entrada, en la política de privacidad
     y en la ficha de la tienda, y los tres tienen que decir lo mismo.
   - Sigue sin haber anuncios, rastreadores ni analítica (principio 2).

   Qué aplicaciones tienen cuenta o servidor, por qué y con qué excepciones se registra en la
   constitución de cada una (sección 10). Las demás no tienen ni una cosa ni la otra, y el catálogo no
   se mueve hacia ahí por defecto.
5. **Gratis y completo.** No hay funciones de pago ni recortes artificiales.
6. **Ninguna imagen que pueda infringir derechos de autor o de imagen.** En las fichas de las
   tiendas, la web, los README, los iconos y cualquier material de la aplicación solo van imágenes
   hechas por nosotros o con licencia que permita el uso comercial. Nunca fotos de personas reales
   (cantantes, actores, famosos), carátulas de discos o películas, logotipos ni marcas ajenas, ni
   capturas de otras aplicaciones. Las capturas de pantalla se hacen con **datos inventados**: en un
   reproductor, canciones, grupos y carátulas ficticios creados para la ocasión; nunca la biblioteca
   real de nadie. Si una captura ya publicada incumple esto, se sustituye.
   *(Decisión de Josep del 2026-11-03, al ver fotos de cantantes reales en la ficha de Music Player.)*
7. **Ningún nombre comercial de terceros.** Ni en la interfaz, ni en los textos de novedades, ni en
   las fichas de las tiendas, la web, los README, los CHANGELOG, los comentarios del código, las
   pruebas o las capturas se nombran productos, marcas o empresas ajenas: ni como ejemplo, ni como
   comparación, ni como dato inventado. Se describe qué hacen: «un programa de control remoto»,
   «una aplicación de reuniones», y en el código y las pruebas nombres genéricos (`AppReunion`,
   `OtraApp`). Las capturas, tampoco: ni en un campo de texto. **Solo** se admite el nombre ajeno
   cuando sin él no se puede decir qué hace la aplicación: la plataforma en la que corre (Windows,
   Android), el servicio con el que se conecta de verdad (la nube del usuario, su cuenta para
   vincular) y los créditos de licencia (`THIRD-PARTY-NOTICES.md`). Si un texto ya publicado incumple
   esto, se corrige en la versión siguiente.
   *(Decisión de Josep del 2026-11-05, al ver un nombre comercial de ejemplo en sOC ScreenShare.)*

## 2. Estructura del repositorio

```
sOCProjects/
├── Mobile/    aplicaciones Android (.NET MAUI) + Shared/ + GooglePlayConsole/ + PlayConsole-Videos/
│           (Task Manager añade además un cliente de escritorio WPF en la misma carpeta)
├── Games/     videojuegos (Godot)
├── Tools/     utilidades internas y de escritorio
├── Web/       sitios y contenido web
└── testing/   material de pruebas y capturas de todas las apps
```

- **`Mobile/Shared/`** es la fuente única de la firma (`signing.props`, `socratic.keystore`) y del
  código compartido (`AuthorNotes.cs`, `ModernDialog.cs`). Se referencia con rutas relativas
  `..\Shared\...`, así que **mover una app fuera de `Mobile/` rompe la compilación**.
- Los ficheros de gobernanza viven en la raíz de la carpeta de trabajo (`sOCProjects/`), que **no**
  es un repositorio: `TAREAS-PENDIENTES.md`, `Tareas-pendientes-josep.md`,
  `Tareas-completadas.md`, `WISHLIST.md`.

## 3. Control de versiones

1. **Commitear a menudo.** Cada sesión de trabajo termina con commit. *(El 2026-08-01 se perdieron
   10 h de trabajo por tener los cambios sin commitear cuando falló una operación de ficheros.)*
2. Un repositorio por proyecto. La constitución entra como **submódulo**, no como copia.
3. Nunca se commitean secretos: keystores, contraseñas, ficheros de service account. Van en
   `.gitignore` y se pasan por CLI o por fichero local.
4. Mensajes de commit en español, en imperativo, describiendo el **qué** y el **por qué**.
5. **Claude (ni ningún otro asistente) no aparece como autor ni como colaborador.** Los commits
   van firmados solo por Josep: ningún `Co-Authored-By: Claude …`, ningún `Generated with Claude
   Code` en descripciones de PR, ningún autor de commit que no sea una persona. El código es del
   proyecto, y quien responde de él es quien lo publica. *(El 2026-09-12 se reescribió el historial
   de todos los repositorios para quitar esos avales, y GitHub dejó de listar a Claude como
   contribuidor.)* Vale también para la documentación: nada de «hecho con Claude» en READMEs ni en
   fichas de tienda.

## 4. Secretos

- Contraseñas y claves **nunca** en el repositorio ni en documentación.
- El keystore común es `Mobile/Shared/socratic.keystore` (alias `smsforwarder`). La contraseña se
  pasa por CLI al compilar.
- El service account de la Play Developer API es
  `Mobile/Hiker/Hiker/hiker-433118-98861f2881fa.json`.

## 5. Datos y bases de datos

Aplica a **toda** aplicación que guarde datos del usuario en un servidor o en una base de datos
remota, es decir a las que caen en el principio 4: si algo tiene que salir del dispositivo, sale
ilegible.

1. **El texto del usuario viaja cifrado.** Todo campo de **texto libre** que salga del dispositivo
   hacia un servidor —títulos, notas, etiquetas, nombres, apodos, direcciones, perfil— se cifra en
   el cliente antes de subir y se descifra al bajar. **La base local se queda en claro**: es del
   usuario, está en su dispositivo, y es donde buscan, filtran y ordenan las pantallas.
2. **No se cifra lo que la base necesita entender**: fechas, booleanos, números, identificadores,
   los códigos por los que se busca y los hashes que hay que comparar. Son los que deciden qué se
   baja, quién gana en un conflicto y quién puede ver una fila. Cifrarlos no deja la aplicación más
   discreta: la deja rota.
3. **Con qué clave.** Lo de una persona, con su identificador de usuario. Lo de un grupo —sus datos,
   su nombre y los apodos de sus miembros—, con el identificador del grupo: es lo que permite que lo
   lean los demás miembros, y solo ellos.
4. **Marca de versión delante** (`enc1:`). Es lo que permite convivir con lo que ya se subió en
   claro y cambiar de algoritmo más adelante sin perder lo anterior.
5. **Ningún tope de longitud en el servidor** sobre una columna cifrada. El cifrado alarga el texto
   (cabecera más un tercio por el base64) y un solo valor largo hace que se rechace el lote entero.
6. **El servidor no escribe texto del usuario.** Si un disparador o una función lo rellena, hay que
   quitarle esa parte: reescribiría en claro lo que el cliente acababa de cifrar.
7. **Al cifrar por primera vez, migrar lo que ya estaba subido**: una reescritura única de todo lo
   del usuario, apuntada para no repetirla, y sin tocar la marca de modificación, para que los demás
   dispositivos no vean un cambio que no existe.
8. **Decir hasta dónde llega**, escrito donde se implementa: una clave derivada de un dato que el
   servidor también conoce protege de quien vea la tabla, no de quien tenga la tabla y ese dato.
9. **Sincronizar no puede fallar en silencio.** El rechazo del servidor se guarda donde se pueda
   leer en una versión publicada; una traza de depuración no la lee nadie. *(El 2026-09-01 la cola
   de subida estuvo horas encallada por un CHECK de longitud sin que nada lo dijera.)*

El detalle y el cómo, en la sección 9 del submódulo de gobernanza.

## 6. Interfaz de usuario

1. **Botones con iconos, no con palabras.** Un icono reconocible por acción; el texto acompaña solo
   cuando el icono es ambiguo. Vale para móvil, escritorio, juegos y web.
2. **Los iconos son siempre planos.** Dibujo de línea en SVG, lienzo 24×24, `fill="none"`, trazo
   1.8 con puntas y uniones redondeadas, un solo color: el índigo de la paleta (`#3525CD`), blanco
   (`_w`) sobre fondos rellenos y el rojo de peligro (`_danger`) para borrar. **Nunca emoji**, ni
   iconos de color, ni degradados, ni sombras: los emoji cambian de dibujo según el teléfono, se
   cortan con la letra grande y no siguen el tema. Se guardan en `Resources/Images/ic_<nombre>.svg`
   (referencia: `Mobile/TaskManager`) y **cada acción usa el mismo icono en toda la aplicación**.
   Las banderas del selector de idioma son el único dibujo con color, también plano: **los botones
   de idioma llevan el icono de su bandera** (`ic_flag_es.svg`, `ic_flag_us.svg`, `ic_flag_gb.svg`…,
   rectángulo 24×16 con los colores de la bandera) al lado del nombre del idioma. Nunca las letras
   del país («ES», «US») ni el emoji de bandera, que Windows no dibuja y enseña como esas dos letras.
   *(Decisión de Josep del 2026-09-24.)*
   *(Decisión de Josep del 2026-09-23.)*
3. **Sistema de diseño unificado**: paleta índigo, tipografía del sistema, esquinas redondeadas,
   diálogos propios (`ModernDialog`) en vez de los del sistema.
4. **Modo claro y oscuro** en todo lo que tenga interfaz.
5. **Accesibilidad**: contraste suficiente, áreas táctiles de 48 dp mínimo, textos escalables. Con
   la letra del sistema en grande no se puede cortar ningún texto ni ningún icono: se prueba en un
   dispositivo real con la escala de letra que tenga puesta el usuario.
6. **Toda casilla de contraseña lleva el botón del ojo para verla.** Contraseñas de conexión, de
   cuenta, frases de cifrado, códigos: siempre con el ojo dentro de la casilla, que alterna entre
   puntos y texto. En WPF el `PasswordBox` no sabe destapar, así que se usa un control propio con un
   `PasswordBox` y un `TextBox` superpuestos (`RevealPasswordBox` en RCManager, referencia); en
   MAUI, `IsPassword` alternado con un botón. *(Decisión de Josep del 2026-09-16.)*
7. **Toda aplicación enseña sus novedades.** Tiene una pantalla (o diálogo) de **Novedades** con lo
   que cambió en las **cinco últimas versiones**, de la más nueva a la más antigua, sacado del
   CHANGELOG y escrito para el usuario (qué nota él, no cómo está hecho), en los cinco idiomas (§7). **Sale
   sola la primera vez que se abre la aplicación tras instalar una versión nueva**: se guarda la
   última versión vista y, si la instalada es distinta, se muestra y se actualiza; al cerrarla no
   vuelve a salir hasta la siguiente versión. Además se puede abrir cuando se quiera desde el menú o
   desde «Acerca de». *(Decisión de Josep del 2026-09-24.)*
8. **Nunca se pierde lo escrito sin avisar.** Lo que el usuario escribe o pega en una casilla **se
   aplica al salir de ella y al guardar**, no solo al pulsar Intro. Si no es válido, se avisa y no se
   guarda; nunca se descarta en silencio. *(En sOC Credentials, el secreto de doble factor pegado se
   perdía al pulsar «Guardar», y el usuario creyó que la app no sabía leer su código.)*
9. **Los errores se dicen en el idioma del usuario, con la razón y qué hacer.** El usuario nunca ve
   un mensaje técnico ni en otro idioma (excepciones, nombres de parámetros, textos de librerías, un
   JSON del servidor): cada error previsible tiene su texto localizado. Un fallo que impide lo que
   el usuario pidió (conectar, sincronizar, entrar) sale en un **aviso**, no en una línea de estado
   que se pasa por alto, y dice en una frase **la razón** y **qué hacer**. Lo técnico va al registro.
   *(sOC Credentials enseñaba «Argon2 needs a password set»; un JSON de error de veinte líneas dejó
   inservible la ventana de RC Manager.)*
10. **Guía de configuración y opciones en todas las aplicaciones.** Toda aplicación tiene una
    **guía paso a paso** con lo que hay que configurar para sacarle partido: sus opciones principales
    y, si las necesita, los ajustes del sistema o de otras aplicaciones (permisos, servicio de
    autocompletar, rol por defecto, extensiones de navegador, arranque con el sistema…).
    - Cada paso explica qué hace, tiene un **botón que lo hace** o abre la pantalla donde se hace, y
      su **estado** (hecho, pendiente u opcional) se vuelve a comprobar solo, también al volver de
      otra pantalla.
    - **Sale sola una vez**, tras el primer uso, y después se abre cuando se quiera **desde el menú**.
    - Los botones de avanzar van **fijos abajo**: con la letra grande el texto se desplaza, pero
      «Siguiente» siempre se ve.
    Referencia: `Mobile/Credentials/Pages/TutorialPage.cs`.
11. **Desbloqueo de las aplicaciones con contraseña propia** (bóveda, cuenta local…):
    - En Windows, **sin Windows Hello**: se abre con su contraseña o con **«Confiar en este usuario y
      dispositivo»**.
    - Esa confianza es **por usuario y dispositivo**, y así se dice en la interfaz: la clave queda
      protegida por la cuenta del sistema, y otro usuario del mismo equipo, u otro dispositivo,
      sigue necesitando la contraseña. Al activarla se pide confirmación.
    - En Windows, la ventana que pide la contraseña sale **pequeña y abajo a la derecha** del
      escritorio; al abrirse vuelve a su tamaño y a su sitio.
    Referencia: sOC Credentials 2026.09.24.01-02.
12. **Gestor global de excepciones en todas las aplicaciones.** Un error que no se esperaba **nunca
    cierra la aplicación**: se apunta en el registro (con la traza completa) y se avisa al usuario
    en su idioma (regla 9), y la aplicación sigue abierta. Se engancha **al arrancar, antes de
    abrir ninguna ventana**, en todos los puntos por donde se escapa un error:
    - **WPF**: `Application.DispatcherUnhandledException` (con `Handled = true`),
      `TaskScheduler.UnobservedTaskException` (con `SetObserved()`) y
      `AppDomain.CurrentDomain.UnhandledException` (este no se puede frenar: solo se registra).
    - **.NET MAUI**: `AppDomain.CurrentDomain.UnhandledException` y
      `TaskScheduler.UnobservedTaskException` en todas las plataformas; en Android además
      `AndroidEnvironment.UnhandledExceptionRaiser` (con `Handled = true`), y en Windows
      `Microsoft.UI.Xaml.Application.UnhandledException` (con `Handled = true`).
    - **.NET para Android sin MAUI**: `AndroidEnvironment.UnhandledExceptionRaiser` y los dos de .NET.
    - Los `async void` (manejadores de eventos) son el agujero típico: el gestor global es la red,
      pero lo que se sepa que puede fallar se captura en su sitio.
    *(sOC Phone Mirror, 2026-09-25: la Microsoft Store la rechazó porque «se cierra tras arrancar» y
    no tenía ningún gestor; un fallo al arrancar adb dentro del paquete la tumbaba sin dejar rastro.)*
13. **Nombres de productos ajenos en los textos de las apps** (Josep, 2026-09-29). Se pueden
    nombrar los de **Microsoft y Google** y, además, **WhatsApp, Xiaomi, Redmi, POCO, Chrome, Edge,
    Firefox y Brave**. El resto de productos y empresas no se nombran: se describen por lo que son
    («otros gestores de contraseñas», «otros instaladores habituales», «el servicio de
    almacenamiento»…). Quedan las atribuciones que exige una licencia (p. ej. la de Wikipedia /
    Wikidata en Music Player). En la web la regla es más estricta: solo Microsoft y Google
    ([Web §4](CONSTITUCION-WEB.md)).
14. **Menús contextuales y de bandeja: el de sOC ScreenShare** (Josep, 2026-10-16). Todo menú que
    se abre con el botón derecho, desde el icono junto al reloj o desde un botón «▾» es el mismo en
    todas las aplicaciones de escritorio, y nunca el menú gris del sistema:
    - **Contenedor**: tarjeta con el fondo de las tarjetas (`CardBackground`), borde de 1 px del
      color de separador (`Separator`), **esquinas de 10 px**, relleno de 4 px, ancho mínimo de
      240 px (220 en los submenús) y **sin sombra**. Texto de 13 px en el color principal del texto.
    - **Elemento**: alto mínimo de 32 px, relleno 8·7·10·7, esquinas de 6 px. Tres columnas: el
      **icono** (glifo plano de Segoe Fluent Icons, con Segoe MDL2 Assets de reserva, de 14 px, en
      el color de acento; en rojo `Danger` si la acción es destructiva o de grabar) en una columna
      fija de 26 px, el **texto** y, si tiene submenú, la flecha `›` (glifo E76C, 10 px). Todo
      elemento lleva icono (§6.1). El atajo de teclado, si lo hay, va tras el texto separado por dos
      espacios.
    - **Al pasar el ratón** o con el teclado, el fondo del elemento pasa al de selección
      (`SelectionSurface`); **desactivado**, al 45 % de opacidad.
    - **Separador**: línea de 1 px del color de separador con márgenes de 8·4.
    - **Submenú**: se abre a la derecha, a 2 px, con el mismo contenedor y un fundido.
    - **Claro y oscuro** (§6.4): los colores salen de los recursos del tema, nunca fijos. Teclado:
      las flechas recorren los elementos en ciclo.
    - En el **icono de la bandeja**: clic izquierdo abre la ventana y clic derecho el menú, junto
      al puntero; al abrirse, el menú pasa a primer plano para que se cierre al pulsar fuera.

    Implementación de referencia (WPF): `Tools/ScreenShare/src/ScreenShare.App/App.xaml` (estilos
    `TrayMenu`, `TrayItem` y `TraySeparator`) y `Services/TrayIcon.cs` (`TrayIcon.Item(texto, glifo,
    acción, enabled, danger)` y `TrayIcon.Separator()`). En **WinForms**, un `ToolStripRenderer`
    propio que dibuje lo mismo; en **MAUI para Windows**, la bandeja abre un menú WinUI
    (`MenuFlyout`) con estos colores y medidas en lugar del menú Win32. Las aplicaciones Android
    no tienen menús contextuales: sus acciones van en botones con icono (§6.1).
15. **«Acerca de» es igual en todas las aplicaciones: el de File Manager** (Josep, 2027-01-01). Mismo
    orden, colores, tamaños y espaciados; solo cambian el icono, el nombre, la descripción, la versión y
    los idiomas. Tarjetas redondeadas, en este orden:
    1. **Principal**: icono en su cuadrado redondeado índigo, nombre en índigo, «Versión AAAA.MM.DD.NN»,
       descripción corta y «Socratic», todo centrado.
    2. **Contacto** (sobre): botón con borde índigo y el correo; debajo, «Toca para enviar un correo
       electrónico».
    3. **Idioma** (globo): un botón por idioma con su bandera plana y su nombre; el elegido, relleno de
       índigo; debajo, «Selecciona tu idioma preferido».
    4. **Privacidad** (candado, título en verde): el texto común. Si la aplicación saca algún dato del
       dispositivo por su función, aquí dice qué sale y por qué.
    5. **Licencia** (documento): la frase de la licencia MIT y «MIT License · Copyright © <año> Socratic».
    6. **Aviso legal** (balanza, título en rojo): los dos párrafos comunes y la franja roja «Uso bajo tu
       propio riesgo».
    7. Botón «← Volver», índigo y a todo el ancho.

    Los avisos que una aplicación necesita (no da consejo médico, no garantiza el auxilio…) van como un
    párrafo más dentro de Privacidad o de Aviso legal, sin tarjetas nuevas. La que no lo cumpla se corrige
    la próxima vez que se toque. Referencias: `Mobile/FileManager/Pages/AboutPage.xaml` y, para la suite de
    personas mayores, `Mobile/Shared/Senior/AboutPage.cs`.
16. **Toda aplicación detecta si hay versión nueva** y se actualiza o guía la actualización (Josep,
    2027-01-02), en Android y en Windows. Amplía la sección 15 de [constitucion.md](constitucion.md):
    - **Cada copia se actualiza por donde se instaló.** La de Google Play o Microsoft Store avisa y abre
      su ficha; la de GitHub u OneDrive mira la última release pública del repositorio, enseña las
      novedades y, con el sí de la persona, descarga e instala. La instalación la confirma siempre ella.
    - **El paquete de Google Play no lleva código para descargar ni instalar APK, ni el permiso
      `REQUEST_INSTALL_PACKAGES`**: Google prohíbe actualizarse por otra vía ([Mobile §5](CONSTITUCION-MOBILE.md)).
    - Se comprueba al abrir y, como mucho, **una vez al día**. La petición no lleva ningún dato del
      usuario ni del dispositivo.
    - El aviso no estorba y se puede posponer: no vuelve hasta la versión siguiente o pasados **siete
      días**.
    - Sin red, o si la comprobación falla, la aplicación sigue igual y **no enseña ningún error**.

## 7. Idiomas

- **Cinco idiomas obligatorios en toda aplicación** *(Josep, 2027-01-01)*:

  | Idioma | Código | Carpeta de recursos en Android |
  |---|---|---|
  | Español | `es` (tienda `es-ES`) | `values-es` |
  | Inglés | `en` (tienda `en-US`) | `values` |
  | Francés | `fr` (tienda `fr-FR`) | `values-fr` |
  | Italiano | `it` (tienda `it-IT`) | `values-it` |
  | Portugués de Brasil | `pt-BR` | `values-pt` |

- **Qué va en los cinco**: toda la interfaz (también notificaciones, menús de la bandeja, widgets,
  errores, guía, novedades y aviso legal) y las **fichas y notas de versión de las tiendas**. El
  `PRIVACY.md`, la web y la documentación siguen, como mínimo, en español e inglés.
- **Detección**: en el primer arranque se usa el idioma del sistema si es uno de los cinco (cualquier
  `pt` lleva a `pt-BR`); si no, inglés. En Ajustes, el selector ofrece los cinco, cada uno con su
  bandera y su nombre en su propio idioma.
- **Un solo registro por idioma**: trato de «tú» en español, *tu* en italiano, *vous* en francés y
  *você* en portugués. Los nombres de las aplicaciones no se traducen.
- **Las pruebas lo vigilan**: las cinco tablas tienen las mismas claves, ningún texto vacío y los
  mismos huecos (`{0}`, `%s`); y se mira que los textos largos no se corten.
- Una aplicación que ya existía se pone al día en su siguiente versión; una nueva nace con los cinco.
- Ningún texto va incrustado en el código: todo pasa por el servicio de localización.
- Otros idiomas se proponen en [WISHLIST.md](WISHLIST.md) antes de comprometerse.

## 8. Calidad y entrega

Una tarea está **terminada** cuando:

- [ ] Compila sin warnings nuevos.
- [ ] **El banco de pruebas automatizadas pasa entero** (`dotnet test`), el cambio trae sus pruebas
      y la cobertura no baja; el README tiene al día pruebas, cobertura y tiempo (§8.6).
- [ ] Se ha probado en dispositivo real, no solo en emulador.
- [ ] Si la aplicación sincroniza, se ha probado **en dos dispositivos con la misma cuenta**: en uno
      solo no se ve nada de lo que puede fallar.
- [ ] Los textos están en los cinco idiomas (§7).
- [ ] **Si es una funcionalidad nueva, llega con sus pruebas**: las de lógica en el banco de la app
      (§8.6) y las **E2E** en sus pruebas de interfaz (§8.7), en la misma versión. *(Josep, 2026-10-06.)*
- [ ] Está commiteada.
- [ ] La documentación afectada está actualizada.
- [ ] **En cada cambio se mira si hay que actualizar la web**, sea grande o pequeño: una opción
      nueva o renombrada, un permiso, una pantalla, el estado en una tienda o una versión nueva
      pueden dejar mal la página de la aplicación o su **guía de soporte** en
      socraticweb0.wordpress.com. Si hace falta, se cambia su ficha en `Web/socraticweb/contenido/apps/`
      y se publica con `build.py --publicar` en el mismo ciclo, igual que la ficha de la tienda
      ([Web §3-4](CONSTITUCION-WEB.md)). Si no hace falta, se ha mirado igualmente.
- [ ] **Toda aplicación está en la web**, salvo que su repositorio sea privado o que esté a medias
      (no se puede descargar ni usar). Una aplicación nueva entra en cuanto deja de estarlo.
- [ ] **La versión está publicada como release en GitHub**, con sus paquetes adjuntos (APK en
      Android; EXE autocontenido y MSIX en Windows) y las notas de la primera sección del
      CHANGELOG. Etiqueta `v` + versión del csproj (`v2026.09.13.2`). Se hace con
      `Mobile/Shared/release-github.py <etiqueta> <ficheros…>`, que usa la credencial de GitHub que
      ya tiene git. La copia en OneDrive es para Josep; la release es lo que queda de cada versión y
      lo que se puede enlazar. *(Regla del 2026-09-13.)*
- [ ] **Toda aplicación Windows tiene su carpeta en OneDrive**, `C:\ID\OneDrive\<App>`, y en cada
      versión se dejan ahí el **EXE** autocontenido, el **MSIX** (con la versión en el nombre, y solo
      el último) y los **assets** que el EXE necesite al lado (por ejemplo `Assets\` con adb y
      scrcpy-server en Phone Mirror), más un `LEEME.txt` que diga qué es cada cosa. Lo que hay en
      esa carpeta tiene que arrancar tal cual, sin copiar nada más. *(Regla del 2026-09-18.)*

### 8.1 Dónde se consigue cada aplicación

El README de cada repositorio lleva, al principio, una sección **«Dónde conseguirla»** con los
enlaces a sus tiendas y a las releases de GitHub:

- Android: `https://play.google.com/store/apps/details?id=<paquete>` (aunque siga en prueba
  cerrada: el enlace es el mismo cuando pase a producción).
- Windows: el enlace de producto de Microsoft Store (`https://apps.microsoft.com/detail/<id>`)
  en cuanto Partner Center lo dé; hasta entonces, la búsqueda por el nombre reservado.
- Siempre: `https://github.com/donki/<repo>/releases`.

Cuando una aplicación se publica en una tienda nueva, el README se actualiza en el mismo commit.

### 8.2 Fichas de tienda en los cinco idiomas (Microsoft Store y extensiones)

Toda aplicación que va a la **Microsoft Store**, y toda **extensión de navegador** que va a una tienda
(**Edge Add-ons**, **Chrome Web Store**, **Firefox Add-ons**), tiene sus fichas en `.md` dentro del
repo, **una por cada idioma de §7** (`ficha-es-ES.md`, `ficha-en-US.md`, `ficha-fr-FR.md`,
`ficha-it-IT.md` y `ficha-pt-BR.md`), listas para pegar campo a campo. Abajo se nombran las dos
primeras; las otras tres siguen el mismo patrón:

- Microsoft Store: `store/microsoft/ficha-es-ES.md` y `ficha-en-US.md` (nombre, descripción,
  características, notas de la versión, palabras clave, imágenes).
- Edge Add-ons: `store/edge/ficha-es-ES.md` y `ficha-en-US.md` (descripción, términos de búsqueda,
  propiedades, imágenes), más `store/edge/privacidad.md` con el propósito único, la justificación de
  cada permiso, el código remoto y el uso de datos.
- Chrome Web Store: `store/chrome/ficha-es-ES.md` y `ficha-en-US.md`. Como pide lo mismo que Edge,
  **remite a los textos y las imágenes de Edge** en vez de copiarlos: un solo sitio que mantener.
- Firefox Add-ons: `store/firefox/ficha-es-ES.md` (con lo común: categorías, licencia, notas para
  revisores) y `ficha-en-US.md` (solo lo que se traduce).

Las **imágenes** de la extensión (capturas 1280×800 y mosaicos 440×280 y 1400×560) van por idioma en
`store/edge/imagenes/es-ES/` y `en-US/`, hechas con el código real de la extensión y datos
inventados sobre un sitio de ejemplo (nunca datos reales ni marcas ajenas).

Todas las versiones dicen lo mismo, y se actualizan en el mismo commit que el cambio que las deja
viejas: una función que desaparece (Windows Hello en sOC Credentials, 2026-09-24) sale también de
las fichas. Los límites de cada tienda se respetan en el propio paquete (la descripción corta de la
extensión, 132 caracteres como máximo; el zip de las tiendas, sin el campo `key`). Referencia:
`Mobile/Credentials/store/`. *(Decisión de Josep del 2026-09-24.)*

### 8.3 Aplicaciones de escritorio: instancia única y entrega

- **Instancia única: manda la versión nueva.** Una aplicación de escritorio con instancia única que
  al arrancar encuentra otra **de una versión anterior** la cierra y sigue ella; no le pasa el
  turno. Con otra de la misma versión, le pide que se enseñe y **espera su acuse**; si no llega en
  unos segundos (un proceso colgado o sin ventana), arranca igual. Y si dos arrancan a la vez (la
  abre el usuario y la levanta el navegador en el mismo segundo), una espera a la otra: nunca
  quedan dos. *(En sOC Credentials, tras cada entrega el navegador relanzaba la versión vieja en
  segundo plano y abrir la nueva le pasaba el turno a la vieja: tres veces en un día.)*
- **La entrega vuelve a dejar la aplicación abierta.** Si el script de entrega cierra la aplicación
  para sustituirla, al acabar la vuelve a abrir con la versión nueva y comprueba que la que corre
  es la nueva.

### 8.4 Pruebas en el equipo del desarrollador

Cuando se prueba en el mismo equipo donde el desarrollador **usa la aplicación de verdad**:

- La aplicación tiene un **modo de pruebas aislado**, solo en Debug y activado con una variable de
  entorno (p. ej. `SOC_SANDBOX`), con sus propios datos y ajustes. Es una herramienta de
  desarrollo, **no una función para el uso normal**: nunca llega a Release.
- En ese modo no se registra en nada compartido con la instalación real: ni instancia única, ni
  puentes con navegadores, ni ganchos del sistema (autocompletar, bandeja, arranque con Windows).
- Una prueba que pulsa o teclea en la aplicación **no puede llegar a servidores, cuentas ni datos
  reales**: se usan servidores de prueba locales, bóvedas de prueba y paquetes aparte (`.test` en
  Android). Antes de cada clic se comprueba qué ventana está en primer plano, las capturas se hacen
  sin robar el foco (`PrintWindow`), y no se teclea en una ventana de la aplicación mientras la real
  está abierta.
- **Los mensajes de WhatsApp no se envían nunca de forma automática**: ni en pruebas (de lógica, de
  interfaz, por adb en un móvil o emulador) ni fuera de ellas. Compartir o enviar algo por WhatsApp
  se prueba **a mano**: la prueba automática llega, como mucho, hasta la hoja de compartir del
  sistema (o hasta el diálogo de confirmar el envío) y ahí se para, sin elegir WhatsApp ni pulsar
  «Enviar». Vale igual para SMS y correo. Las pruebas de lógica pueden recorrer un envío contra un
  doble en memoria que solo apunta lo que habría salido, nunca contra Twilio, la API de WhatsApp ni un
  servidor de correo. *(Regla de Josep, 2026-10-15.)*

*(La instancia de pruebas de sOC Credentials chocaba con la real y habría registrado su puente en
los navegadores del desarrollador; al teclear en ella, el autocompletar de la real la rellenó con la
contraseña maestra. Un clic perdido en RC Manager abrió una sesión RDP real contra servidores de
trabajo.)*

### 8.5 Política de privacidad en el repositorio

Cada repositorio de una aplicación publicada tiene **`PRIVACY.md` en castellano e inglés**. Es la URL
que se pone en las tiendas mientras no exista la página del catálogo, y dice lo mismo que las
fichas: qué datos se recogen (normalmente ninguno), dónde se guardan y con quién se comparten.
Referencia: `Mobile/Credentials/PRIVACY.md`.

### 8.6 Banco de pruebas automatizadas

*(Josep, 2026-09-29.)* Toda aplicación tiene un **banco de pruebas automatizadas** que se ejecuta
entero con un solo `dotnet test` (proyecto `<App>.Tests`, xUnit, en la solución de la app).

- **Qué se prueba**: la lógica (servicios, modelos, cálculos, formatos, parsers, importadores,
  cifrado, reglas de negocio, que las cinco traducciones tengan las mismas claves…). La interfaz no
  se prueba aquí; para que la lógica se pueda probar, se saca de las páginas a clases propias.
- **Pruebas de verdad**: comprueban resultados, casos límite y errores; nada de pruebas que solo
  suben el número. Una prueba que encuentra un fallo real se queda, y el fallo se arregla.
- **Sin efectos fuera**: ni datos reales del usuario, ni red externa, ni servidores o dispositivos
  reales por defecto. Las pruebas de integración van detrás de una variable de entorno.
- **Se miden y se publican tres cifras**, con la misma herramienta en todas las apps (coverlet +
  ReportGenerator, `--collect:"XPlat Code Coverage"`), en el `README.md` de cada repositorio
  (apartado «Pruebas», con fecha y cómo lanzarlas):
  1. **número de pruebas** (y cuántas pasan);
  2. **cobertura de líneas**: la del código instrumentado y la de **toda la aplicación** (líneas
     ejecutables cubiertas ÷ líneas ejecutables de la app), que es la cifra honesta. *(Josep,
     2026-11-25.)* **Solo cuenta el código ejecutable**: las sentencias que coverlet marca como
     puntos de secuencia. Quedan fuera la definición de la interfaz (XAML y código generado de él),
     las interfaces, las declaraciones de tipos y miembros sin cuerpo, llaves, `using`, atributos,
     comentarios, generados (`obj/`, `*.g.cs`, `*.Designer.cs`) y recursos. Lo que no se compila en las
     pruebas (código de otra plataforma o del dispositivo) sí cuenta en el total, con sus líneas
     ejecutables estimadas con esas mismas reglas;
  3. **tiempo que tarda el banco** en ejecutarse entero (lo que informa `dotnet test`).
- **Mínimo: el 90 % de toda la aplicación** *(Josep, 2026-10-01)*. La cifra que cuenta es la
  cobertura de líneas **sobre toda la app** (no solo la del código instrumentado), y tiene que llegar
  al **90 %** como mínimo; la meta sigue siendo el 100 %. Cuentan las pruebas de lógica (§8.6) y, si
  se miden con cobertura, las de interfaz (§8.7). Para llegar, la lógica se saca de las pantallas a
  clases que se puedan probar, y las pantallas que quedan se cubren con pruebas de interfaz.
- **Mientras una app no llega al 90 %**, cada versión que toca su código **sube su cobertura** (nunca
  la baja; si baja, se explica en el CHANGELOG), y su fichero de tareas lleva el plan para llegar
  (qué falta por probar y cómo). Una app nueva nace ya con el 90 %. Cada cambio que toca lógica llega
  con sus pruebas.
- **Funcionalidad nueva, pruebas nuevas** *(Josep, 2026-10-06)*: cada funcionalidad que se añade
  entra **con su código de prueba en el banco del proyecto**, en el mismo commit o versión: pruebas
  de lógica aquí y, además, al menos una prueba **E2E** (de extremo a extremo, por la interfaz, §8.7)
  que la recorra como lo haría el usuario. Lo que de verdad no se pueda automatizar (un sensor, un
  gesto que adb no simula, un permiso del sistema) se dice en el CHANGELOG y pasa a la prueba a mano
  del fichero de pendientes.
- **Se ejecuta en cada entrega**: el banco en verde es condición para dar una versión por buena
  (sección 8), y las cifras del README se actualizan cuando cambian.
- **También en la web** *(Josep, 2026-09-30)*: las cifras del README (pruebas, coberturas y tiempo del
  banco) y el **tiempo de desarrollo con LLM** (horas aproximadas) se publican en la ficha de la app en
  la web y en su tarjeta del catálogo (`contenido/calidad.json` del repo de la web), y se actualizan
  en el mismo ciclo que el README.

### 8.7 Pruebas de interfaz automatizadas

*(Josep, 2026-09-30; piloto con Task Manager en Android y RC Manager en Windows: 6 de 6 en tres
tandas seguidas.)* Cada app con interfaz tiene un proyecto **`<App>.UITests`**, separado de las
pruebas de lógica (§8.6).

- **Herramientas**: en Android, **Appium** con el driver UiAutomator2 (Appium en `D:\dev\appium`,
  drivers en `APPIUM_HOME=D:\dev\appium-home`; pruebas en C# con `Appium.WebDriver`); en Windows,
  **FlaUI** (UIA3). Licencias Apache 2.0 y MIT.
- **Tanda mínima**: la app arranca y llega a su pantalla principal; cada entrada del menú abre su
  pantalla; el botón de atrás según Mobile §7; cambio a cada uno de los cinco idiomas; alta y borrado de un
  elemento de prueba; en Android, la letra al 145 % sin textos que se salgan o se recorten (lo que
  la prueba no puede ver, como una elipsis dentro de su fila, se sigue mirando a ojo).
- **Identificadores**: lo que se pulsa lleva `AutomationId` (en WPF, `x:Name` o
  `AutomationProperties.AutomationId`); las pruebas nunca buscan por el texto, que cambia con el idioma.
- **Nunca datos ni cuentas reales**: en Android, solo en emulador o dispositivo de pruebas, con los
  datos de la app borrados y entrando sin cuenta; en escritorio, con el modo aislado solo de Debug
  (`SOC_SANDBOX`) que lleva los datos a una carpeta temporal y corta red, nube, arranque con Windows y
  cualquier conexión real (§8.4).
- Cada paso guarda una **captura** en `artifacts/` (fuera de git) y la tanda deja el dispositivo como
  estaba (letra a 1.0). Se documenta en `<App>.UITests/README.md`.
- **Cada funcionalidad nueva suma su prueba E2E** a esta tanda (ver §8.6), además de la tanda mínima.
- **Cuándo**: antes de cada versión que toque la interfaz, tomando el cerrojo del emulador. Son lentas
  en Android (≈ 2 min por app) y rápidas en Windows (≈ 10 s).
- **Cifras**: número de pruebas de interfaz y tiempo de la tanda, en el README y en la ficha de la app
  en la web, aparte de las de §8.6 (no suman a la cobertura de código).

## 9. Cómo se registran las tareas

Las tareas viven en la carpeta `sOCProjects`, fuera de los repositorios:

| Fichero | Qué va ahí |
|---|---|
| `TAREAS.md` | Índice: qué ficheros hay y de qué va cada uno. |
| `NN-TAREAS-<App>.md` | Lo pendiente que hace Claude, de esa aplicación (o de todo el catálogo). |
| `NN-PENDIENTE-<App>.md` | Lo que exige intervención humana (consolas web, móvil, cuentas, pruebas). |
| `WISHLIST.md` | Ideas sin compromiso ni fecha. |

- `NN` ordena por esfuerzo o tiempo: `01` es lo más corto. Dentro de cada fichero, igual.
- **Lo hecho se borra, no se tacha** *(regla del 2026-09-26)*: al terminar una tarea se quita del
  fichero, y **si un fichero se queda sin nada pendiente, se borra el fichero** (y su enlace del
  índice). La historia de lo hecho está en el CHANGELOG y en el git de cada aplicación, no aquí.
- Lo que Josep dice que ha hecho se borra igual, en el momento.
- Todos llevan **fecha de última actualización** en la cabecera.

## 10. Lo que es de una sola aplicación, en su propia constitución

*(Josep, 2027-01-01.)* Estos documentos solo llevan reglas **comunes**. Lo que obliga a una sola
aplicación (su servidor, sus datos, sus permisos, su firma, sus excepciones) va en el fichero
**`CONSTITUCION.md` de la raíz de su repositorio**, al lado del submódulo `constitution/`.

- La de la aplicación **amplía** la común. Solo la contradice donde lo dice expresamente, como
  excepción, con la fecha y el motivo.
- Una regla que empieza a valer para dos o más aplicaciones sube aquí y se quita de ellas.
- Aquí se puede citar una aplicación como **ejemplo** de por qué existe una regla o como
  **implementación de referencia**, pero no para regularla.
- Una aplicación sin nada propio no necesita el fichero.
