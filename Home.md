
## Objetivo General

Desarrollar una aplicación móvil que ayude a las personas a organizar sus finanzas personales, aprender sobre inversión y tomar decisiones más informadas, apoyándose en un **asistente de inteligencia artificial** que analiza gastos, activos y noticias financieras para ofrecer recomendaciones personalizadas.

## Arquitectura General del Sistema

Se estructura bajo un modelo cliente-servidor con arquitectura modular, combinando:

* Frontend móvil (Cliente) → Aplicación desarrollada en **React Native con Expo**, encargada de la interfaz, interacción y visualización de datos.
* Backend (Servidor) → **Firebase** como base principal (autenticación, Firestore, almacenamiento, notificaciones) y un *servidor externo en Node.js/Express* para procesar datos financieros y consultas a APIs.
* Servicios externos (APIs) → Integración con fuentes de información financiera (Alpha Vantage, Yahoo Finance, NewsAPI, CoinGecko, etc.).
* Módulo de inteligencia artificial → Procesamiento de texto y análisis financiero con Gemini API para el asistente virtual.

## Componentes Principales

### 1. *Módulo de Autenticación*

* Registro/login con *Firebase Authentication* (correo o Google).
* Configuración de perfil financiero (perfil conservador, moderado, arriesgado).

### 2. *Dashboard Financiero*

* Muestra balance general, gráficos de gastos e ingresos.
* Estado de ahorro mensual y metas financieras.
* Widgets de activos y noticias relevantes.

### 3. *Gestor de Finanzas Personales*

* Registro de *ingresos y gastos* por categorías (alimentación, transporte, ocio, etc.).
* Generación de reportes visuales (gráficas con react-native-chart-kit).
* Recomendaciones automáticas para mejorar hábitos financieros.

### 4. *Asistente de Inversión (AI Chatbot)*

* Analiza hábitos de gasto, perfil de riesgo y activos.
* Recomienda tipos de inversión (bienes raíces, CDT, fondos, etc.).
* Sugiere momentos favorables según análisis de noticias y tendencias.
* Puede responder preguntas como:

  > “¿Es buen momento para invertir en oro?”
  > “¿Cómo puedo ahorrar más cada mes?”

### 5. *Explorador de Activos*

* Acciones, divisas, criptomonedas, oro, petróleo.
* Gráficas en tiempo real.
* Alertas personalizadas (por ejemplo, “el dólar bajó 2% esta semana”).

### 6. *Noticias y Análisis de Mercado*

* Sección con *API NewsAPI o FinancialModelingPrep*.
* Clasificación de noticias por tema (acciones, criptos, economía global).
* Módulo de IA que resume titulares y analiza su impacto.

### 7. *Mini Cursos Educativos*

* Tutoriales breves sobre finanzas básicas e inversión.
* Videos o artículos almacenados en Firestore o integrados vía YouTube API.
