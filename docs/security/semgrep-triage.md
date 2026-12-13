# Triagem Semgrep — datacosmos-br/cosmos-rpms

Gerado do dump da plataforma Semgrep (deployment `datacosmos`, 2026-08-06).

Bead: `ai-hub-t2m8.5`

## Resumo

**22 findings** — high 0, medium 22, low 0
Confiança: high 22, medium 0, low 0

| regra | achados |
|---|---|
| `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag` | 22 |

## Como usar

Cada finding traz a **mensagem completa da regra** (o Semgrep descreve o problema e frequentemente o fix), o **código real** (linha `>>>`), classe de vulnerabilidade, CWE/OWASP.
**Decisão**: `corrigir` / `falso-positivo` (`nosemgrep` ou `.semgrepignore` com justificativa) / `risco-aceito`. Priorizar high com confidence=high.

## Findings

### 1 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:36`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
       32      runs-on: ubuntu-latest
       33      outputs:
       34        matrix: ${{ steps.gen.outputs.matrix }}
       35      steps:
>>>    36        - uses: actions/checkout@v4
       37        - name: Generate build matrix from specs/*/package.yaml
       38          id: gen
       39          env:
       40            ONLY_PKG: ${{ github.event.inputs.package }}
```

**Decisão**: 

### 2 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:36`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
       32      runs-on: ubuntu-latest
       33      outputs:
       34        matrix: ${{ steps.gen.outputs.matrix }}
       35      steps:
>>>    36        - uses: actions/checkout@v4
       37        - name: Generate build matrix from specs/*/package.yaml
       38          id: gen
       39          env:
       40            ONLY_PKG: ${{ github.event.inputs.package }}
```

**Decisão**: 

### 3 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:74`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
       70      # design (build-rpm.sh "best-effort, fails fast"). Mark only that leg non-fatal so the
       71      # workflow stays green — the release job already publishes whatever arches succeeded.
       72      continue-on-error: ${{ matrix.arch == 'aarch64' && matrix.mirror != '' }}
       73      steps:
>>>    74        - uses: actions/checkout@v4
       75  
       76        - name: Free disk space
       77          run: |
       78            sudo rm -rf /usr/share/dotnet /usr/local/lib/android /opt/ghc /opt/hostedtoolcache/CodeQL || true
```

**Decisão**: 

### 4 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:74`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
       70      # design (build-rpm.sh "best-effort, fails fast"). Mark only that leg non-fatal so the
       71      # workflow stays green — the release job already publishes whatever arches succeeded.
       72      continue-on-error: ${{ matrix.arch == 'aarch64' && matrix.mirror != '' }}
       73      steps:
>>>    74        - uses: actions/checkout@v4
       75  
       76        - name: Free disk space
       77          run: |
       78            sudo rm -rf /usr/share/dotnet /usr/local/lib/android /opt/ghc /opt/hostedtoolcache/CodeQL || true
```

**Decisão**: 

### 5 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:97`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
       93              -e GITHUB_TOKEN \
       94              cosmos-rpms-builder
       95  
       96        - name: Read RPM signing key from Vault (GitHub OIDC)
>>>    97          uses: hashicorp/vault-action@v3
       98          with:
       99            url: ${{ env.VAULT_ADDR }}
      100            method: jwt
      101            path: jwt-github
```

**Decisão**: 

### 6 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:97`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
       93              -e GITHUB_TOKEN \
       94              cosmos-rpms-builder
       95  
       96        - name: Read RPM signing key from Vault (GitHub OIDC)
>>>    97          uses: hashicorp/vault-action@v3
       98          with:
       99            url: ${{ env.VAULT_ADDR }}
      100            method: jwt
      101            path: jwt-github
```

**Decisão**: 

### 7 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:117`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
      113              -e GPG_PRIVATE_KEY -e GPG_KEY_NAME \
      114              --entrypoint /bin/bash cosmos-rpms-builder -c 'bash /scripts/sign-rpm.sh /out/*.rpm'
      115  
      116        - name: Upload signed RPMs
