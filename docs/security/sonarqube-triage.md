# Triagem SonarCloud — datacosmos-br/cosmos-rpms

Gerado do dump da plataforma SonarCloud (2026-08-06).

Bead: `ai-hub-31k0.2`

## Resumo

**23 issues** — BLOCKER 0, CRITICAL 1, MAJOR 22, MINOR 0
Tipos: VULNERABILITY 9, BUG 0, CODE_SMELL 14 · **Debt total: 229min**

| regra | issues |
|---|---|
| `shelldre:S7688` | 12 |
| `shell:S6506` | 4 |
| `githubactions:S8233` | 3 |
| `githubactions:S7637` | 2 |
| `shelldre:S131` | 1 |
| `shelldre:S7679` | 1 |

## Como usar

Cada issue traz a **mensagem do SonarQube** (descreve o problema e o impacto), o **código real** (linha `>>>`), o tipo e o effort estimado.
**Decisão**: `corrigir` / `falso-positivo` (marcar na plataforma com justificativa) / `risco-aceito`. Ordem: BLOCKER → CRITICAL → VULNERABILITY → MAJOR. CODE_SMELL em volume pede correção de padrão.

## Issues

### 1 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `scripts/make-repo.sh:21` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
       17  # place each RPM under <el>/<arch>/ by its arch
       18  for r in "$RPMS_DIR"/*.rpm; do
       19    [ -e "$r" ] || continue
       20    a="$(rpm -qp --qf '%{ARCH}\n' "$r" 2>/dev/null)"
>>>    21    case "$a" in noarch) a="x86_64";; esac   # noarch goes to every arch tree; keep simple -> x86_64
       22    mkdir -p "$SITE/$EL/$a"
       23    cp -f "$r" "$SITE/$EL/$a/"
       24  done
       25  
```

**Decisão**: 

### 2 · 🟡 MAJOR · VULNERABILITY · `githubactions:S8233`
**Local**: `.github/workflows/build.yml:23` · **Effort**: 5min

> Move this write permission from workflow level to job level.

```yaml
       19          description: version (default from package.yaml)
       20          required: false
       21  
       22  permissions:
>>>    23    contents: write      # create GitHub Releases
       24    pages: write         # deploy Pages
       25    id-token: write      # GitHub OIDC -> Vault AND Pages deploy
       26  
       27  env:
```

**Decisão**: 

### 3 · 🟡 MAJOR · VULNERABILITY · `githubactions:S8233`
**Local**: `.github/workflows/build.yml:24` · **Effort**: 5min

> Move this write permission from workflow level to job level.

```yaml
       20          required: false
       21  
       22  permissions:
       23    contents: write      # create GitHub Releases
>>>    24    pages: write         # deploy Pages
       25    id-token: write      # GitHub OIDC -> Vault AND Pages deploy
       26  
       27  env:
       28    VAULT_ADDR: https://vault.datacosmos.com.br
```

**Decisão**: 

### 4 · 🟡 MAJOR · VULNERABILITY · `githubactions:S8233`
**Local**: `.github/workflows/build.yml:25` · **Effort**: 5min

> Move this write permission from workflow level to job level.

```yaml
       21  
       22  permissions:
       23    contents: write      # create GitHub Releases
       24    pages: write         # deploy Pages
>>>    25    id-token: write      # GitHub OIDC -> Vault AND Pages deploy
       26  
       27  env:
       28    VAULT_ADDR: https://vault.datacosmos.com.br
       29  
```

**Decisão**: 

### 5 · 🟡 MAJOR · VULNERABILITY · `githubactions:S7637`
**Local**: `.github/workflows/build.yml:97` · **Effort**: 30min

> Use full commit SHA hash for this dependency.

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

### 6 · 🟡 MAJOR · VULNERABILITY · `githubactions:S7637`
**Local**: `.github/workflows/build.yml:155` · **Effort**: 30min

> Use full commit SHA hash for this dependency.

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

### 7 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7688`
**Local**: `scripts/build-rpm.sh:23` · **Effort**: 2min

> Use '[[' instead of '[' for conditional tests. The '[[' construct is safer and more feature-rich.

```bash
       19  SPEC_REF="${SPEC_REF:-b2af198041d1b7c74e7669dc4ffc03ac1f3a946c}"   # el8 kernel-ml @ 6.12.11 (last 6.12)
       20  RAW="https://raw.githubusercontent.com/elrepo/kernel/${SPEC_REF}"
       21  SERIES="v$(printf '%s' "$VERSION" | cut -d. -f1).x"
       22  
>>>    23  [ "$PKG" = "kernel-ml" ] || { echo "build-rpm: unknown PKG '$PKG'"; exit 2; }
       24  echo "== cosmos-rpms build: PKG=$PKG VERSION=$VERSION ARCH=$ARCH EL=$EL DIST=$DIST =="
       25  
       26  work="$(mktemp -d)"; cd "$work"
       27  mkdir -p "$OUT" ~/rpmbuild/SOURCES ~/rpmbuild/SPECS
```

**Decisão**: 

### 8 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7688`
**Local**: `scripts/build-rpm.sh:33` · **Effort**: 2min

> Use '[[' instead of '[' for conditional tests. The '[[' construct is safer and more feature-rich.

```bash
       29  # --- MIRROR fast-path (ADR-087): if MIRROR_BASE is set, fetch the OFFICIAL elrepo-built RPMs from the
       30  # deep archive instead of compiling from source. Authenticity is guaranteed by elrepo's GPG signature
       31  # (verified here, transport-independent); the workflow then RE-SIGNS with the Datacosmos key. Minutes,
       32  # not ~90min. elrepo el8 is x86_64-only, so aarch64 will 404 here (best-effort, fails fast). ---
>>>    33  if [ -n "${MIRROR_BASE:-}" ]; then
       34    echo "== MIRROR mode: ${MIRROR_BASE} =="
       35    for p in kernel-ml kernel-ml-core kernel-ml-modules; do
       36      curl -fsSLO "${MIRROR_BASE}/${p}-${VERSION}-1.${EL}.elrepo.${ARCH}.rpm"
       37    done
```

**Decisão**: 

### 9 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7688`
**Local**: `scripts/build-rpm.sh:46` · **Effort**: 2min

> Use '[[' instead of '[' for conditional tests. The '[[' construct is safer and more feature-rich.

```bash
       42    #  2. SHA-256 pin against the checked-in manifest (catches a swapped/tampered mirror byte-for-byte).
       43    # Then the workflow re-signs with the Datacosmos key (the cluster's trust anchor, gpgcheck=1).
       44    CHECKSUMS="${CHECKSUMS:-/specs/${PKG}/checksums-${EL}.sha256}"
       45    KEYDIR="${KEYDIR:-/specs/${PKG}/keys}"
>>>    46    [ -f "$CHECKSUMS" ] || { echo "FATAL: checksum manifest ${CHECKSUMS} missing"; exit 1; }
       47    sha256sum -c --ignore-missing "$CHECKSUMS" || { echo "FATAL: SHA-256 mismatch vs ${CHECKSUMS} — tampered mirror"; exit 1; }
       48    imported=0
       49    for k in "$KEYDIR"/RPM-GPG-KEY*; do [ -f "$k" ] || continue; rpm --import "$k"; imported=$((imported+1)); done
       50    [ "$imported" -gt 0 ] || { echo "FATAL: no elrepo keys imported from ${KEYDIR} — cannot verify"; exit 1; }
```

**Decisão**: 

### 10 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7688`
**Local**: `scripts/build-rpm.sh:49` · **Effort**: 2min

> Use '[[' instead of '[' for conditional tests. The '[[' construct is safer and more feature-rich.

```bash
       45    KEYDIR="${KEYDIR:-/specs/${PKG}/keys}"
       46    [ -f "$CHECKSUMS" ] || { echo "FATAL: checksum manifest ${CHECKSUMS} missing"; exit 1; }
       47    sha256sum -c --ignore-missing "$CHECKSUMS" || { echo "FATAL: SHA-256 mismatch vs ${CHECKSUMS} — tampered mirror"; exit 1; }
       48    imported=0
>>>    49    for k in "$KEYDIR"/RPM-GPG-KEY*; do [ -f "$k" ] || continue; rpm --import "$k"; imported=$((imported+1)); done
       50    [ "$imported" -gt 0 ] || { echo "FATAL: no elrepo keys imported from ${KEYDIR} — cannot verify"; exit 1; }
       51    for r in kernel-ml*-"${VERSION}"-1."${EL}".elrepo."${ARCH}".rpm; do
       52      out="$(LC_ALL=C rpm -Kv "$r" 2>&1)" || { echo "FATAL: rpm -K errored for $r"; echo "$out"; exit 1; }
       53      echo "$out" | grep -qE 'NOKEY|NOT OK|MISSING KEYS' && { echo "FATAL: $r failed elrepo GPG verify:"; echo "$out"; exit 1; }
```

**Decisão**: 

### 11 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7688`
**Local**: `scripts/build-rpm.sh:50` · **Effort**: 2min

> Use '[[' instead of '[' for conditional tests. The '[[' construct is safer and more feature-rich.

```bash
       46    [ -f "$CHECKSUMS" ] || { echo "FATAL: checksum manifest ${CHECKSUMS} missing"; exit 1; }
       47    sha256sum -c --ignore-missing "$CHECKSUMS" || { echo "FATAL: SHA-256 mismatch vs ${CHECKSUMS} — tampered mirror"; exit 1; }
       48    imported=0
       49    for k in "$KEYDIR"/RPM-GPG-KEY*; do [ -f "$k" ] || continue; rpm --import "$k"; imported=$((imported+1)); done
>>>    50    [ "$imported" -gt 0 ] || { echo "FATAL: no elrepo keys imported from ${KEYDIR} — cannot verify"; exit 1; }
       51    for r in kernel-ml*-"${VERSION}"-1."${EL}".elrepo."${ARCH}".rpm; do
       52      out="$(LC_ALL=C rpm -Kv "$r" 2>&1)" || { echo "FATAL: rpm -K errored for $r"; echo "$out"; exit 1; }
       53      echo "$out" | grep -qE 'NOKEY|NOT OK|MISSING KEYS' && { echo "FATAL: $r failed elrepo GPG verify:"; echo "$out"; exit 1; }
       54      echo "$out" | grep -qE '(RSA|DSA)/SHA[0-9]+ Signature.*: OK' || { echo "FATAL: no good elrepo signature line for $r:"; echo "$out"; exit 1; }
```

**Decisão**: 

### 12 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `scripts/build-rpm.sh:66` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       62  
       63  # 1) elrepo spec + donor config — discovered dynamically (elrepo bumps versions/filenames over time).
       64  #    Build spec = el8 kernel-ml spec. Donor config: el8 has x86_64 only; aarch64 lives in el9.
       65  API="https://api.github.com/repos/elrepo/kernel/contents"
>>>    66  ghls() { curl -fsSL ${GITHUB_TOKEN:+-H "Authorization: Bearer ${GITHUB_TOKEN}"} "$1&ref=${SPEC_REF}" | grep -oE '"name":[[:space:]]*"[^"]+"' | sed -E 's/.*"([^"]+)"$/\1/'; }
       67  case "$ARCH" in
       68    x86_64)  cfg_el="$EL" ;;
       69    aarch64) cfg_el="el9" ;;   # el8 has no aarch64 config -> el9 donor
       70    *) echo "unsupported ARCH $ARCH"; exit 2 ;;
```

**Decisão**: 

### 13 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7688`
**Local**: `scripts/build-rpm.sh:74` · **Effort**: 2min

> Use '[[' instead of '[' for conditional tests. The '[[' construct is safer and more feature-rich.

```bash
       70    *) echo "unsupported ARCH $ARCH"; exit 2 ;;
       71  esac
       72  spec_name="$(ghls "${API}/kernel-ml/${EL}?" | grep -E '^kernel-ml-[0-9.]+\.spec$' | sort -V | tail -1)"
       73  donor_name="$(ghls "${API}/kernel-ml/${cfg_el}?" | grep -E "^config-[0-9.]+-${ARCH}$" | sort -V | tail -1)"
>>>    74  [ -n "$spec_name" ] && [ -n "$donor_name" ] || { echo "FATAL: could not discover spec ($spec_name) / config ($donor_name)"; exit 1; }
       75  echo "spec=${spec_name} donor=${cfg_el}/${donor_name}"
       76  curl -fsSL "${RAW}/kernel-ml/${EL}/${spec_name}" -o ~/rpmbuild/SPECS/kernel-ml.spec
       77  curl -fsSL "${RAW}/kernel-ml/${cfg_el}/${donor_name}" -o donor.config
       78  
```

**Decisão**: 

### 14 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7688`
**Local**: `scripts/build-rpm.sh:74` · **Effort**: 2min

> Use '[[' instead of '[' for conditional tests. The '[[' construct is safer and more feature-rich.

```bash
       70    *) echo "unsupported ARCH $ARCH"; exit 2 ;;
       71  esac
       72  spec_name="$(ghls "${API}/kernel-ml/${EL}?" | grep -E '^kernel-ml-[0-9.]+\.spec$' | sort -V | tail -1)"
       73  donor_name="$(ghls "${API}/kernel-ml/${cfg_el}?" | grep -E "^config-[0-9.]+-${ARCH}$" | sort -V | tail -1)"
>>>    74  [ -n "$spec_name" ] && [ -n "$donor_name" ] || { echo "FATAL: could not discover spec ($spec_name) / config ($donor_name)"; exit 1; }
       75  echo "spec=${spec_name} donor=${cfg_el}/${donor_name}"
       76  curl -fsSL "${RAW}/kernel-ml/${EL}/${spec_name}" -o ~/rpmbuild/SPECS/kernel-ml.spec
       77  curl -fsSL "${RAW}/kernel-ml/${cfg_el}/${donor_name}" -o donor.config
       78  
```

**Decisão**: 

### 15 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `scripts/build-rpm.sh:76` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
       72  spec_name="$(ghls "${API}/kernel-ml/${EL}?" | grep -E '^kernel-ml-[0-9.]+\.spec$' | sort -V | tail -1)"
       73  donor_name="$(ghls "${API}/kernel-ml/${cfg_el}?" | grep -E "^config-[0-9.]+-${ARCH}$" | sort -V | tail -1)"
       74  [ -n "$spec_name" ] && [ -n "$donor_name" ] || { echo "FATAL: could not discover spec ($spec_name) / config ($donor_name)"; exit 1; }
       75  echo "spec=${spec_name} donor=${cfg_el}/${donor_name}"
>>>    76  curl -fsSL "${RAW}/kernel-ml/${EL}/${spec_name}" -o ~/rpmbuild/SPECS/kernel-ml.spec
       77  curl -fsSL "${RAW}/kernel-ml/${cfg_el}/${donor_name}" -o donor.config
       78  
       79  # 2) pin the spec to VERSION (elrepo macro %define LKAver) + make the config Source arch-generic
       80  sed -ri "s/^(%define[[:space:]]+LKAver[[:space:]]+).*/\1${VERSION}/" ~/rpmbuild/SPECS/kernel-ml.spec
