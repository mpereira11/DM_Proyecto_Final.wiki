# Aureum - App de Finanzas Personales con IA

## Introducción
Nuestra aplicación móvil, **Aureum**, tiene como objetivo ayudar a jóvenes y adultos a organizar sus finanzas personales, aprender sobre inversión y tomar decisiones más informadas mediante un asistente de inteligencia artificial.
La app permite analizar gastos, ingresos y noticias financieras para ofrecer recomendaciones personalizadas, y cuenta con una versión premium que desbloquea cursos exclusivos de educación financiera.

## Objetivos
* Proporcionar una plataforma centralizada para gestionar las finanzas personales de forma sencilla y efectiva.

* Facilitar el aprendizaje financiero mediante noticias, recomendaciones y cursos exclusivos.

* Implementar un asistente de inteligencia artificial que entregue recomendaciones personalizadas basadas en los hábitos y perfil financiero del usuario.

* Monetizar la aplicación mediante planes de suscripción premium, ofreciendo contenido adicional de alto valor.

## Público Objetivo
* Personas interesadas en mejorar su vida financiera de manera sencilla.

* Usuarios familiarizados con el uso de aplicaciones financieras y herramientas digitales.

* Personas que buscan mejorar hábitos financieros y optimizar sus recursos económicos.

## Design Thinking
### Empatizar
Observamos que muchos jóvenes sienten que no aprovechan ni organizan de manera efectiva sus recursos financieros. Esto genera frustración y la sensación de estancamiento en su economía personal.

### Definir
Los usuarios no saben cómo organizar y optimizar sus finanzas personales y se sienten inseguros al tomar decisiones financieras.

### Idear
Se definieron funcionalidades clave:

* Registro de gastos e ingresos.

* Visualización de estadísticas y balances.

* Acceso a noticias financieras relevantes y filtrables.

* Asistente de IA para recomendaciones personalizadas.

* Contenido educativo exclusivo en cursos para usuarios premium.

### Prototipar
Se diseñó la interfaz en Figma siguiendo principios de UX/UI: clara, intuitiva y funcional.
La app se divide en 5 tabs principales, con una sexta para usuarios premium.

**Tabs principales:**

* **Home** – Resumen del balance total, acceso rápido a IA y noticias principales.

* **Finanzas** – Registro y filtrado de gastos e ingresos, estadísticas.

* **Chat IA** – Consultas sobre finanzas, consejos de inversión y recomendaciones personalizadas.

* **Noticias** – Búsqueda y filtrado de noticias financieras.

* **Perfil** – Edición de usuario, configuración, suscripción premium, ayuda y cierre de sesión.

* **Cursos (Premium)** – Acceso a cursos exclusivos de educación financiera.

### Evaluar
* Se realizaron pruebas con usuarios reales para evaluar la usabilidad y funcionalidad de la app.

## Arquitectura General del Sistema

Se estructura bajo un modelo cliente-servidor con arquitectura modular, combinando:

Tecnologías utilizadas:

* **Frontend:** React Native con Expo.

* **Base de datos:** Supabase (usuarios, transacciones, planes premium).

* **APIs externas:** Gemini (IA), API de noticias financieras.

## Principales Funcionalidades
### Home

* Balance total del usuario.

* Mini acceso al Chat IA.

* Filtro de gastos/ingresos por semana, mes y año.

* Noticias principales con enlace a la sección completa.

### Finanzas

* Registro de ingresos y gastos.

* Filtro por categoría (alimentación, transporte, entretenimiento, etc.).

* Estadísticas visuales de gastos e ingresos.

* Balance histórico por periodo (semanal, mensual, anual).

### Chat IA

* Consultas financieras y consejos de inversión.

* Respuestas personalizadas basadas en historial y perfil financiero del usuario.

* Recomendaciones para optimizar gastos y mejorar hábitos de ahorro.

### Noticias

* Búsqueda por palabras clave.

* Filtrado por categoría (mercados, criptomonedas, finanzas personales, etc.).

* Visualización de artículos completos.

### Perfil

* Edición de información personal y foto de perfil.

* Configuración de modo oscuro y preferencias de usuario.

* Acceso a planes premium y mejoras.

* Sección de ayuda y opción de cerrar sesión.

### Cursos (Premium)

* Acceso a cursos exclusivos de educación financiera.

* Contenido disponible solo para usuarios con suscripción premium.

* Objetivo: mejorar habilidades financieras y hábitos de inversión.

## Historias de Usuario

* Como **usuario**, quiero registrar un gasto, para llevar control de mi presupuesto.

* Como **usuario**, quiero consultar noticias financieras filtradas por categoría, para informarme mejor.

* Como **usuario**, quiero recibir recomendaciones de inversión personalizadas, para optimizar mis recursos.

* Como **usuario premium**, quiero acceder a cursos de educación financiera, para mejorar mis conocimientos y habilidades.

* Como **usuario**, quiero filtrar mis gastos e ingresos por periodos, para analizar mis hábitos financieros fácilmente.

* Como **usuario**, quiero crear una cuenta para registrar mis finanzas personales.

* Como **usuario**, quiero iniciar sesión para acceder a mis datos personales.

* Como **usuario**, quiero visualizar mis finanzas en gráficos.

## Criterios de Éxito
* La app permite registrar y visualizar gastos e ingresos fácilmente.

* El asistente IA entrega recomendaciones útiles y personalizadas.

* Noticias son relevantes y filtrables por categoría.

* Usuarios premium pueden acceder a cursos y contenido exclusivo.

* Interfaz intuitiva, fluida y consistente con el diseño UX/UI.

* Código limpio, comentado y sin errores.

## Modelo de Negocio
* **Ingresos principales:** suscripciones premium para cursos exclusivos y contenido avanzado.

* **Marketing y crecimiento:** redes sociales, referidos, contenido educativo gratuito para atraer usuarios.

* **Estrategia a futuro:** expandir cursos, integrar nuevas funciones de IA, ofrecer recomendaciones personalizadas avanzadas.

## Referencias y Recursos

### Figma UI/UX

https://www.figma.com/design/9HncAV0tA2GL7CWHHhZ3V2/Martin-Pereira-s-team-library?node-id=3321-2&t=jQFs5N1wavSohyRH-1


**Color style**

<img width="679" height="278" alt="image" src="https://github.com/user-attachments/assets/372df4e8-b25d-41fc-b238-c4fa2b67be55" />

**Text Style**

<img width="416" height="265" alt="image" src="https://github.com/user-attachments/assets/7e455308-d854-49a3-a654-50bcdde11100" />


