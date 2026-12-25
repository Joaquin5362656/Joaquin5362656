<div align="center">

# 👋 Hola, soy Joaquin Osorio

### Backend Developer Jr. · Java & Spring Boot

*Estudiante de Ingeniería Informática en la UBA*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Joaquin%20Osorio-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/joaquinosorio536/)
[![Email](https://img.shields.io/badge/Email-Contactame-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:osoriojoaquin785@gmail.com)

</div>

---

## 🚀 Sobre mí

Me gusta entender bien el problema antes de escribir código: relevo los requisitos funcionales, los traduzco en historias de usuario y escenarios BDD, y recién ahí diseño la solución. Me importa que lo que entrego sea claro, testeado y fácil de levantar para el que venga después.

Busco mi **primer trabajo como desarrollador backend Java** (híbrido o presencial en CABA/GBA), en un equipo donde pueda aprender de gente con más experiencia y aportar con criterio.

---

## 🛠️ Stack tecnológico

### Backend
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)

### Base de datos
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

### Testing & Calidad
![Cucumber](https://img.shields.io/badge/Cucumber-23D96C?style=for-the-badge&logo=cucumber&logoColor=white)
![Mockito](https://img.shields.io/badge/Mockito-25A162?style=for-the-badge&logo=java&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit5-25A162?style=for-the-badge&logo=junit5&logoColor=white)

### DevOps & Herramientas
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

### Conceptos
![Design Patterns](https://img.shields.io/badge/Patrones%20de%20Dise%C3%B1o-8A2BE2?style=for-the-badge&logo=bufio&logoColor=white)
![REST API](https://img.shields.io/badge/REST%20APIs-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Microservices](https://img.shields.io/badge/Microservicios-gray?style=for-the-badge)

---

## 📂 Proyectos destacados

### 🧭 [Sistema de Gestión de Marketing y Leads](https://github.com/Joaquin5362656/Marketing-Lead-Management)
> Backend del módulo de **Marketing y Leads** para PSA, desarrollado con **Spring Boot**. Proyecto de aproximadamente 3 meses, desde el relevamiento de requisitos hasta la puesta en producción: permite gestionar campañas, registrar leads, consultar su estado y calcular indicadores como ROI a partir de datos comerciales.

**Stack:** Java 21 · Spring Boot 3 · Spring Data JPA · PostgreSQL 16 · Docker

- Registrar campañas de marketing.
- Asociar leads a campañas.
- Consultar y actualizar estados de leads/campañas.
- Calcular métricas por campaña (incluyendo ROI).
- Exponer API REST documentada con OpenAPI/Swagger.

---

### 🖨️ [SIGEMA — caso de estudio de gestión de manufactura aditiva](https://github.com/Joaquin5362656/SIGEMA)
> Caso de estudio de un sistema web en Rust para gestionar y programar pedidos de impresión 3D de un laboratorio de FIUBA. Proyecto grupal de 4 personas, desarrollado a lo largo de aproximadamente 3 meses: documenta arquitectura, ADRs, proceso y mi aporte. No incluye código fuente ni datos del cliente.

**Stack:** Rust · Leptos · Axum · PostgreSQL · Docker · Google OIDC · PrusaSlicer · CI

- Ciclo completo: relevamiento con el cliente, propuesta, MVP, entrega académica y adecuación posterior a REST + PostgreSQL para infraestructura universitaria.
- Mi aporte: búsqueda e historial de tickets, Google SSO con allowlist, correos de notificación y documentación de despliegue.
- README en inglés y español, con capturas, línea de tiempo, decisiones de diseño y límites explícitos del alcance.

---

### 🏦 [ByteBank — banca online por microservicios](https://github.com/Jorexdev/bytebank-equipo-02)
> Proyecto grupal de banca online desarrollado en Java y Spring Boot. Durante dos sprints semanales trabajé sobre un código base recibido de un equipo anterior: revisamos su estado, reproducimos incidencias y evolucionamos el sistema con cambios verificados.

**Stack:** Java 17 · Spring Boot · PostgreSQL · Kafka · Docker · JUnit · Testcontainers

- Trabajo sobre código heredado, manteniendo la arquitectura y los contratos existentes.
- Implementé pagos con tarjeta conectados al libro de cuentas, con límite diario, bloqueo ante pagos simultáneos y compensación si falla el guardado.
- Evolucioné el modelo de cuentas para admitir hasta cuatro titulares, migrando los datos existentes y adaptando accesos, transferencias, emisión de tarjetas y notificaciones.
- Añadí pruebas unitarias y de integración para validar las reglas de pago, la persistencia y la concurrencia.

---

### ⚙️ [SportPulseMS](https://github.com/Joaquin5362656/Equipo07-SportPulseMS)
> Sistema backend basado en microservicios para la gestión de ligas, equipos, partidos y estadísticas deportivas, con un gateway centralizado y agregación de datos en tiempo real.

**Stack:** Java · Spring Boot · Docker · JWT · PostgreSQL · Swagger

- Gateway centralizado con routing y circuit breaker
- Autenticación y autorización con JWT (`ms-auth`)
- Microservicios independientes: ligas, equipos, partidos, clasificaciones, notificaciones y dashboard
- Documentación de APIs con Swagger
- Despliegue orquestado con Docker Compose

---

### 🎓 Proyectos universitarios (UBA)
> Trabajos prácticos de la carrera de Ingeniería Informática.

### 🧪 [TP2 — Análisis de Logs de Servidor Web](https://github.com/Joaquin5362656/tp2)
> Herramienta en Go para analizar archivos de log de un servidor web: detecta posibles ataques DoS, permite consultar visitantes (IPs) por rango y listar los recursos más visitados.

**Stack:** Go (1.22.1) · Shell · Testify (tests)

- Lectura de comandos por stdin para cargar logs y ejecutar consultas
- Detección de DoS: 5+ conexiones en < 2 segundos por IP
- Consulta de visitantes por rango de IPs (orden ascendente)
- Cálculo de top‑N recursos más visitados
- Implementación y uso de TDAs: lista enlazada, hash, ABB y heap/cola de prioridad
- Tests unitarios (TDAs) y pruebas de integración (“pruebas analógicas”)


### 📐 [TP de Modelación / Métodos Numéricos](https://github.com/Joaquin5362656/tp-Numerico)
> Implementaciones en Python de técnicas de métodos numéricos para aproximar soluciones y analizar error/convergencia.

**Stack:** Python · NumPy · Matplotlib

- Aproximación de soluciones mediante métodos iterativos
- Resolución de ecuaciones (búsqueda de raíces) y criterios de convergencia
- Resolución de sistemas de ecuaciones lineales
- Interpolación y/o ajuste de curvas a partir de datos
- Derivación e integración numérica + análisis de error y estabilidad

---

## 📊 GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats-sigma-five.vercel.app/api?username=Joaquin5362656&show_icons=true&theme=tokyonight&hide_border=true&locale=es&count_private=true)

![Top Languages](https://github-readme-stats-sigma-five.vercel.app/api/top-langs/?username=Joaquin5362656&layout=compact&theme=tokyonight&hide_border=true&locale=es)

![GitHub Streak](https://github-streak-stats.herokuapp.com?user=Joaquin5362656&theme=tokyonight&hide_border=true&locale=es)

</div>

---

## 🎯 Lo que me mueve

Más allá del código, soy alguien que disfruta del **aprendizaje constante** — tanto en tecnología como fuera de ella. Me encontrás leyendo sobre arquitectura de software, en el gym, o pateando una pelota. Creo que la disciplina que exige la ingeniería y el deporte tienen más en común de lo que parece.

---

## 📬 ¿Charlamos?

Estoy abierto a oportunidades **full-time** en desarrollo backend. Si tenés algo que pueda encajar con mi perfil, no dudes en contactarme.

[![LinkedIn](https://img.shields.io/badge/Escribime%20en%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/joaquinosorio536/)

---

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=Joaquin5362656&color=blueviolet&style=flat-square&label=Visitas+al+perfil" />
</div>
