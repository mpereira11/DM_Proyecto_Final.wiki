
## Objetivo General

Desarrollar una aplicación móvil que ayude a las personas a organizar sus finanzas personales, aprender sobre inversión y tomar decisiones más informadas, apoyándose en un **asistente de inteligencia artificial** que analiza gastos, activos y noticias financieras para ofrecer recomendaciones personalizadas.

## Arquitectura General del Sistema

Se estructura bajo un modelo cliente-servidor con arquitectura modular, combinando:

* Frontend móvil (Cliente) → Aplicación desarrollada en **React Native con Expo**, encargada de la interfaz, interacción y visualización de datos.
* Backend (Servidor) → **Firebase** como base principal (autenticación, Firestore, almacenamiento, notificaciones) y un *servidor externo en Node.js/Express* para procesar datos financieros y consultas a APIs.
* Servicios externos (APIs) → Integración con fuentes de información financiera (Alpha Vantage, Yahoo Finance, NewsAPI, CoinGecko, etc.).
* Módulo de inteligencia artificial → Procesamiento de texto y análisis financiero con Gemini API para el asistente virtual.
