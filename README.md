# Gritt-infra

This repo builds a server image on AWS and creates 3 servers from it.

- Packer builds the image (golden AMI) with basic setup inside.
- Terraform creates the network and 3 servers: web, db, deploy.
- Ansible configures the servers.(in this case init provisioning for packer, later planned for next labs many roles with activites)

```mermaid
flowchart LR
    Packer -- builds --> AMI[Golden AMI]
    AMI --> Terraform
    Terraform -- creates --> Servers[web, db, deploy servers]
    Terraform -- writes --> Inventory[inventory file]
    Inventory --> Ansible
    Ansible -- configures --> Servers
```

## Infrastructure

```mermaid
flowchart LR
    You["You / Internet"] -- "SSH :2222<br/>HTTP :80" --> FW["Firewall<br/>(security group)"]
    subgraph VPC["AWS private network 10.0.1.0/24"]
        web1["web1<br/>nginx + agama app"]
        db1["db1<br/>MySQL + DNS (bind)"]
        deploy1["deploy1<br/>Prometheus + Grafana"]
        web1 -- "database" --> db1
        deploy1 -- "collects metrics" --> web1
        deploy1 -- "collects metrics" --> db1
    end
    FW --> web1
    FW --> db1
    FW --> deploy1
```

3 servers in one private network. They talk to each other over private IPs, and the firewall allows all traffic between them.

- web1: the agama web app (run by uwsgi), behind nginx on port 80.
- db1: MySQL database for agama, and the DNS server (bind) for the `pied.piper` zone. All 3 servers use it for DNS.
- deploy1: Prometheus collects metrics from all servers, Grafana shows them.
- Every server runs node exporter. nginx, MySQL and bind have their own exporters too.

From outside only 2 ports are open (from the IPs in `my_ip`):

- SSH on port 2222, on all servers.
- HTTP on port 80: agama at `http://<web1 ip>/`, Grafana at `http://<deploy1 ip>/grafana`, Prometheus at `http://<deploy1 ip>/prometheus`.

MySQL, DNS and the exporters are reachable only inside the network.

These services are installed with `ansible-playbook services.yaml` (after the servers are created).

## Files

- `packer-gold-image.pkr.hcl` - builds the image
- `site.yaml` - Ansible playbook
- `roles/init/` - base setup that goes into the image
- `group_vars/all.yaml` - SSH port, user and SSH keys(it's currently for future there should be any kind of variables or lists of them or encrypted passwords from vault)
- `ansible.cfg` - Ansible settings
- `terraform/main.tf` - network, firewall and servers and provision of all 3 servers
- `inventory` - list of servers, Terraform writes it(tryed to do some automation for next labs)

## What you need

- Packer, Terraform and Ansible installed
- AWS credentials: run `aws configure`
- Your SSH public key added to `group_vars/all.yaml`(p.s not mandatory. Was made for next ansible proisioning and basically autoaccess without password for those whom need irt)

## How to run all infra

Run everything from the repo folder.

1. Build the image. It takes about 5-10 minutes.

```
packer init .
packer build .
```

2. Create the network and the servers.

```
terraform -chdir=terraform init
terraform -chdir=terraform apply
```

Type `yes` when it asks. At the end it shows the server IPs.

3. Wait about 1 minute so the servers can start.

4. Configure the servers.

```
ansible-playbook -i inventory site.yaml
```

5.Connect to a server.

```
ssh -p 2222 ubuntu@<server ip>
```

To see the IPs again:

```
terraform -chdir=terraform output
```

## Delete everything(if needed)

```
terraform -chdir=terraform destroy
```

This deletes the servers and the network. The images (AMIs) stay. Delete old ones in the AWS console: deregister the AMI, then delete its snapshot.

## What is inside the image

- Packages: docker.io, python3, curl
- Your SSH keys for the `ubuntu` user
- SSH settings: port 2222, no root login, max 3 login tries, no password login

## What Terraform creates

- A private network 10.0.0.0/16 with one subnet 10.0.1.0/24
- Internet access for the subnet
- A firewall: SSH on port 2222 from the IPs in `my_ip`, servers can talk to each other
- 3 servers (t3.micro): web, db, deploy
- The `inventory` file with the server IPs

## Change settings

- SSH keys: `group_vars/all.yaml`
- SSH port: `group_vars/all.yaml` and `terraform/main.tf`. Both must be the same.
- Who can connect with SSH: `my_ip` in `terraform/terraform.tfvars`
- Server list: `servers` in `terraform/main.tf`

## After changes

- Changed Ansible roles: run step 5 again.
- Changed the image: run step 2, then step 3, then step 5. Terraform makes new servers from the new image, so the IPs change. The inventory updates by itself.

## Add a new server type

1. Add the name to `servers` in `terraform/main.tf`, for example `"batch"`.
2. Create `roles/batch/tasks/main.yaml`.
3. Add this to `site.yaml`:

```
- hosts: batch
  become: true
  roles:
    - batch
```

4. Run step 3 and step 5.

## Common problems

- Ansible says UNREACHABLE: the servers are still starting. Wait and try again.
- Terraform can't find the AMI: build the image first (step 2).
- SSH does not connect: check `my_ip` in `terraform.tfvars` and that you use port 2222.
- SSH says "Too many authentication failures": use `ssh -p 2222 -i ~/.ssh/id_ed25519 -o IdentitiesOnly=yes ubuntu@<server ip>`.
