# Gastro Assistant: app móvil para el manejo del reflujo

App propia para personas con reflujo gastroesofágico (ERGE), publicada en [App Store](https://apps.apple.com/app/id6746050155) y Google Play. La he hecho yo entera: app, backend y publicación.

## Qué hace

El usuario completa un onboarding clínico: los cuestionarios validados GerdQ y RSI, sus pruebas diagnósticas y sus hábitos. Con eso, el backend le asigna un fenotipo de ERGE y un programa personalizado por ciclos. Después, la app le acompaña con seguimiento diario de hábitos, estadísticas, contenido educativo y gamificación (puntos, rachas, niveles y medallas).

## Lo más interesante técnicamente

- **Motor de decisión clínica.** Algoritmo de 21 escenarios que combina los dos cuestionarios, endoscopia, pH-metría y factores clínicos para asignar fenotipo y programa. Son reglas deterministas en Python, sin IA.
- **Ciclos de tratamiento.** Cada ciclo caduca y se renueva con un nuevo onboarding. Al cerrarse guarda una foto del estado y reinicia la gamificación. Hay comandos para simular ciclos en pruebas.
- **Migración de Expo a React Native CLI**, con Nueva Arquitectura y Hermes.
- **Publicación en las dos tiendas.** Ajustes para la guía 1.4.1 de Apple (referencias médicas visibles), actualización a Android 16 con pantalla completa obligatoria, y recuperación de contraseña con email y deep link a la pantalla correcta de la app.

## Stack

**App:** React Native (CLI) · TypeScript · React Navigation · Axios

**Backend:** Python · Django · Django REST Framework (~65 rutas) · PostgreSQL · Resend · pytest (~135 tests)

**Publicación:** Xcode · TestFlight · Gradle · Google Play
