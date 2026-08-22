# POTENZIALE — progetto Android

Questo progetto contiene la versione web finale caricata nello ZIP dentro `app/src/main/assets/` e un contenitore Android WebView.

## Come generare l'APK
1. Apri la cartella `POTENZIALE_ANDROID_PROJECT` con Android Studio.
2. Attendi il Gradle Sync.
3. Vai su **Build → Build APK(s)**.
4. L'APK di debug viene creato nella cartella:
   `app/build/outputs/apk/debug/app-debug.apk`
5. Trasferisci l'APK sul telefono e toccalo per installarlo.

Per una versione pubblicabile sul Play Store serve una build **release firmata** con una chiave di firma personale.

Nota: il progetto è sorgente; il semplice ZIP non è ancora un APK.
