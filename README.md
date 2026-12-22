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
4. **Publicación** (solo si `publish: true`) en GHCR con tags dinámicos: `sha-<corto>`, `<sha completo>` y `latest` (solo rama por defecto), más labels OCI (`org.opencontainers.image.revision`, etc.) y una attestation de procedencia firmada (`actions/attest`).

## Uso desde un microservicio

```yaml
jobs:
  ci:
    permissions:
      contents: read
      packages: write
      attestations: write
      id-token: write
    uses: maltamiranda-strix/ci-central/.github/workflows/ci-docker.yml@v1
    with:
      image-name: ${{ github.repository }}
      publish: ${{ github.event_name == 'push' }}
```

### Inputs

| Input | Req. | Default | Descripción |
|---|---|---|---|
| `image-name` | sí | | Nombre de imagen sin registro (`owner/repo`) |
| `publish` | no | `true` | Publicar en GHCR (usar `false` en PRs) |
| `node-version` | no | `26` | Versión de Node |
| `working-directory` | no | `.` | Carpeta del `package.json` |
| `context` | no | `.` | Contexto de build Docker |

Usa `GITHUB_TOKEN`, sin secretos adicionales. El llamador debe otorgar los permisos de arriba: un workflow reutilizable solo puede mantener o reducir los permisos del llamador.

## Buenas prácticas aplicadas

Según [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use) y [Reuse workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows):

- Actions de terceros fijadas por SHA completo (con comentario de versión para Dependabot).
- `permissions: {}` a nivel workflow y permisos mínimos por job.
- Inputs usados en scripts vía variables de entorno y validados (mitiga script injection).
- `persist-credentials: false` en el checkout.
- `timeout-minutes` en el job.
- Dependabot para mantener las actions actualizadas y `CODEOWNERS` sobre las plantillas.
- Attestation de procedencia de la imagen publicada.

### Versionado

Los consumidores referencian `@v1`. Los cambios compatibles se publican moviendo el tag `v1`.

## Documentación

Arquitectura, decisiones de diseño, evidencias y referencias: [docs/arquitectura-ci-centralizada.pdf](docs/arquitectura-ci-centralizada.pdf).
