# Orb Physics Lab (Android)

WebView que carga `app/src/main/assets/index.html` (el laboratorio de fisicas).

## Opcion A: compilar en la nube (sin instalar nada)
1. Crea un repo en GitHub y sube todo el contenido de esta carpeta (rama `main`).
2. Ve a la pestana **Actions** > "Build APK" (se lanza solo al subir; o pulsa *Run workflow*).
3. Cuando termine, abre la ejecucion y descarga el artefacto **OrbPhysicsLab-debug-apk**. Dentro esta `app-debug.apk`.
4. Pasalo al movil e instalalo (permite "instalar apps desconocidas").

## Opcion B: Android Studio
Abre esta carpeta, espera el sync y usa Build > Build APK(s).

## Editar el juego
Cambia `app/src/main/assets/index.html` y vuelve a compilar.
