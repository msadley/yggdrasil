# Minecraft Java (`1.20.1` Fabric) — Runbook de Deploy (`yggdrasil`)

Este diretório provisiona o servidor dedicado **Manicadissimos (Fabric `1.20.1`, Loader `0.20.1`)** no nó ARM64 `yggdrasil`, com:
- **Voxy LOD Server em ARM64:** `initContainer` (`install-arm64-natives`) baixa automaticamente as bibliotecas `.so` `linux-arm64` (`lwjgl`, `lwjgl-lmdb`, `lwjgl-zstd`, `rocksdbjni`) para `/data/natives-arm64`.
- **EasyAuth (`server-only`):** já incluído na pasta `1.20.1-Server/minecraft/mods` porque `ONLINE_MODE=FALSE`.
- **Backup automático no Google Drive:** sidecar `itzg/mc-backup` via `rclone` a cada `12h`, mantendo os últimos `10` backups (enviando excedentes para a Lixeira do Drive) e excluindo `mods/`, `libraries/`, caches e `lodserver1201`.

---

## Passo 1 — Gerar o `rclone.conf` (Google Drive pessoal)

No seu PC (com o `rclone` instalado — ex.: `winget install Rclone.Rclone`):

```powershell
rclone config
```

1. Escolha `n` (**New remote**) e dê o nome **`gdrive`** (precisa bater exatamente com `RCLONE_REMOTE: "gdrive"`).
2. Em `Storage`, escolha **`drive`** (**Google Drive**).
3. Em `client_id` e `client_secret`: deixe **em branco** (pressione Enter) para usar o client oficial do rclone — **não** use um app próprio em modo "Testing" do Google Cloud, senão o token expira a cada 7 dias.
4. Em `scope`, escolha `1` (acesso completo aos arquivos/pastas criados ou existentes, incluindo `minecraft-yggdrasil-backups`).
5. Conclua o login no navegador (`y` em autoconfig).
6. Confira onde o arquivo foi salvo com `rclone config file`.

---

## Passo 2 — Criar o `SealedSecret` (`minecraft-java-secrets`)

O pod espera o Secret `minecraft-java-secrets` no namespace `minecraft-java` com duas chaves: `RCON_PASSWORD` e `rclone.conf`.

Com o `kubectl` apontando para o cluster `yggdrasil` e `kubeseal` instalado:

```powershell
$RCON_PASS = "TROQUE-POR-UMA-SENHA-FORTE"
$RCLONE_CONF = (rclone config file | Select-Object -Last 1).Trim()

kubectl create namespace minecraft-java --dry-run=client -o yaml | kubectl apply -f -

kubectl -n minecraft-java create secret generic minecraft-java-secrets `
  --from-literal=RCON_PASSWORD="$RCON_PASS" `
  --from-file=rclone.conf="$RCLONE_CONF" `
  --dry-run=client -o yaml | kubeseal -o yaml > apps/minecraft-java/sealedsecret-minecraft.yaml
```

*(Depois de gerar `apps/minecraft-java/sealedsecret-minecraft.yaml`, você pode adicioná-lo e fazer commit junto com os demais manifestos.)*

---

## Passo 3 — Liberar portas no Firewall externo (Cloud / Security List)

O `initContainer` já libera as portas no UFW local do nó. No firewall externo (ex.: OCI Security List / NSG), libere:
- **`25565 / TCP`** — Minecraft Java
- **`24454 / UDP`** — Simple Voice Chat

---

## Passo 4 — Aplicar pelo FluxCD e Enviar `mods/` + `config/` para o PVC

1. Faça `git add`, `git commit` e `git push` no repositório `yggdrasil` (ou aguarde o Flux reconciliar `kustomizations/minecraft-java.yaml`).
2. Aguarde o pod `mc-java-0` criar o PVC `/data`.
3. Copie os `108` mods e as configs da pasta local `C:\Users\Adley\AppData\Roaming\PrismLauncher\instances\1.20.1-Server\minecraft\` para o PVC:

```powershell
$SERVER_DIR = "C:\Users\Adley\AppData\Roaming\PrismLauncher\instances\1.20.1-Server\minecraft"
kubectl -n minecraft-java cp "$SERVER_DIR\mods" mc-java-0:/data/mods -c main
kubectl -n minecraft-java cp "$SERVER_DIR\config" mc-java-0:/data/config -c main
```

4. Reinicie o `StatefulSet` para carregar os mods enviados:

```powershell
kubectl -n minecraft-java rollout restart sts/mc-java
kubectl -n minecraft-java logs -f mc-java-0 -c main
```

---

## Passo 5 — Pré-geração do Mundo + Cache do Voxy (via RCON)

Como o PVC inicial é de `10Gi`, comece com um raio seguro (`1500` blocos) e monitore o espaço livre:

```powershell
kubectl -n minecraft-java exec -it mc-java-0 -c main -- rcon-cli
```

Dentro do console RCON:
```text
chunky shape circle
chunky radius 1500
chunky start
```

Quando o `Chunky` concluir, gere o cache do Voxy LOD Server e verifique o disco:
```text
lodserver import all
lodserver status
```

Checar espaço no PVC:
```powershell
kubectl -n minecraft-java exec mc-java-0 -c main -- df -h /data
```
