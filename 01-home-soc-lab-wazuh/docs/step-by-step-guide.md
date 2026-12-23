# Project 1 — Wazuh Home SOC Lab: Step-by-Step Build Guide

This guide records the commands used in this lab, what each command does, why the step matters, and how to verify the result. It distinguishes completed steps from checks that are still pending.

> **Actual deployment:** Wazuh is running on Kali Linux through Docker Compose. Windows 11 is the monitored endpoint. Ubuntu Server was installed as a separate VM but was not used to deploy or run Wazuh; it remains a powered-off option for a possible future migration.

> **Lab scope:** Use only your own Windows host and VirtualBox VMs. Keep the lab on NAT/Host-only networking. Do not expose Wazuh ports or the dashboard to the public internet.

## 1. Prepare the virtual machines

### 1.1 Kali Linux VM

Kali is the Wazuh all-in-one host in this build.

Observed VM allocation:
- RAM: 4 GB
- CPUs: 4
- Host laptop RAM after upgrade: 12 GB
- Virtual disk: 80 GB
- Network adapter 1: NAT
- Network adapter 2: Host-only

**Resource note:** Wazuh's all-in-one deployment recommends more memory than this VM has. The host laptop originally had 8 GB RAM, and resource pressure and a host freeze were observed during the earlier setup. The host has since been upgraded to 12 GB RAM. This provides more headroom, but the Kali VM still has 4 GB allocated, so monitor memory and swap during investigations. Avoid running another large VM at the same time.

### 1.2 Ubuntu Server VM — installed, not deployed

An Ubuntu Server 24.04.5 VM was installed and prepared, but **Wazuh was not installed or run on it**. We chose Kali Linux with Docker Compose for the actual deployment because that setup was already working and avoided adding another active VM while the host had limited memory. Ubuntu was left powered off to conserve resources.

**Possible future use:** Ubuntu Server can be considered as an alternative, dedicated host for the Wazuh stack if the lab is later rebuilt or migrated. That migration has not been performed or tested, so Ubuntu must not be described as the current Wazuh server. Do not run the Ubuntu VM alongside Kali on this machine while memory is limited.

## 2. Update Kali

Open a terminal in Kali and run:

```bash
sudo apt update
sudo apt full-upgrade -y
```

- `sudo` runs the command with administrator privileges.
- `apt update` refreshes the package index; it does not itself upgrade installed software.
- `apt full-upgrade -y` installs available upgrades and automatically confirms prompts.

If Kali asks for a reboot after a kernel update, reboot before continuing.

## 3. Install Docker, Git, and Docker Compose

Run:

```bash
sudo apt install -y docker.io git docker-compose
```

What this installs:
- `docker.io`: Docker Engine package, which runs containers.
- `git`: downloads and manages the Wazuh deployment repository.
- `docker-compose`: the standalone Compose command used in this Kali setup.

**Important for this machine:** the working command is `docker-compose` with a hyphen. The `docker compose` subcommand was not available.

Enable and start Docker:

```bash
sudo systemctl enable docker --now
```

- `systemctl` manages Linux services.
- `enable` configures Docker to start automatically at boot.
- `--now` starts the service immediately.

Check Docker:

```bash
sudo systemctl status docker
docker --version
docker-compose --version
git --version
```

The Docker service should show as active/running. The versions recorded in this lab were Docker 28.5.2, Docker Compose 2.40.3-3, and Git 2.53.0.

## 4. Configure the Linux kernel setting required by Wazuh Indexer

Run:

```bash
sudo sysctl -w vm.max_map_count=262144
```

This raises the maximum number of memory-mapped areas available to a process. OpenSearch, which Wazuh Indexer is based on, requires this setting.

Verify it:

```bash
sysctl vm.max_map_count
```

Expected value:

```text
vm.max_map_count = 262144
```

The command above changes the setting at runtime. It may reset after a reboot. If the Indexer fails after restarting Kali, check this setting and reapply it if necessary.

## 5. Download the official Wazuh Docker deployment

Run:

```bash
git clone https://github.com/wazuh/wazuh-docker.git -b v4.14.9
cd wazuh-docker/single-node
```

Explanation:
- `git clone` downloads the official Wazuh Docker deployment repository.
- `-b v4.14.9` selects the Wazuh release tag used for this lab.
- `cd` enters the single-node deployment directory.

