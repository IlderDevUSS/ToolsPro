# 🛠️ Tools Pro - App de Alquiler de Herramientas y Servicios

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![Platform](https://img.shields.io/badge/platform-Android%20%7C%20iOS-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Version](https://img.shields.io/badge/version-1.0.0--beta-orange)

> **Conectando soluciones:** La plataforma de economía colaborativa que facilita el alquiler de herramientas y la contratación de servicios técnicos de confianza en Chiclayo.

## 📖 Descripción del Proyecto

**Tools Pro** es una aplicación móvil desarrollada como proyecto final para el curso de *Generación de Empresas de Base Tecnológica*. Su objetivo es resolver la dificultad de acceso a herramientas costosas y la informalidad en servicios técnicos mediante un modelo de economía compartida (Sharing Economy).

La plataforma conecta a dos tipos de usuarios:
1.  **Oferentes:** Técnicos y dueños de herramientas que buscan generar ingresos extra.
2.  **Demandantes:** Usuarios que requieren soluciones domésticas inmediatas y seguras.

## ✨ Características Principales

* 📍 **Geolocalización en Tiempo Real:** Búsqueda de herramientas y técnicos cercanos mediante Google Maps API.
* 💬 **Chat Integrado:** Comunicación segura in-app sin revelar números personales inicialmente.
* 💰 **Billetera Digital:** Gestión de comisiones y pagos automatizados para técnicos.
* ⭐ **Sistema de Reputación:** Calificaciones y reseñas para garantizar confianza y calidad.
* 🔐 **Verificación de Identidad:** Validación de usuarios mediante DNI y SMS (KYC básico).

## 🚀 Stack Tecnológico

El proyecto utiliza una arquitectura Serverless para garantizar escalabilidad y seguridad de datos:

| Componente | Tecnología | Descripción |
| :--- | :--- | :--- |
| **Frontend Móvil** | Android / iOS | Interfaz de usuario intuitiva y accesible. |
| **Backend & BD** | **Firebase** | Firestore (NoSQL), Authentication y Cloud Storage. |
| **Mapas** | **Google Maps SDK** | Visualización de ubicación de servicios. |
| **Notificaciones** | **FCM** | Firebase Cloud Messaging para alertas push. |
| **Pagos** | **Pasarela API** | Integración simulada para gestión de cobros. |

## 📂 Estructura del Repositorio