```

**Decisão**: 

### 16 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `scripts/build-rpm.sh:77` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
       73  donor_name="$(ghls "${API}/kernel-ml/${cfg_el}?" | grep -E "^config-[0-9.]+-${ARCH}$" | sort -V | tail -1)"
       74  [ -n "$spec_name" ] && [ -n "$donor_name" ] || { echo "FATAL: could not discover spec ($spec_name) / config ($donor_name)"; exit 1; }
       75  echo "spec=${spec_name} donor=${cfg_el}/${donor_name}"
       76  curl -fsSL "${RAW}/kernel-ml/${EL}/${spec_name}" -o ~/rpmbuild/SPECS/kernel-ml.spec
>>>    77  curl -fsSL "${RAW}/kernel-ml/${cfg_el}/${donor_name}" -o donor.config
       78  
       79  # 2) pin the spec to VERSION (elrepo macro %define LKAver) + make the config Source arch-generic
       80  sed -ri "s/^(%define[[:space:]]+LKAver[[:space:]]+).*/\1${VERSION}/" ~/rpmbuild/SPECS/kernel-ml.spec
       81  sed -ri "s/^(Source1:[[:space:]]*config-%\{version\}-)x86_64/\1%{_target_cpu}/" ~/rpmbuild/SPECS/kernel-ml.spec
```