>>>   117          uses: actions/upload-artifact@v4
      118          with:
      119            name: rpms-${{ matrix.pkg }}-${{ matrix.version }}-${{ matrix.arch }}
      120            path: out/*.rpm
      121            retention-days: 3
```

**Decisão**: 

### 8 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:117`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
      113              -e GPG_PRIVATE_KEY -e GPG_KEY_NAME \
      114              --entrypoint /bin/bash cosmos-rpms-builder -c 'bash /scripts/sign-rpm.sh /out/*.rpm'
      115  
      116        - name: Upload signed RPMs
>>>   117          uses: actions/upload-artifact@v4
      118          with:
      119            name: rpms-${{ matrix.pkg }}-${{ matrix.version }}-${{ matrix.arch }}
      120            path: out/*.rpm
      121            retention-days: 3
```

**Decisão**: 

### 9 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:129`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
      125      # publish whatever arches succeeded (e.g. x86_64) even if another (aarch64, el8-unsupported) failed.
      126      if: ${{ !cancelled() }}
      127      runs-on: ubuntu-latest
      128      steps:
>>>   129        - uses: actions/checkout@v4
      130        - uses: actions/download-artifact@v4
      131          with: { path: dist, pattern: 'rpms-*', merge-multiple: true }
      132        - name: Create/update GitHub Release (tag = main package NVR)
      133          env:
```

**Decisão**: 

### 10 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:129`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
      125      # publish whatever arches succeeded (e.g. x86_64) even if another (aarch64, el8-unsupported) failed.
      126      if: ${{ !cancelled() }}
      127      runs-on: ubuntu-latest
      128      steps:
>>>   129        - uses: actions/checkout@v4
      130        - uses: actions/download-artifact@v4
      131          with: { path: dist, pattern: 'rpms-*', merge-multiple: true }
      132        - name: Create/update GitHub Release (tag = main package NVR)
      133          env:
```

**Decisão**: 

### 11 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:130`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
      126      if: ${{ !cancelled() }}
      127      runs-on: ubuntu-latest
      128      steps:
      129        - uses: actions/checkout@v4
>>>   130        - uses: actions/download-artifact@v4
      131          with: { path: dist, pattern: 'rpms-*', merge-multiple: true }
      132        - name: Create/update GitHub Release (tag = main package NVR)
      133          env:
      134            GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

**Decisão**: 

### 12 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:130`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
      126      if: ${{ !cancelled() }}
      127      runs-on: ubuntu-latest
      128      steps:
      129        - uses: actions/checkout@v4
>>>   130        - uses: actions/download-artifact@v4
      131          with: { path: dist, pattern: 'rpms-*', merge-multiple: true }
      132        - name: Create/update GitHub Release (tag = main package NVR)
      133          env:
      134            GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

**Decisão**: 

### 13 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:149`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
      145      needs: release
      146      if: ${{ !cancelled() && needs.release.result == 'success' }}
      147      runs-on: ubuntu-latest
      148      steps:
>>>   149        - uses: actions/checkout@v4
      150        - uses: actions/download-artifact@v4
      151          with: { path: dist, pattern: 'rpms-*', merge-multiple: true }
      152        - name: Install tooling
      153          run: sudo apt-get update -y >/dev/null && sudo apt-get install -y createrepo-c rpm gnupg2 >/dev/null
```

**Decisão**: 

### 14 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:149`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
      145      needs: release
      146      if: ${{ !cancelled() && needs.release.result == 'success' }}
      147      runs-on: ubuntu-latest
      148      steps:
>>>   149        - uses: actions/checkout@v4
      150        - uses: actions/download-artifact@v4
      151          with: { path: dist, pattern: 'rpms-*', merge-multiple: true }
      152        - name: Install tooling
      153          run: sudo apt-get update -y >/dev/null && sudo apt-get install -y createrepo-c rpm gnupg2 >/dev/null
```

**Decisão**: 

### 15 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:150`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
      146      if: ${{ !cancelled() && needs.release.result == 'success' }}
      147      runs-on: ubuntu-latest
      148      steps:
      149        - uses: actions/checkout@v4
>>>   150        - uses: actions/download-artifact@v4
      151          with: { path: dist, pattern: 'rpms-*', merge-multiple: true }
      152        - name: Install tooling
      153          run: sudo apt-get update -y >/dev/null && sudo apt-get install -y createrepo-c rpm gnupg2 >/dev/null
      154        - name: Read signing key from Vault (to sign repomd)
```

**Decisão**: 

### 16 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:150`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
      146      if: ${{ !cancelled() && needs.release.result == 'success' }}
      147      runs-on: ubuntu-latest
      148      steps:
      149        - uses: actions/checkout@v4
>>>   150        - uses: actions/download-artifact@v4
      151          with: { path: dist, pattern: 'rpms-*', merge-multiple: true }
      152        - name: Install tooling
      153          run: sudo apt-get update -y >/dev/null && sudo apt-get install -y createrepo-c rpm gnupg2 >/dev/null
      154        - name: Read signing key from Vault (to sign repomd)
```

**Decisão**: 

### 17 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:155`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
      151          with: { path: dist, pattern: 'rpms-*', merge-multiple: true }
      152        - name: Install tooling
      153          run: sudo apt-get update -y >/dev/null && sudo apt-get install -y createrepo-c rpm gnupg2 >/dev/null
      154        - name: Read signing key from Vault (to sign repomd)
>>>   155          uses: hashicorp/vault-action@v3
      156          with:
      157            url: ${{ env.VAULT_ADDR }}
      158            method: jwt
      159            path: jwt-github
```

**Decisão**: 

### 18 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:155`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
      151          with: { path: dist, pattern: 'rpms-*', merge-multiple: true }
      152        - name: Install tooling
      153          run: sudo apt-get update -y >/dev/null && sudo apt-get install -y createrepo-c rpm gnupg2 >/dev/null
      154        - name: Read signing key from Vault (to sign repomd)
>>>   155          uses: hashicorp/vault-action@v3
      156          with:
      157            url: ${{ env.VAULT_ADDR }}
      158            method: jwt
      159            path: jwt-github
```

**Decisão**: 

### 19 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:168`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
      164              secret/data/datacosmos/global/system/rpm-signing private | GPG_PRIVATE_KEY
      165        - name: Build public repo tree
      166          run: RPMS_DIR=dist SITE=public EL=el8 bash scripts/make-repo.sh
      167        - name: Upload Pages artifact
>>>   168          uses: actions/upload-pages-artifact@v3
      169          with: { path: public }
      170        - name: Deploy to GitHub Pages
      171          uses: actions/deploy-pages@v4
```

**Decisão**: 

### 20 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:168`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
      164              secret/data/datacosmos/global/system/rpm-signing private | GPG_PRIVATE_KEY
      165        - name: Build public repo tree
      166          run: RPMS_DIR=dist SITE=public EL=el8 bash scripts/make-repo.sh
      167        - name: Upload Pages artifact
>>>   168          uses: actions/upload-pages-artifact@v3
      169          with: { path: public }
      170        - name: Deploy to GitHub Pages
      171          uses: actions/deploy-pages@v4
```

**Decisão**: 

### 21 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:171`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
      167        - name: Upload Pages artifact
      168          uses: actions/upload-pages-artifact@v3
      169          with: { path: public }
      170        - name: Deploy to GitHub Pages
>>>   171          uses: actions/deploy-pages@v4
```

**Decisão**: 

### 22 · 🟡 MEDIUM · conf high · `yaml.github-actions.security.github-actions-mutable-action-tag.github-actions-mutable-action-tag`
**Classe**: Cryptographic Issues, Other · **Local**: `.github/workflows/build.yml:171`

> GitHub Actions step uses a mutable tag or branch reference. Tags and branch names can be silently repointed by the action owner, enabling supply-chain attacks — as seen in the trivy-action and kics-github-action compromises. Pin the reference to a full 40-character commit SHA instead, e.g. `uses: actions/checkout@8ade135a41bc03ea155e62e844d188df1ea18608`.

```yaml
      167        - name: Upload Pages artifact
      168          uses: actions/upload-pages-artifact@v3
      169          with: { path: public }
      170        - name: Deploy to GitHub Pages
>>>   171          uses: actions/deploy-pages@v4
```

**Decisão**: 

