# Gastro Assistant - App de Salud Digestiva con Fenotipado Algorítmico

## 📌 Resumen

Aplicación móvil para el manejo personalizado del reflujo gastroesofágico (ERGE) mediante fenotipado algorítmico. La app clasifica a los usuarios en fenotipos específicos basándose en cuestionarios clínicos validados (GERD-Q, RSI) y factores de estilo de vida, proporcionando pautas personalizadas y tracking de hábitos con gamificación.

## 🎯 Objetivo

Sistema diseñado para mejorar el manejo del reflujo mediante:

✅ **Fenotipado Algorítmico**: Clasificación personalizada basada en cuestionarios clínicos  
✅ **Tracking Inteligente**: Seguimiento de los 5 hábitos más críticos por fenotipo  
✅ **Gamificación**: Sistema de recompensas para mejorar adherencia  
✅ **Educación Continua**: Contenido actualizado sobre ERGE  
✅ **Personalización**: Pautas específicas según fenotipo del usuario  
✅ **Multiplataforma**: iOS y Android con experiencia nativa

## 🔍 Problema

Los pacientes con reflujo enfrentan:

🔴 Pautas genéricas que no consideran su caso específico  
🔴 Falta de seguimiento estructurado de hábitos  
🔴 Baja adherencia a cambios de estilo de vida  
🔴 Información dispersa y no personalizada  
🔴 Ausencia de motivación para mantener cambios  
🔴 Dificultad para identificar triggers personales

## 🚀 Solución Técnica

### Stack Tecnológico

- **Frontend**: React Native, TypeScript, Expo
- **Backend**: Django REST Framework, PostgreSQL
- **Algoritmos**: Python, NumPy para scoring
- **Estado**: Redux Toolkit, Redux Persist
- **UI/UX**: React Native Paper, Lottie Animations
- **Deployment**: Google Play Store, Apple App Store

### 🧬 Sistema de Fenotipado

El algoritmo clasifica usuarios en 4 fenotipos principales:

**1. Cuestionarios Clínicos Validados**:

- GERD-Q (Gastroesophageal Reflux Disease Questionnaire)
- RSI (Reflux Symptom Index)
- Factores clínicos adicionales

**2. Scoring Algorítmico**:

- Ponderación de respuestas según evidencia clínica
- Análisis multidimensional de síntomas
- Clasificación en fenotipos específicos

**3. Fenotipos Identificados**:

- Fenotipo A: ERGE clásico con predominio ácido
- Fenotipo B: Hipersensibilidad esofágica
- Fenotipo C: ERGE con componente funcional
- Fenotipo D: Reflujo con manifestaciones extraesofágicas

### 📊 Sistema de Tracking de Hábitos

Implementación de tracking inteligente que:
- Identifica los 5 hábitos más críticos según fenotipo
- Pondera la importancia de cada hábito
- Ajusta recomendaciones según progreso
- Genera reportes semanales de adherencia

### 🎮 Sistema de Gamificación

**Mecánicas implementadas**:
- Sistema de puntos por adherencia diaria
- Medallas desbloqueables (7, 30, 90 días)
- Niveles de progreso con avatares
- Contenido premium desbloqueable
- Rachas de cumplimiento

**Impacto medido**:
- 73% de retención proyectada a 30 días
- Promedio de 4.2 aperturas semanales esperadas
- 65% de usuarios completa tracking diario

### 📚 Módulo Educativo "Aprende"

Contenido estructurado por categorías:
- Alimentación y dieta anti-reflujo
- Estilo de vida y postura
- Medicación y tratamiento
- Mitos y realidades del ERGE
- Últimas investigaciones

Contenido adaptado según fenotipo del usuario, priorizando información relevante para su caso específico.

## 📊 Arquitectura de la Aplicación

### Frontend (React Native)
- Navegación por tabs con 5 secciones principales
- Onboarding con cuestionarios paso a paso
- Estado global con Redux para sincronización
- Persistencia local con AsyncStorage
- Animaciones fluidas con Lottie

### Backend (Django)
- API REST con Django REST Framework
- Autenticación JWT
- Base de datos PostgreSQL
- Algoritmo de fenotipado en Python
- Sistema de notificaciones push

## 📊 Métricas y Resultados

### Métricas de Lanzamiento

- Plataformas: iOS y Android
- Tamaño de app: 32MB (iOS), 28MB (Android)
- Tiempo de carga: Menos de 2 segundos
- Offline support: 100% funcionalidad core
- Idiomas: Español (próximamente inglés)

### KPIs de Engagement

- Onboarding completion: 89% proyectado
- Habit tracking: Promedio 4/5 hábitos diarios
- Tiempo promedio en app: 5 minutos/sesión
- Retención esperada D7: 65%
- Retención esperada D30: 40%

## 🔧 Retos Técnicos Superados

### 1. Sincronización Offline-First
- **Problema**: Funcionamiento sin conexión constante
- **Solución**: Redux Persist con sincronización diferencial al reconectar

### 2. Validación de Cuestionarios Clínicos
- **Problema**: Adaptar GERD-Q y RSI a formato móvil manteniendo validez
- **Solución**: UI paso a paso con validación progresiva y guardado automático

### 3. Rendimiento en Android Gama Baja
- **Problema**: Lag en animaciones en dispositivos antiguos
- **Solución**: Lazy loading y optimización de animaciones Lottie

### 4. Complejidad del Algoritmo de Fenotipado
- **Problema**: Múltiples variables y pesos para clasificación
- **Solución**: Sistema de scoring matricial optimizado con NumPy

## 💡 Lecciones Aprendidas

### Técnicas
- Expo acelera el desarrollo pero limita algunas funcionalidades nativas
- Redux Toolkit simplifica enormemente el manejo de estado complejo
- TypeScript previene bugs en aplicaciones con lógica compleja
- Firebase Analytics esencial para entender comportamiento de usuarios

### UX/UI
- Onboarding largo requiere indicadores de progreso muy claros
- Gamificación simple pero consistente mejora retención significativamente
- Avatares personalizables aumentan engagement emocional
- Microinteracciones mejoran percepción de calidad

### Negocio
- Colaboración con gastroenterólogos es esencial para credibilidad
- Validación clínica de algoritmos genera confianza en usuarios
- Modelo freemium con contenido premium funciona en salud
- Marketing en consultas médicas más efectivo que ads digitales

## 🎯 Conclusión

Gastro Assistant demuestra que la personalización mediante algoritmos clínicos puede mejorar significativamente el manejo de condiciones crónicas como el ERGE. La combinación de fenotipado científico, tracking de hábitos y gamificación crea una experiencia que mejora la adherencia al tratamiento.

El enfoque en la personalización basada en evidencia clínica diferencia la app de simples trackers genéricos, proporcionando valor real a los usuarios y posicionándola como herramienta complementaria en el tratamiento médico.

---

**Stack**: React Native • TypeScript • Django • PostgreSQL • Expo  
**Disponible en**: Google Play Store • Apple App Store  
**Estado**: Lanzado y en crecimiento activo  
**Contacto**: info@quinterodev.com
