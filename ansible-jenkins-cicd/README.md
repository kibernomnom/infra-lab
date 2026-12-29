# Ansible + Jenkins CI/CD for log-triage-agent

A self-contained CI/CD pipeline: a Vagrant/libvirt VM as the deploy target,
an Ansible playbook that provisions it and deploys the app, and a Jenkins
pipeline that ties it together — triggered by a git push, not a manual script run.

## Why this exists

A lot of "CI/CD" portfolio projects stop at a Jenkinsfile that echoes "Hello
World." This one deploys a real application ([log-triage-agent](https://github.com/kibernomnom/log-triage-agent))
to an isolated VM, end to end, with a working health check gating success.

## Architecture

GitHub push
    │
    ▼
Jenkins (Docker, host networking)
    │ 1. checkout this repo
    │ 2. clone log-triage-agent source
    │ 3. ansible-playbook deploy
    ▼
Ansible
    │ - installs Docker on the target
    │ - rsyncs app source
    │ - docker compose up --build
    ▼
Vagrant/libvirt VM (192.168.121.50)
    └── triage-agent container :8000


## Components

| Layer      | Tool                        | Role                                         |
|------------|------------------------------|-----------------------------------------------|
| Target     | Vagrant + libvirt/KVM        | Isolated VM, static IP on a private network   |
| Config mgmt| Ansible                      | Installs Docker, deploys the app, health-checks it |
| CI/CD      | Jenkins (Docker)             | Orchestrates checkout → deploy → verify        |
| App        | log-triage-agent             | FastAPI service built and run on the target    |

## Running it

```bash
# 1. bring up the target VM
cd vm && vagrant up --provider=libvirt

# 2. deploy manually (optional — Jenkins does this automatically)
cd ../ansible && ansible-playbook playbook.yml

# 3. or trigger it via Jenkins: push to main, then "Build Now" on the
#    log-triage-deploy pipeline job
```

Jenkins runs with `--network host` and a read-only mount of the VM's SSH
private key — see `jenkins/Dockerfile` for the image (Ansible + rsync +
openssh-client on top of the official `jenkins/jenkins:lts`).

## Notable gotchas solved along the way

- NixOS doesn't auto-create libvirt's `default` NAT network — it has to be
  defined and started manually (`virsh net-define` + `net-start`).
- The NixOS firewall blocks DHCP/forwarded traffic on new bridge interfaces
  by default; each libvirt/Docker bridge needs to be explicitly trusted.
- libvirt applies its own NAT-isolation firewall rules (separate from the
  host firewall) that reject *new* inbound connections into the VM's
  network from other local bridges (like `docker0`) — only established/
  related traffic is allowed back in. Running Jenkins with `--network host`
  sidesteps this instead of punching holes in libvirt's own ruleset.

## Tech stack

Vagrant, libvirt/KVM, Ansible, Docker, Jenkins, Debian 12.
