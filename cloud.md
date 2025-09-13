# cloud setup notes

NOTE: this content is temporary & deprecated. See `talk.md.html` instead.

TODO - delete this. :-)

## digitalocean

* GPU droplet
    * `TOR1` data center (Toronto)
    * ubuntu 24.04 LTS
    * one NVIDIA RTX 4000 ADA GPU with 20GB VRAM, 8vCPU, 32GB RAM ($0.76/GPU/hr)
    * add pickle & lemurz SSH keys
* firewall: allow SSH from current IPv4 only (`ai-droplets` firewall)
* SSH in as root

```bash
# 🏠 admin computer
# make mario_server hostname point to public IP address
sudoedit /etc/hosts
# test connecting via SSH
ssh-keygen -f $HOME/.ssh/known_hosts -R mario_server
ssh root@mario_server
# set up NVIDIA drivers, Docker, mario (Traefik, ollama), etc.
./provision.sh

# 🚀 server
# seems to be necessary for nvidia stuff to take effect
reboot

# 🌧️ cloud
# → make sure MARIO_DOMAIN_NAME resolves to cloud machine instance IPv4 address
# → make sure cloud firewall allows SSH and HTTPS from current IPv4 address

# 🏠 admin computer
# wait a few seconds for server to come back online
# then run provision.sh (idempotent) to confirm it is fully provisioned
./provision.sh

# 🚀 server
# ollama setup
dc ollama exec api ollama pull gpt-oss:20b
dc ollama exec api ollama list
dc ollama exec api ollama --help
# invokeai setup
# → review hw reqs at https://invoke-ai.github.io/InvokeAI/installation/quick_start/
# → click Models icon (looks like a 3D cube)
# → install SD1.5, SDXL, or FLUX based on available hardware

# 🏠 admin computer
# → for GPT4All, install custom model, dummy API key, https://ollama.yotpag8oj.online/v1/, gpt-oss:20b
```

Stuff I'm not doing by hand because mario/ansible/provision.sh:

```bash
# 🚀 server
apt update && apt full-upgrade
apt install ubuntu-drivers-common
# FIXME - or just ansible from admin computer
ubuntu-drivers install --gpgpu
# assuming driver version is 570...
apt install nvidia-utils-570-server nvtop
# etc...
```