**Decisão**: 

### 17 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7688`
**Local**: `scripts/build-rpm.sh:85` · **Effort**: 2min

> Use '[[' instead of '[' for conditional tests. The '[[' construct is safer and more feature-rich.

```bash
       81  sed -ri "s/^(Source1:[[:space:]]*config-%\{version\}-)x86_64/\1%{_target_cpu}/" ~/rpmbuild/SPECS/kernel-ml.spec
       82  # best-effort el8/aarch64: the el8 kernel-ml spec gates a few defines behind %ifarch x86_64, so they are
       83  # undefined on aarch64 and break the parse ("bad %if condition"). elrepo does NOT officially ship el8
       84  # aarch64 kernel-ml; pre-define the safe ones so the spec at least parses + builds. (x86_64 unaffected.)
>>>    85  if [ "$ARCH" = "aarch64" ]; then
       86    sed -i '1i %define zipmodules 0' ~/rpmbuild/SPECS/kernel-ml.spec
       87    sed -i '1i %define with_vdso_install 0' ~/rpmbuild/SPECS/kernel-ml.spec
       88  fi
       89  # The elrepo spec's %prep aborts if `make listnewconfig` finds ANY new option (elrepo hand-maintains
```

**Decisão**: 

### 18 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `scripts/build-rpm.sh:100` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
       96  dnf -y builddep ~/rpmbuild/SPECS/kernel-ml.spec
       97  
       98  # 4) adapt the donor config to the target tree (olddefconfig = non-interactive; the spec's later
       99  #    `make oldconfig` then finds no new symbols and never prompts)
