# CINELAB AI

Repositorio público del proyecto personal CINELAB AI.

- **Código fuente completo:** [CINELAB_AI_Source.zip](./CINELAB_AI_Source.zip)
- **Android:** aplicación WebView que contiene la interfaz de CINELAB.
- **Asistente conversacional:** backend local con Ollama.
- **Generación de vídeo:** integración local con ComfyUI y Wan 2.2; requiere los modelos y una GPU compatible.

## Descargar la APK

La compilación automática se inicia al subir cambios o manualmente desde **Actions → Build CINELAB Android APK → Run workflow**. Cuando termine correctamente, abre la ejecución y descarga el artefacto **CINELAB-AI-debug-APK**.

La APK generada es de depuración para pruebas e instalación personal; no es una versión firmada para Google Play.

## Importante

Este repositorio es público: cualquiera puede ver y descargar el código. No contiene el token privado, la base de datos ni los vídeos del usuario. La app Android no ejecuta los modelos pesados en el teléfono: se conecta al servidor local del ordenador. La generación real de vídeo depende de instalar Ollama, ComfyUI y los modelos compatibles en un equipo adecuado.
