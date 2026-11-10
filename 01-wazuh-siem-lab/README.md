# Wazuh SIEM Home Lab

A home Security Operations (SOC) lab built on an Apple Silicon (M4) Mac with Docker Desktop.
Goal: collect logs from lab machines, detect attacks, and investigate alerts the way a SOC analyst does.

**Stack:** Wazuh 4.12.0 (manager, indexer, dashboard) · Docker Compose · Kali Linux VM (UTM) · Metasploitable 2 VM (UTM)

## Progress

| Checkpoint | Status |
|---|---|
| 2. Deploy Wazuh single-node on Docker (ARM64) | ✅ Done |
| 3. Install a Wazuh agent on the Kali VM | 🔄 In progress |
| 4. Detection tests: SSH brute force, file integrity, port scans | ⏳ Next |
| 5. Write up incidents and map them to MITRE ATT&CK | ⏳ Next |

## What I solved

- **Images had no ARM64 build.** Wazuh 4.12.0 images are amd64 only, so pulls failed on the M4.
  I added `platform: linux/amd64` to the three services so they run under Docker Desktop emulation ([patch](patches/single-node-arm64.patch)).
- **Certificate generator bug.** The generator made the certs folder read-only and failed to copy the manager root CA.
  I restored write permissions and created `root-ca-manager.pem` / `.key` from the root CA.
- **Verification.** All three containers healthy with zero restarts, indexer cluster health green (100% shards active),
  manager API returning a valid JWT, dashboard reachable over HTTPS.

![Wazuh dashboard overview](screenshots/01-dashboard-overview.png)

## Reproduce

```bash
git clone https://github.com/wazuh/wazuh-docker.git
cd wazuh-docker && git checkout v4.12.0
git apply ../patches/single-node-arm64.patch
cd single-node
docker compose -f generate-indexer-certs.yml run --rm generator
docker compose up -d
```

> Change every default password before connecting the lab to any network.
> Lab IP addresses and credentials are kept out of this public page on purpose.
