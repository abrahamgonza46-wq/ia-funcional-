# CINELAB AI

Repositorio público del proyecto personal CINELAB AI.

## Descarga Android
La compilación corregida se publica como artefacto de GitHub Actions con el nombre `CINELAB-AI-APK-v2`. Descarga el ZIP de la ejecución más reciente y abre el archivo APK que contiene.

La versión 0.2.0 usa un identificador de instalación nuevo para evitar conflictos con APK anteriores que tengan otra firma, y admite Android 6.0 o posterior.

## Qué necesita para generar vídeos
La APK es la aplicación Android cliente. El asistente conversacional y el motor de vídeo se ejecutan en un ordenador:
- Ollama con el modelo local configurado.
- ComfyUI y modelos Wan 2.2 compatibles.
- El móvil y el ordenador deben estar conectados a la misma red Wi-Fi; configura en la app la IP del ordenador y el token privado del servidor.

La APK no contiene los modelos de IA ni genera vídeo de forma autónoma en el teléfono. El rendimiento y la cantidad de vídeos diarios dependen del hardware, la duración y la resolución.

## Privacidad
Este repositorio es **público**: cualquiera puede ver el código. No subas tokens, contraseñas, bases de datos, conversaciones ni vídeos personales.
