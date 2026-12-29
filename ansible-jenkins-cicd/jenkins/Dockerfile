# Official LTS image, Debian-based under the hood
FROM jenkins/jenkins:lts

# Need root to apt-get install packages
USER root

# ansible + rsync + ssh-client: everything the pipeline needs to run our playbook against the VM
RUN apt-get update && apt-get install -y ansible rsync openssh-client && rm -rf /var/lib/apt/lists/*

# Drop back to the unprivileged jenkins user for normal operation
USER jenkins