List the files:

```bash
ls
```

The directory should contain files/folders such as `docker-compose.yml`, `generate-indexer-certs.yml`, `config`, and `README.md`.

## 6. Validate the Compose configuration

From `~/wazuh-docker/single-node`, run:

```bash
sudo docker-compose config --quiet
```

This asks Compose to parse and validate the YAML configuration without printing the full configuration. No output and no error means validation completed successfully.

## 7. Generate the certificates

Run:

```bash
sudo docker-compose -f generate-indexer-certs.yml run --rm generator
```

Explanation:
- `-f generate-indexer-certs.yml` tells Compose to use the certificate-generation configuration instead of the main stack file.
- `run` starts the one-off certificate generator container.
- `--rm` removes that temporary container after it exits.

The generator creates certificates used for encrypted communication between Wazuh components. In this lab, certificate generation completed and the expected certificate files were present.

**Security:** certificate files and private keys must remain private. Never upload the generated certificate directory, `.pem` files, or private keys to this public portfolio repository.

## 8. Start Wazuh

Run:

```bash
sudo docker-compose up -d
```

- `up` creates and starts the services described in `docker-compose.yml`.
- `-d` runs them in the background so the terminal is returned to you.

Check container status:

```bash
sudo docker ps -a
```

The deployment should contain three main services:
1. Wazuh Manager — receives endpoint data and performs analysis.
2. Wazuh Indexer — stores and indexes events and alerts.
3. Wazuh Dashboard — web interface for searching and investigating data.

In this lab, all three containers were observed in the `Up` state.

### 8.1 Check running containers after starting or rebooting Kali

Run:

```bash
sudo docker ps
```

Command breakdown:
- `sudo` runs Docker with administrator privileges.
- `docker` invokes the Docker command-line client.
- `ps` lists containers that are currently running. Unlike `docker ps -a`, it does not list stopped containers.

The output includes the container ID, image, startup command, creation time, current status, published ports, and container name. In the latest verification after the host RAM upgrade, the Wazuh Dashboard, Manager, and Indexer containers all showed `Up 2 minutes`.

The `PORTS` column shows host-to-container port mappings. For example, `0.0.0.0:443->5601/tcp` means connections to port 443 on any IPv4 interface of the Kali VM are forwarded to port 5601 inside the Dashboard container. `0.0.0.0` is not a restriction to the Windows host-only interface; keep the VM network isolated and do not expose these services to the public internet. The `NAMES` column identifies each Compose-managed container.

**Verification limit:** `docker ps` confirms that containers are running. It does not prove that the Windows agent has enrolled, that events are arriving, or that alert detection is working.

If a container is not running, inspect its logs:

```bash
sudo docker-compose logs --tail=100
```

To inspect one service, use its service name from the Compose file, for example:

```bash
sudo docker-compose logs --tail=100 wazuh.indexer
```

## 9. Verify Indexer health and resource use

Check recent Indexer logs:

```bash
sudo docker-compose logs --tail=100 wazuh.indexer
```

The successful startup log in this lab included the cluster health changing to GREEN. GREEN indicates the single-node Indexer cluster reached its healthy state.

Check Linux memory and disk:

```bash
free -h
df -h
```

Check live container resource use:

```bash
sudo docker stats --no-stream
```

**How to interpret the memory report:** `total` is the RAM visible to Kali, `used` is memory currently in use, `free` is completely unused memory, `buff/cache` is memory used for buffers and cache, and `available` estimates how much memory can be made available to applications without swapping. The `Swap` row reports swap capacity and usage. Low `free` by itself is not necessarily a problem because Linux uses spare memory for caching; pay closer attention to `available`, swap trends, and whether the system becomes unresponsive.

These commands help identify memory pressure:
- `free -h` reports RAM and swap. Pay attention to **available**, not just the small **free** figure, because Linux uses spare RAM for cache.
- `df -h` reports filesystem capacity and free space.
- `docker stats` shows resource use by each container.