>>>   100  curl -fsSLO "https://cdn.kernel.org/pub/linux/kernel/${SERIES}/linux-${VERSION}.tar.xz"
      101  tar xf "linux-${VERSION}.tar.xz"
      102  cp donor.config "linux-${VERSION}/.config"
      103  make -C "linux-${VERSION}" ARCH="$ARCH" olddefconfig
      104  cp "linux-${VERSION}/.config" ~/rpmbuild/SOURCES/"config-${VERSION}-${ARCH}"
```

**Decisão**: 

### 19 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `scripts/build-rpm.sh:110` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
      106  
      107  # 5) the spec's other Sources (cpupower units, mod-extra, filters, bls) come from elrepo too
      108  for s in cpupower.service cpupower.config mod-extra.sh mod-extra.list mod-extra-blacklist.sh \
      109           filter-x86_64.sh filter-aarch64.sh filter-modules.sh generate_bls_conf.sh; do
>>>   110    curl -fsSL "${RAW}/kernel-ml/${EL}/${s}" -o ~/rpmbuild/SOURCES/"${s}" 2>/dev/null || true
      111  done
      112  
      113  # 6) build binary RPMs for the target arch, forcing the exact dist tag
      114  rpmbuild -bb \
```

**Decisão**: 

### 20 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7688`
**Local**: `scripts/make-repo.sh:19` · **Effort**: 2min

