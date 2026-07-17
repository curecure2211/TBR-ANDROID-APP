# TRB Android WebView v65

Esta es la forma correcta de generar la APK de TRB: compilarla con Android/Gradle, no armándola manualmente.

La app abre:

https://trb11.onrender.com

## Opción A: compilar en GitHub Actions

1. Crea un repositorio nuevo en GitHub, por ejemplo `trb-android-app`.
2. Sube **todo el contenido** de esta carpeta `android-trb-app` al repositorio.
3. En GitHub entra a la pestaña **Actions**.
4. Abre **Build TRB Android APK**.
5. Pulsa **Run workflow**.
6. Cuando termine, entra al resultado y descarga el artifact **TRB-Android-APK-v65**.
7. Dentro estará `app-debug.apk`. Puedes renombrarlo a `TRB-v65.apk` e instalarlo.

## Opción B: compilar en Android Studio

1. Abre Android Studio.
2. File → Open → selecciona esta carpeta `android-trb-app`.
3. Espera a que sincronice Gradle.
4. Build → Build Bundle(s) / APK(s) → Build APK(s).
5. Instala el APK generado.

## Compatibilidad

- Android 5.0 / API 21 en adelante.
- BlueStacks moderno.
- No existe compatibilidad real con absolutamente todos los Android antiguos porque TRB usa WebView moderna, mapas y JavaScript.

## Permisos incluidos

- Internet.
- Ubicación fina/aproximada para el botón de ubicación dentro del mapa.
