# ci-central

Plantillas corporativas de CI reutilizables (TP integrador, Curso Avanzado de CI/CD).

## Contenido

| Ruta | Qué es |
|---|---|
| `setup-ambiente/action.yml` | Composite action: checkout + `setup-node` + `actions/cache` de `~/.npm` + `npm ci` |
| `.github/workflows/ci-docker.yml` | Workflow reutilizable (`workflow_call`): tests, build local, Trivy, publicación en GHCR |

## Flujo del workflow reutilizable

1. **Preparar ambiente** (composite action, con caché de npm) y correr tests.
2. **Build local** con `load: true` (no se publica).
3. **Trivy** con `severity: CRITICAL` y `exit-code: 1`: si hay CVEs críticos (con fix disponible) el pipeline falla y no se publica nada.
4. **Publicación** en GHCR con tags dinámicos: `sha-<corto>`, `<sha completo>` y `latest` (solo rama por defecto), más labels OCI (`org.opencontainers.image.revision`, etc.).

## Uso desde un microservicio

```yaml
jobs:
  ci:
    permissions:
      contents: read
      packages: write
    uses: maltamiranda-strix/ci-central/.github/workflows/ci-docker.yml@v1
    with:
      image-name: ${{ github.repository }}
```

### Inputs

| Input | Req. | Default | Descripción |
|---|---|---|---|
| `image-name` | sí | | Nombre de imagen sin registro (`owner/repo`) |
| `node-version` | no | `20` | Versión de Node |
| `working-directory` | no | `.` | Carpeta del `package.json` |
| `context` | no | `.` | Contexto de build Docker |

Usa `GITHUB_TOKEN` (con `packages: write` otorgado por el llamador), no requiere secretos adicionales.

### Versionado

Los consumidores referencian `@v1`. Los cambios compatibles se publican moviendo el tag `v1`.
