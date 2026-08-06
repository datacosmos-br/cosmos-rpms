# Triagem Semgrep — datacosmos-br/cosmos-rpms

Gerado do dump da plataforma Semgrep (deployment `datacosmos`, 2026-08-06).

Bead de rastreio: `ai-hub-t2m8.5`

## Resumo

**22 findings** — high 0, medium 22, low 0
Confiança: high 22, medium 0, low 0

| regra | achados |
|---|---|
| `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag` | 22 |

## Findings

Coluna **Decisão** a preencher: `corrigir` / `falso-positivo` / `risco-aceito`.

| # | sev | conf | regra | arquivo | linha | Decisão |
|---|---|---|---|---|---|---|
| 1 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 36 | |
| 2 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 36 | |
| 3 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 74 | |
| 4 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 74 | |
| 5 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 97 | |
| 6 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 97 | |
| 7 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 117 | |
| 8 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 117 | |
| 9 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 129 | |
| 10 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 129 | |
| 11 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 130 | |
| 12 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 130 | |
| 13 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 149 | |
| 14 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 149 | |
| 15 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 150 | |
| 16 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 150 | |
| 17 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 155 | |
| 18 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 155 | |
| 19 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 168 | |
| 20 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 168 | |
| 21 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 171 | |
| 22 | medium | high | `github-actions-mutable-action-tag` | `.github/workflows/build.yml` | 171 | |

## Como triar

1. Abrir `arquivo:linha` e seguir o fluxo até o sink.
2. Classificar: **corrigir** (entrada externa alcança o sink), **falso-positivo** (registrar via `nosemgrep` ou `.semgrepignore` com justificativa), **risco-aceito** (com prazo de revisão).
3. Priorizar findings high com confidence=high.

Dados brutos: `~/semgrep-violations/by-repo/datacosmos-br__cosmos-rpms.json`

