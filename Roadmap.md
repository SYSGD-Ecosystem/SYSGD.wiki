# 🗺 SYSGD - Roadmap Oficial

Este roadmap resume la evolución del ecosistema SYSGD, desde sus primeras funcionalidades hasta sus metas futuras. SYSGD nace como un Sistema de Gestión Documental, pero evoluciona hacia una plataforma integral para proyectos, productividad, colaboración y más.

---

## ✅ Fase 1 - Fundación del Proyecto (Completado)

**Objetivos principales:**
- Sistema base de autenticación de usuarios.
- Backend unificado (Node.js + PostgreSQL) con sesiones y rutas protegidas.
- Creación y edición de archivos de gestión documental (cuadros de clasificación, registros).
- UI inicial y demo funcional para la gestión documental.
- Sitio Landpage v1 y página de Login funcionales.

**Componentes creados:**
- Módulo de autenticación
- CRUD para archivos de gestión
- Primeros hooks reutilizables
- Estructura modular de backend
- Landpage y Login

---

## 🚧 Fase 2 - Ecosistema Multimódulo (En curso)

**Objetivos:**
- Añadir un módulo completo de Gestión de Proyectos.
- Dashboard para mostrar documentos y proyectos del usuario.
- Actualización de Landpage hacia una identidad de ecosistema (multiaplicación).
- Consolidación de estructura modular para todos los recursos.
- Permitir colaboración mediante sistema de invitaciones y gestión de miembros.
- UI demo para nuevos módulos usando V0 (copiada luego para producción).
- Primeras optimizaciones para vista móvil.

**Componentes activos:**
- Módulo de tareas (funcional)
- Buzón de ideas (funcional)
- Gestión de miembros (funcional)
- Sistema de notificaciones emergentes
- Sidebar contextual según el tipo de recurso

**Próximas tareas:**
- Permitir a administradores ver contenido de libros documentales.
- Añadir vista expandida en sidebar al seleccionar un libro.
- Responsividad completa móvil.

---

## 📦 Fase 3 - Expansión del Ecosistema (Pendiente)

**Módulos planificados:**
- 📆 Calendario de proyecto
- ⏱ Medición de tiempo (tipo Clockify)
- 📝 Sección de notas y apuntes
- 📦 Kanban interactivo
- 📈 Estadísticas de avance y productividad
- 📲 Aplicación móvil

**Mejoras generales:**
- Persistencia de tema (oscuro/claro)
- Personalización visual por usuario/proyecto
- Gestión granular de permisos y roles

---

## 🧪 Fase 4 - Nuevos Horizontes (Futuro)

**Ideas en incubación:**
- 🛒 Sistema de e-commerce para productos digitales o servicios técnicos.
- 💰 Plataforma cripto: gestión de activos, intercambio y monederos.
- 💬 Sistema de mensajería propio usando el protocolo Matrix (federado, descentralizado).
- 🤖 Integración de IA con sistema de créditos (SYSGD Coins) para asistir en tareas.

---

## 🌐 Consideraciones Generales

- Todos los servicios comparten el mismo backend con control modular por rutas, middlewares y acceso a recursos.
- Se mantendrá un sistema de demo persistente para cada módulo, independiente del entorno de desarrollo.
- Toda la documentación oficial estará disponible en la [wiki de GitHub](https://github.com/TU_REPO/wiki) y en los archivos del repositorio.

---

## 🧠 Filosofía del Proyecto

SYSGD no es solo una herramienta, es una escuela viva. Cada módulo, cada estructura, y cada decisión busca enseñar, crecer y adaptarse a nuevas tecnologías.