> Use '[[' instead of '[' for conditional tests. The '[[' construct is safer and more feature-rich.

```bash
       15  cp -f "$REPOFILE" "$SITE/cosmos-rpms.repo"
       16  
       17  # place each RPM under <el>/<arch>/ by its arch
       18  for r in "$RPMS_DIR"/*.rpm; do
>>>    19    [ -e "$r" ] || continue
       20    a="$(rpm -qp --qf '%{ARCH}\n' "$r" 2>/dev/null)"
       21    case "$a" in noarch) a="x86_64";; esac   # noarch goes to every arch tree; keep simple -> x86_64
       22    mkdir -p "$SITE/$EL/$a"
       23    cp -f "$r" "$SITE/$EL/$a/"
```

**Decisão**: 

### 21 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7688`
**Local**: `scripts/make-repo.sh:28` · **Effort**: 2min

> Use '[[' instead of '[' for conditional tests. The '[[' construct is safer and more feature-rich.

```bash
       24  done
       25  
       26  # createrepo per arch tree + sign repomd if a key is present
       27  for d in "$SITE/$EL"/*/; do
>>>    28    [ -d "$d" ] || continue
       29    createrepo_c --update "$d"
       30    if [ -n "${GPG_PRIVATE_KEY:-}" ]; then
       31      export GNUPGHOME; GNUPGHOME="$(mktemp -d)"; chmod 700 "$GNUPGHOME"
       32      printf '%s' "$GPG_PRIVATE_KEY" | gpg --batch --import
```

