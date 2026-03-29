# Estrategia de Versionamiento de Código — TravelHub

El proyecto TravelHub utiliza **GitHub Flow** como estrategia de versionamiento. Es un flujo simple, lineal y orientado al despliegue continuo, donde `main` siempre representa el estado desplegable del sistema.

---

## Regla Principal

> **`main` siempre está listo para desplegarse.**

Ningún cambio llega directamente a `main`. Todo pasa por una rama de feature y una Pull Request revisada y validada por el pipeline de CI.

---

## Flujo de Trabajo

```
main ──────────────────────────────────────────► (siempre desplegable)
  │                              ▲
  │  git checkout -b feature/X   │  Merge PR (squash o merge commit)
  ▼                              │
feature/X ──── commits ──── Pull Request ──── CI pasa ──┘
```

### Paso a paso

**1. Crear una rama desde `main`**

Cada nueva funcionalidad, corrección de bug o cambio de infraestructura parte de `main`:

```bash
git checkout main
git pull origin main
git checkout -b feature/<nombre-descriptivo>
```

Convención de nombres de ramas:

| Tipo de cambio | Prefijo | Ejemplo |
|---|---|---|
| Nueva funcionalidad | `feature/` | `feature/booking-service` |
| Corrección de bug | `fix/` | `fix/auth-token-expiry` |
| Infraestructura / CI | `feature/` o `infra/` | `feature/enhance-ci-cd` |

**2. Hacer commits en la rama**

Los commits siguen el estándar **Conventional Commits**:

```
<tipo>(<alcance>): <descripción corta>
```

| Tipo | Cuándo usarlo |
|---|---|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de bug |
| `docs` | Solo documentación |
| `refactor` | Refactorización sin cambio de comportamiento |
| `test` | Agregar o corregir pruebas |
| `chore` | Tareas de mantenimiento (dependencias, CI) |

Ejemplos del historial del proyecto:

```
feat(ci): add Angular testing step to CI pipeline
feat(ci): add SSM-based redeploy for web container
docs(ci): update README with CI/CD workflows and usage
feat(db): add database seeding documentation and scripts
```

**3. Abrir una Pull Request hacia `main`**

Al abrir la PR se activa automáticamente el pipeline **PR Validation** (`.github/workflows/pr_validation.yml`), que actúa como gate de calidad obligatorio:

```
PR abierta → PR Validation
               ├── Pruebas unitarias (Python · Java · Angular)
               ├── Cobertura mínima de código
               ├── Build de imágenes Docker (ECR)
               └── terraform plan en todos los stacks
```

El merge a `main` **no es posible** si alguno de estos jobs falla.

**4. Revisión de código**

Un integrante del equipo revisa la PR antes del merge. La revisión verifica:
- Lógica y correctitud del cambio
- Que los tests cubran los casos nuevos
- Que no se incluyan secretos ni configuraciones hardcodeadas

**5. Merge a `main`**

Una vez que la PR está aprobada y el pipeline de CI pasa, se hace merge a `main`. La rama de feature puede eliminarse después del merge.

**6. Despliegue**

Con el cambio en `main`, el equipo dispara manualmente el despliegue desde GitHub Actions usando los workflows `deploy_apps.yml` o `deploy_stack.yml` según el alcance del cambio.

---

## Relación entre Ramas y Entornos

| Rama | Entorno | Despliegue |
|---|---|---|
| `feature/*` | — | Solo CI (pruebas + plan) |
| `main` | `develop` | Manual vía `deploy_apps.yml` o `deploy_stack.yml` |

---

## Diagrama Completo

```
        feature/booking-service
        │
main ───┤── commit ── commit ── PR ──[CI pasa]──[revisión]── merge ──► main
        │                                                               │
        │                                                               ▼
        │                                                     deploy_apps.yml
        │                                                     (manual, develop)
        │
        feature/enhance-ci-cd
        │
main ───┤── commit ── PR ──[CI pasa]──[revisión]── merge ──► main
```

---

## Buenas Prácticas

- **Ramas de corta vida**: una rama de feature no debería vivir más de un par de días. Ramas largas acumulan conflictos y dificultan la revisión.
- **Un propósito por rama**: cada rama resuelve una sola cosa. Mezclar una nueva feature con un refactor en la misma rama hace las revisiones más difíciles.
- **`main` siempre verde**: si el pipeline de CI en `main` falla (por un merge incorrecto u otro motivo), tiene prioridad máxima corregirlo antes de continuar con otras features.
- **No commitear secretos**: las credenciales van en GitHub Secrets o AWS SSM, nunca en el repositorio. El pipeline falla si detecta esto.