The Indexer used roughly 1.1 GiB in an earlier observation. After the host RAM upgrade to 12 GB, a later Kali memory check reported 3.8 GiB total RAM, 2.8 GiB used, 109 MiB free, 1.2 GiB in buffers/cache, and 1.1 GiB available. Swap was 953 MiB total, with 283 MiB used. This indicates some swap is in use, but the `available` figure is a better indicator of memory currently available to applications than `free` alone. These are observations from this machine, not fixed Wazuh requirements or performance guarantees.

## 10. Open the Wazuh Dashboard

Inside Kali, open a browser and visit:

```text
https://localhost
```

The browser may display a certificate warning because this is a locally generated lab certificate. Confirm that you are connecting to your own local lab endpoint before proceeding.

The default example credentials in the vendor configuration were left unchanged for this isolated lab at the user's request. Do not publish them in documentation or expose this dashboard outside the lab. Change all default credentials before any external exposure.

The dashboard successfully loaded in this lab.

## 11. Configure VirtualBox networking for the Windows endpoint

The Kali VM needs:
- NAT for internet access inside Kali.
- Host-only networking for private communication with the Windows host.

To change adapters, power off the Kali VM first. In VirtualBox:
1. Select the Kali VM.
2. Open **Settings → Network**.
3. Keep **Adapter 1** enabled and attached to **NAT**.
4. Enable **Adapter 2** and attach it to **Host-only Adapter**.
5. Save the settings and start Kali.

Find Kali's addresses:

```bash
ip -br address
```

The addresses observed in this lab were:
- `eth0`: `10.0.2.15/24` — NAT.
- `eth1`: `192.168.56.101/24` — Host-only.

The host-only address is the manager address Windows should use in this lab, provided it remains unchanged after a reboot.

## 12. Test connectivity from Windows

Open PowerShell on the Windows host.

Test basic reachability:

```powershell
ping 192.168.56.101
```

Test the Wazuh ports:

```powershell
Test-NetConnection 192.168.56.101 -Port 1514
Test-NetConnection 192.168.56.101 -Port 1515
Test-NetConnection 192.168.56.101 -Port 55000
```

Explanation:
- `Test-NetConnection` tests TCP connectivity to a host and port.
- Port 1514 is used for Wazuh agent communication.
- Port 1515 is used for agent enrollment.
- Port 55000 is the Wazuh API.

In this lab, all three tests returned `TcpTestSucceeded : True`. This proves the ports were reachable from Windows at the time of testing; it does **not** prove the agent has enrolled or is sending events.

## 13. Install the Wazuh agent on Windows

The downloaded installer was:

```text
wazuh-agent-4.14.9-1.msi
```

The installer was downloaded from the official Wazuh packages/download page and installed using the Windows graphical installer.

Recorded actions:
1. Open the downloaded MSI.
2. Follow the installer prompts.
3. Complete the installation.
4. Open PowerShell to inspect the service.

Check the service:

```powershell
Get-Service WazuhSvc
```

Start it if it is stopped:

```powershell
Start-Service Wazuh
```

The service was observed running after it was started. The service can also be addressed by its service name, `WazuhSvc`.

**Important pending check:** a running Windows service alone does not prove it is configured with the correct manager address. Verify the manager address in the agent configuration file and then confirm the endpoint appears in the Wazuh dashboard. Common install locations include `C:\Program Files (x86)\ossec-agent\ossec.conf` and `C:\Program Files\ossec-agent\ossec.conf`. First confirm which folder exists on this machine; do not assume the path.

### 13.1 Troubleshooting: Windows agent service stopped after host restart

The following checks were performed in Administrator PowerShell:

```powershell
net session
sc.exe qc WazuhSvc
sc.exe queryex WazuhSvc
Test-Path "C:\\Program Files (x86)\\ossec-agent\\ossec.conf"
Select-String -Path "C:\\Program Files (x86)\\ossec-agent\\ossec.conf" -Pattern "<address>"
```

Findings:
- `net session` returned `There are no entries in the list`, confirming the shell had Administrator privileges.
- `sc.exe qc WazuhSvc` showed the service executable path, `AUTO_START`, and `LocalSystem` account.
- `sc.exe queryex WazuhSvc` showed `STOPPED` with zero exit codes. This output alone did not identify the cause.
- The agent configuration file existed, but its server address was `<address>0.0.0.0</address>`.
- The address was corrected to `<address>192.168.56.101</address>`, the Kali VM's observed Host-only IP.
- After the edit, `Start-Service Wazuh` followed by `Get-Service WazuhSvc` showed the service as `Running`.

