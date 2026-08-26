# ??? Security Workflows — Pre-Deployment CI/CD Pipeline

[![GitHub Actions Reusable Workflow](https://img.shields.io/badge/GitHub%20Actions-Reusable%20Workflow-blue?logo=github-actions)](https://docs.github.com/en/actions/sharing-automations/reusing-workflows)
[![TruffleHog](https://img.shields.io/badge/Secret%20Scanning-TruffleHog%20v3-orange)](https://github.com/trufflesecurity/trufflehog)
[![Checkov](https://img.shields.io/badge/IaC%20Security-Checkov-brightgreen)](https://www.checkov.io/)
[![Semgrep CE](https://img.shields.io/badge/SAST-Semgrep%20OWASP%20Top%2010-purple)](https://semgrep.dev/)
[![Zero External API Keys](https://img.shields.io/badge/API%20Keys-Zero%20Required-success)](#cero-dependencias-externas)

Reusable Workflow centralizado para **GitHub Actions** diseñado para auditar automáticamente repositorios de código e infraestructura en busca de secretos expuestos, malas configuraciones en la nube y vulnerabilidades de software antes de que el código llegue a producción.

---

## ?? ¿Por qué usar este Workflow?

1. **Cero Credenciales de Terceros (Zero API Keys):** No requiere cuentas pagadas, tokens de SaaS ni registro en plataformas externas. 100% Open Source y sin costos ocultos.
2. **Privacidad y Seguridad Garantizada:** Todo el análisis se ejecuta localmente dentro de los *runners* efímeros de GitHub Actions. No hay telemetría ni envío de código a servidores de terceros (--metrics=off).
3. **Plug & Play:** Listo para usar en 2 minutos con 7 líneas de código YAML y políticas de bloqueo conservadoras por defecto.
4. **Mantenimiento Centralizado:** Cualquier mejora o actualización de reglas en este repositorio se propaga automáticamente a todos los repositorios consumidores.

---

## ??? Arquitectura del Pipeline

El workflow se ejecuta en **paralelo** sobre 3 máquinas virtuales independientes (ubuntu-latest) ante cada Pull Request:

`mermaid
flowchart TD
    A[Pull Request hacia Rama Principal] --> B[GitHub Actions: security-scan.yml]
    
    subgraph Jobs en Paralelo
        B -->|Stage 1| C["secrets-scan (TruffleHog)\nHistorial Git & Credenciales\n[Bloqueante]"]
        B -->|Stage 2| D["iac-scan (Checkov)\nTerraform / CloudFormation / Kube\n[Bloqueante]"]
        B -->|Stage 3| E["sast-scan (Semgrep CE)\nOWASP Top 10 en Código App\n[Informativo]"]
    end

    C --> F{Evaluación de Checks}
    D --> F
    E --> F
    
    F -->|Si hay secretos o fallas IaC| G[? PR Bloqueado para Merge]
    F -->|Si pasa auditoría| H[? PR Aprobado para Merge]
`

---

## ?? Guía Rápida de Integración (Quick Start)

En tu repositorio de aplicación o infraestructura, crea el archivo .github/workflows/security.yml:

`yaml
name: Security Pipeline

on:
  pull_request:
    branches:
      - main  # o master / develop

jobs:
  security-check:
    uses: Viktwasp/security-workflows/.github/workflows/security-scan.yml@main
`

> **¡Listo!** Con esta configuración mínima, el pipeline escaneará todo el repositorio de forma recursiva con las políticas estándar.

---

## ?? Referencia de Configuración (inputs)

Puedes personalizar el comportamiento del escaneo utilizando la cláusula with::

| Parámetro | Tipo | Requerido | Default | Descripción y Caso de Uso |
| :--- | :--- | :---: | :---: | :--- |
| lock_on_secrets | oolean | No | 	rue | Bloquea el PR si TruffleHog detecta contraseñas, claves privadas o tokens expuestos en el historial de Git. |
| lock_on_iac | oolean | No | 	rue | Bloquea el PR si Checkov detecta malas configuraciones críticas en Terraform o plantillas IaC. |
| lock_on_sast | oolean | No | alse | Bloquea el PR si Semgrep detecta vulnerabilidades OWASP Top 10. Por defecto es informativo (alse) para permitir calibración de reglas. |
| iac_directory | string | No | '.' | Directorio raíz donde buscar archivos IaC. Por defecto busca recursivamente en todo el repositorio. |

---

## ?? Recetas de Configuración Comunes

### 1. Adopción Estricta (Bloqueo Total en Código y Cloud)
Ideal para aplicaciones críticas o entornos de producción regulados donde no se permite ninguna vulnerabilidad:

`yaml
jobs:
  security-check:
    uses: Viktwasp/security-workflows/.github/workflows/security-scan.yml@main
    with:
      block_on_secrets: true
      block_on_iac: true
      block_on_sast: true         # ?? Falla el PR si Semgrep detecta fallas OWASP
`

### 2. Monorepositorios con IaC en carpeta específica
Si tu infraestructura de Terraform vive dentro de una carpeta específica (ej. infra/terraform) y deseas acelerar el escaneo:

`yaml
jobs:
  security-check:
    uses: Viktwasp/security-workflows/.github/workflows/security-scan.yml@main
    with:
      iac_directory: './infra/terraform'
`

---

## ?? Detalle de los Stages de Seguridad

### 1. secrets-scan (TruffleHog)
* **Versión Fijada:** 	rufflesecurity/trufflehog@v3.97.0
* **Alcance:** Analiza el historial completo del commit (etch-depth: 0) buscando tokens activos y de alta entropía.
* **Modo:** Bloqueante por defecto.

### 2. iac-scan (Checkov)
* **Versión Fijada:** ridgecrewio/checkov-action@v12.3117.0
* **Alcance:** Analiza Terraform (.tf), CloudFormation, Kubernetes manifests, Serverless y Dockerfiles contra los estándares CIS Benchmarks y mejores prácticas de AWS/GCP/Azure.
* **Modo:** Bloqueante por defecto. Salida en formato CLI legible directo en la consola de GitHub Actions.

### 3. sast-scan (Semgrep Community Edition)
* **Versión Fijada:** semgrep/semgrep:1.173.0 (Docker Container)
* **Alcance:** Reglas comunitarias OWASP Top 10 (p/owasp-top-ten) para detectar inyecciones SQL, ejecución remota de comandos, deserialización insegura y criptografía obsoleta en Python, JS, Java, Go, C#, PHP, etc.
* **Modo:** Informativo por defecto (continue-on-error: true).

---

## ?? Requisitos para Organizaciones de GitHub

Si vas a integrar este workflow en un repositorio dentro de una **Organización de GitHub**, asegúrate de que la organización permita la ejecución de workflows públicos externos:

1. Ve a **Organization Settings** (o Repository Settings) -> **Actions** -> **General**.
2. En la sección **Action permissions**, selecciona:
   * *"Allow all actions and reusable workflows"*  
   * O permite explícitamente: Viktwasp/*.

---

## ? Preguntas Frecuentes (FAQ)

<details>
<summary><b>¿Dónde veo los reportes y detalles de los hallazgos?</b></summary>
En tu Pull Request, haz clic en la pestaña <b>Checks</b> o en el enlace <b>Details</b> al lado de cada job. Despliega el paso de la herramienta correspondiente para ver las líneas de código exactas y la recomendación de remediación.
</details>

<details>
<summary><b>¿Por qué SAST (Semgrep) no bloquea por defecto?</b></summary>
El análisis estático de código puede generar falsos positivos dependiendo del contexto del proyecto. Dejarlo informativo permite a los equipos adoptar seguridad gradualmente sin frustrar a los desarrolladores. Una vez calibrado el código, activa <code>block_on_sast: true</code>.
</details>

<details>
<summary><b>¿Checkov escanea subcarpetas automáticamente?</b></summary>
Sí. Cuando <code>iac_directory</code> es <code>'.'</code>, Checkov busca recursivamente en todas las subcarpetas del repositorio.
</details>
