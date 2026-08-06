# Triagem SonarCloud — datacosmos-br/cosmos-rpms

Gerado do dump da plataforma SonarCloud (2026-08-06).

Bead de rastreio: `ai-hub-31k0.2`

## Resumo

**23 issues** — BLOCKER 0, CRITICAL 1, MAJOR 22, MINOR 0
Tipos: VULNERABILITY 9, BUG 0, CODE_SMELL 14

| regra | issues |
|---|---|
| `shelldre:S7688` | 12 |
| `shell:S6506` | 4 |
| `githubactions:S8233` | 3 |
| `githubactions:S7637` | 2 |
| `shelldre:S131` | 1 |
| `shelldre:S7679` | 1 |

## Issues

Coluna **Decisão**: `corrigir` / `falso-positivo` / `risco-aceito`.

| # | sev | tipo | regra | componente | linha | Decisão |
|---|---|---|---|---|---|---|
| 1 | CRITICAL | CODE_SMELL | `shelldre:S131` | `scripts/make-repo.sh` | 21 | |
| 2 | MAJOR | VULNERABILITY | `githubactions:S8233` | `.github/workflows/build.yml` | 23 | |
| 3 | MAJOR | VULNERABILITY | `githubactions:S8233` | `.github/workflows/build.yml` | 24 | |
| 4 | MAJOR | VULNERABILITY | `githubactions:S8233` | `.github/workflows/build.yml` | 25 | |
| 5 | MAJOR | VULNERABILITY | `githubactions:S7637` | `.github/workflows/build.yml` | 97 | |
| 6 | MAJOR | VULNERABILITY | `githubactions:S7637` | `.github/workflows/build.yml` | 155 | |
| 7 | MAJOR | CODE_SMELL | `shelldre:S7688` | `scripts/build-rpm.sh` | 23 | |
| 8 | MAJOR | CODE_SMELL | `shelldre:S7688` | `scripts/build-rpm.sh` | 33 | |
| 9 | MAJOR | CODE_SMELL | `shelldre:S7688` | `scripts/build-rpm.sh` | 46 | |
| 10 | MAJOR | CODE_SMELL | `shelldre:S7688` | `scripts/build-rpm.sh` | 49 | |
| 11 | MAJOR | CODE_SMELL | `shelldre:S7688` | `scripts/build-rpm.sh` | 50 | |
| 12 | MAJOR | CODE_SMELL | `shelldre:S7679` | `scripts/build-rpm.sh` | 66 | |
| 13 | MAJOR | CODE_SMELL | `shelldre:S7688` | `scripts/build-rpm.sh` | 74 | |
| 14 | MAJOR | CODE_SMELL | `shelldre:S7688` | `scripts/build-rpm.sh` | 74 | |
| 15 | MAJOR | VULNERABILITY | `shell:S6506` | `scripts/build-rpm.sh` | 76 | |
| 16 | MAJOR | VULNERABILITY | `shell:S6506` | `scripts/build-rpm.sh` | 77 | |
| 17 | MAJOR | CODE_SMELL | `shelldre:S7688` | `scripts/build-rpm.sh` | 85 | |
| 18 | MAJOR | VULNERABILITY | `shell:S6506` | `scripts/build-rpm.sh` | 100 | |
| 19 | MAJOR | VULNERABILITY | `shell:S6506` | `scripts/build-rpm.sh` | 110 | |
| 20 | MAJOR | CODE_SMELL | `shelldre:S7688` | `scripts/make-repo.sh` | 19 | |
| 21 | MAJOR | CODE_SMELL | `shelldre:S7688` | `scripts/make-repo.sh` | 28 | |
| 22 | MAJOR | CODE_SMELL | `shelldre:S7688` | `scripts/make-repo.sh` | 30 | |
| 23 | MAJOR | CODE_SMELL | `shelldre:S7688` | `scripts/sign-rpm.sh` | 9 | |

## Como triar

1. **BLOCKER e CRITICAL primeiro**, e todo VULNERABILITY independente de severidade.
2. Classificar: **corrigir**, **falso-positivo** (marcar na plataforma SonarCloud com justificativa), **risco-aceito** (com prazo).
3. CODE_SMELL em volume alto sugere padrão — corrigir a causa raiz, não issue a issue.

Dados brutos: `~/sonarqube-violations/by-repo/datacosmos-br__cosmos-rpms.json`