**Decisão**: 

### 22 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7688`
**Local**: `scripts/make-repo.sh:30` · **Effort**: 2min

> Use '[[' instead of '[' for conditional tests. The '[[' construct is safer and more feature-rich.

```bash
       26  # createrepo per arch tree + sign repomd if a key is present
       27  for d in "$SITE/$EL"/*/; do
       28    [ -d "$d" ] || continue
       29    createrepo_c --update "$d"
>>>    30    if [ -n "${GPG_PRIVATE_KEY:-}" ]; then
       31      export GNUPGHOME; GNUPGHOME="$(mktemp -d)"; chmod 700 "$GNUPGHOME"
       32      printf '%s' "$GPG_PRIVATE_KEY" | gpg --batch --import
       33      gpg --batch --yes --pinentry-mode loopback ${GPG_PASSPHRASE:+--passphrase "$GPG_PASSPHRASE"} \
       34          --detach-sign --armor "${d}repodata/repomd.xml"
```

**Decisão**: 

### 23 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7688`
**Local**: `scripts/sign-rpm.sh:9` · **Effort**: 2min

> Use '[[' instead of '[' for conditional tests. The '[[' construct is safer and more feature-rich.

```bash
        5  
        6  : "${GPG_PRIVATE_KEY:?GPG_PRIVATE_KEY (ASCII-armored) required}"
        7  : "${GPG_KEY_NAME:?GPG_KEY_NAME (uid / key id) required}"
        8  PASS="${GPG_PASSPHRASE:-}"
>>>     9  [ "$#" -ge 1 ] || { echo "usage: sign-rpm.sh <rpm>..."; exit 2; }
       10  
       11  export GNUPGHOME; GNUPGHOME="$(mktemp -d)"; chmod 700 "$GNUPGHOME"
       12  printf '%s' "$GPG_PRIVATE_KEY" | gpg --batch --import
       13  # loopback pinentry so rpm --addsign can supply the passphrase non-interactively
```

**Decisão**: 

