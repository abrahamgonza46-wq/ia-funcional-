# CINELAB AI

Repositorio público del proyecto personal CINELAB AI.

## Estado

- Proyecto Android y servidor local publicados en este repositorio.
- La fuente comprimida está almacenada en fragmentos en `source_parts/`; el flujo de GitHub Actions los reconstruye y comprueba su SHA-256 antes de compilar.
- **APK de depuración compilada correctamente** el 19 de diciembre de 2026.

## Descargar la APK

Abre [la ejecución de compilación](https://github.com/abrahamgonza46-wq/ia-funcional-/actions/runs/50493901616) y descarga el artefacto `CINELAB-AI-debug-APK`. Dentro del ZIP está `app-debug.apk`. GitHub conserva el artefacto durante 14 días.

## Qué necesita para generar vídeos

La APK es la aplicación Android cliente. El asistente conversacional y el motor de vídeo se ejecutan en un ordenador del propietario:
- Ollama con el modelo local configurado.
- ComfyUI y los modelos Wan 2.2 compatibles.
- El móvil y el ordenador deben estar conectados a la misma red Wi-Fi y la app debe configurarse con la IP del ordenador y el token privado del servidor.

La APK no contiene los modelos de IA ni genera vídeo de forma autónoma en el teléfono. El rendimiento y la cantidad de vídeos diarios dependen del hardware, la duración y la resolución.

## Privacidad

Este repositorio es **público**: cualquiera puede ver el código. No subas tokens, contraseñas, bases de datos, conversaciones ni vídeos personales.
