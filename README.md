# Avengers Dynamic UI — Android starter project

Primera versión: live wallpaper animado inspirado en interfaces de ciencia ficción y el reactor de energía de Tony Stark. No incluye imágenes ni logotipos oficiales de Marvel.

## Requisitos
- Android Studio (recomendado: versión estable reciente)
- JDK 17
- Android SDK Platform 35

## Abrir y ejecutar
1. Descomprime el ZIP.
2. Abre la carpeta `AvengersDynamicUI` desde Android Studio.
3. Espera a que Gradle sincronice el proyecto.
4. Conecta el Samsung Galaxy S24 Ultra por USB con depuración USB activada, o usa un emulador.
5. Pulsa **Run** para instalar la app.
6. Abre **Avengers Dynamic UI**, pulsa **ACTIVAR FONDO ANIMADO**, revisa la vista previa y selecciona dónde aplicarlo.

## Qué hace esta versión
- Fondo animado dibujado en tiempo real (reactor, anillos HUD y partículas).
- No requiere permisos especiales ni conexión a Internet.
- Se pausa cuando Android oculta el fondo para reducir consumo.

## Limitaciones de esta primera versión
Es un fondo animado, no reemplaza One UI ni cambia automáticamente todos los iconos, widgets o pantallas del sistema. Esas funciones requieren módulos adicionales o integración con un launcher.

## Compilar el APK desde el celular (sin Android Studio)
1. En el navegador del teléfono, entra a GitHub e inicia sesión.
2. Crea un repositorio nuevo y sube el contenido de esta carpeta (incluida `.github/workflows/build-apk.yml`).
3. Abre la pestaña **Actions** del repositorio y selecciona **Build Avengers Dynamic UI APK**.
4. Pulsa **Run workflow** si no se inició automáticamente al subir los archivos.
5. Cuando termine correctamente, abre la ejecución y descarga el artefacto **AvengersDynamicUI-debug**.
6. Descomprime el artefacto y abre `app-debug.apk` en el teléfono para instalarlo. Android podría pedirte permitir instalaciones desde esa fuente; actívalo solo para el navegador o gestor de archivos que estés usando y vuelve a instalar.

La compilación se realiza en los servidores de GitHub; el teléfono solo se usa para subir el proyecto y descargar el APK. No compartas tokens ni contraseñas.
