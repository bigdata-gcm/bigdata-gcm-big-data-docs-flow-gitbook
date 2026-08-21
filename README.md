---
description: >-
  En esta documentación verás el flujo utilizado por el departamento de Big
  Data. Trataré de ser lo más claro, preciso y organizado posible para
  explicártelo de la mejor manera.
---

# 1. Introducción

{% hint style="warning" %}
Cabe recalcar que todas estas implementaciones están en el servidor RPATIC, no te preocupes, todo estará detallado paso a paso a medidad que avances.&#x20;
{% endhint %}

El ecosistema de Big Data está compuesto por múltiples proyectos y servicios que se ejecutan y administran dentro del servidor de la organización.

Anteriormente, cada proyecto se desplegaba y administraba de manera independiente, manteniendo su propio entorno de ejecución, configuración, variables de entorno, procesos y, cuando era necesario, contenedores.

Como evolución de esta arquitectura surge **ATLAS**, nuestro proyecto monolito modular, cuyo objetivo es centralizar y organizar los nuevos desarrollos dentro de una única plataforma, reduciendo la fragmentación operativa y facilitando el mantenimiento a largo plazo.

Esta guía explica:

* Cómo está organizado actualmente el ecosistema.
* Cómo se gestionan los proyectos existentes.
* El papel de PM2.
* El uso de pm2-view.
* La gestión de contenedores mediante Podman.
* El papel de containers-view.
* Cómo debe documentarse cada proyecto.
* Qué consideraciones deben tener los nuevos integrantes del equipo.