**Lesson:** a Windows agent needs the actual reachable address of its Wazuh Manager. In this isolated lab that is Kali's Host-only IP. If that IP changes, update the agent configuration accordingly. The service running is not proof that the agent has enrolled or is communicating; dashboard verification remains necessary.

## 14. Verify endpoint enrollment

In the Wazuh Dashboard, open the endpoint/agent management page (the exact menu label can vary by dashboard version) and look for the Windows host.

**Verified in this lab:** the Windows 11 endpoint appeared in the Agents list with status **Active**. This confirms that the agent has connected to the Wazuh Manager. It does not, by itself, prove that the expected security events are being indexed or that alerts are being generated.

If an endpoint does not appear or is not Active, check:
1. The manager address in the Windows agent configuration.
2. Whether the Windows agent service is running.
3. Agent logs on Windows.
4. Manager logs in Kali.
5. Whether enrollment port 1515 and agent communication port 1514 are reachable.

Useful Windows service check:

```powershell
Get-Service WazuhSvc
```

Useful Kali container log check:

```bash
sudo docker-compose logs --tail=100 wazuh.manager
```

We will add the exact configuration edits and log paths after inspecting the actual installation on this Windows machine, rather than guessing.

## 15. Verify event ingestion

After the agent shows Active:
1. Open **Threat Hunting → Events** in the Wazuh Dashboard.
2. Set a suitable time range and inspect recent events for the Windows agent.
3. Record the event time, rule ID, description, and what the event means.

**Verified in this lab:** Windows events from agent `SALIS` appeared in Threat Hunting → Events for the selected Dec 22–23, 2026 time range. Examples observed included:
- `Software protection service scheduled successfully` (rule ID `60642`, displayed level `3`).
- CIS Microsoft Windows 11 Enterprise Benchmark SCA summary: score below 30% (score `26`), rule ID `19005`, displayed level `9`.
- Individual CIS benchmark configuration findings, including Windows Update and preview-build settings (for example, rule IDs `19007`, `19008`, and `19009`).

These observations confirm that Windows telemetry is reaching Wazuh and that SCA results are being presented. The SCA score and failed configuration checks are hardening/compliance findings; they do not, by themselves, indicate that the endpoint is compromised. Rule levels are Wazuh alert severity levels, not a direct measure of compromise.

**Still pending:** generate a safe, controlled test event on Windows, locate it in Wazuh, and investigate its details. Do not claim a specific attack was detected until the corresponding event and alert evidence have been examined.

## 16. Useful operating commands

Run these from the `single-node` directory.

Check containers:

```bash
sudo docker ps
```

Follow logs:

```bash
sudo docker-compose logs -f
```

Stop the stack:

```bash
sudo docker-compose down
```

Start it again:

```bash
sudo docker-compose up -d
```

The `down` command stops and removes the Compose containers and network, but normally preserves named volumes unless you add the destructive `-v` option. **Do not use `-v`** unless you intentionally want to remove stored lab data.

## 17. Current completion checklist

- [x] Kali updated and required packages installed
- [x] Docker service enabled and running
- [x] Kernel memory-map setting applied
- [x] Official Wazuh Docker repository cloned at v4.14.9
- [x] Compose configuration validated
- [x] Certificates generated
- [x] Wazuh Manager, Indexer, and Dashboard containers started
- [x] Indexer cluster reached GREEN
- [x] Dashboard opened locally
- [x] VirtualBox Host-only networking configured
- [x] Windows host reached Kali and tested required TCP ports
- [x] Windows Wazuh agent installed
- [x] Correct Windows agent manager address configured as `192.168.56.101`
- [x] Windows Wazuh agent service confirmed Running after configuration correction
- [x] Confirm Windows endpoint is Active in Wazuh
- [x] Confirm Windows events are ingested in Threat Hunting
- [ ] Generate and investigate a controlled Windows test event
- [ ] Perform and document first alert investigation

## 18. References

- [Official Wazuh Docker deployment](https://github.com/wazuh/wazuh-docker)
- [Wazuh documentation](https://documentation.wazuh.com/)
- [Wazuh installation guide](https://documentation.wazuh.com/current/installation-guide/index.html)
