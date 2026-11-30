<img src="assets/iconos/perfil.svg" width="64" alt="Icono del perfil de GitHub">

# Hola, soy Lorenzo Lanuza Arellano

**Senior Software Engineer & Architect · .NET & Azure**<br>
**.NET 10 | Azure | DevSecOps | AppSec (OWASP) | Entra ID | Docker | GitHub Actions**

**In English.** I am a senior software engineer and architect with over 10 years in the .NET and Microsoft Azure ecosystem, specialised in distributed systems, event-driven architectures and high-concurrency microservices. I apply security inside development itself: identity, AppSec and a pipeline with gates that block the merge.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Lorenzo%20Lanuza-0e2a47?style=flat-square&labelColor=07131e)](https://www.linkedin.com/in/lanuzalorenzo)
[![Web personal](https://img.shields.io/badge/Web-lanuzalorenzo.github.io-0e2a47?style=flat-square&labelColor=07131e)](https://lanuzalorenzo.github.io)
[![CV](https://img.shields.io/badge/CV-Descargar%20PDF-0e2a47?style=flat-square&labelColor=07131e)](https://lanuzalorenzo.github.io/assets/cv/lanuza-lorenzo-cv.pdf)
[![Email](https://img.shields.io/badge/Email-lanuzalorenzo%40gmail.com-0e2a47?style=flat-square&labelColor=07131e)](mailto:lanuzalorenzo@gmail.com)

Soy **ingeniero de software senior** con más de 10 años de trayectoria en el ecosistema **.NET y Microsoft Azure**, especializado en sistemas distribuidos, arquitecturas orientadas a eventos (EDA) y microservicios de alta concurrencia. Aplico la seguridad dentro del propio desarrollo: identidad, AppSec (seguridad de las aplicaciones) y una pipeline con gates (comprobaciones obligatorias) que bloquean el merge.

> **Comprendo de forma profunda cómo se diseña, programa y despliega el software corporativo real.** Esto me permite liderar la adopción de **Security by Design, Shift-Left** (seguridad desde las primeras fases) **y Defense-in-Depth** (varias capas de control) eliminando la clásica fricción entre desarrollo, operaciones y seguridad.

Mi aplicación principal es **Comicteca**, una herramienta de uso propio que recibe los controles ya probados en un banco de pruebas.

**Trayectoria completa, stack y formación:** [lanuzalorenzo.github.io](https://lanuzalorenzo.github.io) · [CV ATS en PDF](https://lanuzalorenzo.github.io/assets/cv/lanuza-lorenzo-cv.pdf)

---

## Proyectos destacados

| Proyecto / Repositorio | Ámbito principal | Estado |
|---|---|---|
| <img src="assets/iconos/comicteca.svg" width="32" alt=""> [**Comicteca — aplicación principal**](https://github.com/lanuzalorenzo/comicteca) | Aplicación principal del portfolio: Blazor WebAssembly y API .NET 10 que reciben los controles ya probados —CORS, cabeceras y CSP, límite por IP, ProblemDetails, salud, Docker sin root, CodeQL y Trivy—; validación de tokens en verde en local y CI, alta con la cuenta real pendiente. Uso propio, no un producto. | Parcial · [CI](https://github.com/lanuzalorenzo/comicteca/actions/workflows/ci.yml) |
| <img src="assets/iconos/portfolio.svg" width="32" alt=""> [**Portfolio de Ciberseguridad Cloud**](https://github.com/lanuzalorenzo/portfolio-ciberseguridad-lorenzo) | Cloud Security & DevSecOps: 12 módulos, con estado de validación explícito y laboratorio final con evidencias indexadas. | Parcial · [evidencias](https://github.com/lanuzalorenzo/portfolio-ciberseguridad-lorenzo/tree/main/laboratorio-final/evidencias) |
| <img src="assets/iconos/api.svg" width="32" alt=""> [**EcommerceApi — banco de pruebas**](https://github.com/lanuzalorenzo/lab-api-local-azure) | AppSec, Arquitectura & DevSecOps: banco de pruebas del portfolio, una API .NET 10 con validación de tokens OAuth 2.0 y Entra ID, JWT/JWKS, aislamiento BOLA, Docker no-root, CodeQL, Trivy y Bicep. | Parcial · [CI](https://github.com/lanuzalorenzo/lab-api-local-azure/actions/workflows/devsecops-ci.yml) |
| <img src="assets/iconos/eventos-api.svg" width="32" alt=""> [**eventos-api — cola de eventos**](https://github.com/lanuzalorenzo/eventos-api) | Arquitectura & DevSecOps: servicio .NET 10 sobre PostgreSQL que entrega eventos con lease de 300 s, ack con hash, nack con espera creciente, idempotencia y fencing por entrega; contrato v1 y pruebas de concurrencia. La autenticación real con app roles de Entra ID sigue pendiente. | Parcial · [CI](https://github.com/lanuzalorenzo/eventos-api/actions/workflows/ci.yml) |
| <img src="assets/iconos/ia-local.svg" width="32" alt=""> [**Portfolio de aprendizaje en IA**](https://github.com/lanuzalorenzo/lab-ia-aprendizaje) | IA aplicada y herramientas de desarrollo: guías para montar un modelo con Ollama, trabajar con agentes (OpenCode, instrucciones y continuidad), decidir qué sale de la red y experimentos medidos de robustez y coste. | Parcial · [experimentos](https://github.com/lanuzalorenzo/lab-ia-aprendizaje/tree/main/docs/experimentos) |
| <img src="assets/iconos/core.svg" width="32" alt=""> [**core — CI compartida**](https://github.com/lanuzalorenzo/core) | Automatización: acciones y workflows reutilizables para enlaces con anclas y compilación .NET, con una sola lógica para todos los repositorios. | Validado · [CI](https://github.com/lanuzalorenzo/core/actions/workflows/selftest.yml) |
| <img src="assets/iconos/shared-dotnet.svg" width="32" alt=""> [**shared-dotnet — controles compartidos**](https://github.com/lanuzalorenzo/shared-dotnet) | Plataforma: paquetes NuGet con CORS cerrado por defecto, JWT endurecido, cabeceras, límite por IP, ProblemDetails y HSTS, con 22 pruebas. | Validado · [CI](https://github.com/lanuzalorenzo/shared-dotnet/actions/workflows/ci.yml) |
| <img src="assets/iconos/plantillas.svg" width="32" alt=""> [**plantillas-dotnet — plantillas de repositorio**](https://github.com/lanuzalorenzo/plantillas-dotnet) | Plataforma: plantillas `dotnet new` para API, Blazor y biblioteca NuGet, con la línea base, CI sobre `core` y workflow de publicación de paquetes por etiqueta. | Validado · [CI](https://github.com/lanuzalorenzo/plantillas-dotnet/actions/workflows/ci.yml) |

> **¿Primera vez en el portfolio?** Empieza por la [guía de lectura](https://github.com/lanuzalorenzo/portfolio-ciberseguridad-lorenzo/blob/main/docs/guia-de-lectura.md): qué es, qué no es y en qué orden leerlo.

## Especialidades

- **Arquitectura de Software (.NET & Azure):** microservicios, Clean Architecture, DDD, EDA (Azure Service Bus, Event Hubs), Outbox Pattern y APIs REST de alto rendimiento.
- **DevSecOps & Supply Chain Security:** Azure DevOps y GitHub Actions, SAST/SCA, Trivy, Docker, IaC con Bicep y despliegues sin secretos con OIDC / Workload Identity.
- **AppSec & API Security:** OWASP Top 10 y API Security Top 10, OAuth 2.0 / OpenID Connect / PKCE, validación de JWT/JWKS y rate limiting.
- **Cloud Security & Gobierno (Azure):** Entra ID, Defender for Cloud, Sentinel, PIM/JIT, Managed Identities y Key Vault con Azure RBAC.

---

## Contacto

- **LinkedIn:** [linkedin.com/in/lanuzalorenzo](https://www.linkedin.com/in/lanuzalorenzo)
- **Email:** [lanuzalorenzo@gmail.com](mailto:lanuzalorenzo@gmail.com)
- **Web:** [lanuzalorenzo.github.io](https://lanuzalorenzo.github.io)
- **Ubicación:** Huesca, España (Disponible para posiciones en remoto)