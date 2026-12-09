
# Setting up an AWS Application Load Balancer for HCL Connections

> **Note:** This guide uses `anotherdomain.net` as an example ALB domain. You do not need to use a different domain—use your actual domain as appropriate. The example is for illustration only.

This guide explains how to provision and configure an AWS Application Load Balancer (ALB) in front of an existing HCL Connections deployment using the provided Ansible automation.

> **Note:** For general setup, prerequisites, and Ansible usage, see the [README](https://github.com/HCL-TECH-SOFTWARE/connections-automation/blob/main/README.md) and [VARIABLES reference](https://github.com/HCL-TECH-SOFTWARE/connections-automation/blob/main/documentation/VARIABLES.md#alb-variables).

---

## Architecture

### Component Overview

The ALB sits at the internet edge and routes HTTPS traffic to backend servers in your VPC based on URL path patterns.

```mermaid
graph TD
    Internet(["🌐 Internet"])

    subgraph AWS["AWS — internet-facing"]
        ALB["Application Load Balancer<br/>&lt;prefix&gt;-app-alb<br/>HTTP :80 → redirect HTTPS<br/>HTTPS :443 → path-based routing"]
    end

    subgraph VPC["AWS VPC"]
        subgraph FrontendNode["Frontend LB node"]
            HAProxy["HAProxy"]
            MWProxy["mw-proxy pod<br/>(Customizer)<br/>:30301 or :30443"]
            Grafana["Grafana pod<br/>:31111"]
            Traefik["Traefik<br/>(Ingress)<br/>:32080 or :32443"]
        end

        subgraph IHSNode["IHS / Connections node <br/>[was_servers group]"]
            IHS["IBM HTTP Server<br/>:443"]
            WAS["WebSphere<br/>Connections"]
        end

        subgraph K8s["Kubernetes cluster"]
            CP["Component Pack<br/>(mw-proxy, Grafana, …)"]
            Collabora["Collabora Online<br/>:9980"]
        end
    end

    DNS["Route53 ALIAS A record<br/>&lt;prefix&gt;.anotherdomain.net"]

    Internet -->|HTTPS| DNS
    DNS --> ALB
    ALB -->|"P2–P4 customizer paths<br/>:30301 or :30443"| HAProxy
    ALB -->|"P5 /grafana*<br/>:31111"| HAProxy
    ALB -->|"P6-P7 Collabora WebSocket<br/>:32080 or :32443"| HAProxy
    ALB -->|"Default all other paths<br/>(incl. /browser/* /hosting/*)<br/>:443"| IHS
    HAProxy --> MWProxy
    HAProxy --> Grafana
    HAProxy --> Traefik
    MWProxy --> CP
    Grafana --> CP
    Traefik --> Collabora
    IHS --> WAS
    IHS -->|"ProxyPass<br/>Component Pack paths<br/>:32080 or :32443 (Traefik)"| HAProxy
```

> **Ports are selected by `cp_tls_enable`.** When `true` the mw-proxy target group uses HTTPS/30443 and the Collabora target group uses HTTPS/32443; when `false` they use HTTP/30301 and HTTP/32080. Note this applies to the **ALB target groups** only — the IHS `ProxyPass` directives in `httpd.conf.j2` are hardcoded to HTTP/32080; the Collabora and CEC roles append their own directives that do honour `cp_tls_enable`.
>
> **All four target groups are always created** by the Ansible role — none of them is conditional. 32080/32443 are the Traefik ingress NodePorts, shared with other Component Pack routes such as CEC; the `-collabora` target group is named after the ALB rules that use it, not after the port's only consumer.
>
> **IHS reaches HAProxy independently of the ALB.** Besides the Collabora non-WebSocket paths, `httpd.conf` proxies these Component Pack paths to the Traefik ingress port: `/social`, `/itm`, `/community_suggestions/api/recommend/communities`, `/appreg`, `/appregistry`, `/boards`, `/api-boards`, `/teams-share-service`, `/teams-share-ui`, `/teams-tab`, `/cnxadmin`, `/comm-template`, `/te-creation-wizard/`, `/outlook-addin/`, `/jsonapi`. The ALB is not involved in any of these.

### Request Flow

```mermaid
flowchart LR
    Client(["Client
    browser"])
    ALB["ALB
    path-pattern rules"]
    MWTG["mw-proxy
    target group
    :30301 or :30443"]
    GTG["grafana
    target group
    :31111"]
    COLTG["collabora
    target group
    :32080 or :32443"]
    CTG["connections
    target group
    :443"]
    HAProxy["HAProxy"]
    IHS["IHS"]
    CP["K8s
    Component Pack"]
    Collabora["Collabora
    Online"]
    WAS["WebSphere
    Connections"]

    Client -->|"HTTPS :443"| ALB
    ALB -->|"P1 /robots.txt
    fixed-response 200"| Client
    ALB -->|"P2–P4
    customizer paths"| MWTG
    ALB -->|"P5 /grafana*"| GTG
    ALB -->|"P6-P7 Collabora
    WebSocket only"| COLTG
    ALB -->|"Default (incl.
    /browser/* /hosting/*)"| CTG
    MWTG --> HAProxy --> CP
    GTG --> HAProxy
    COLTG --> HAProxy --> Collabora
    CTG --> IHS --> WAS
    IHS -->|"ProxyPass
    Component Pack paths
    (Traefik ingress)"| HAProxy
```

---

## Prerequisites

- **AWS CLI** installed and configured on the Ansible control node (`aws configure`)
- **IAM permissions**: EC2 (security groups, instance describe), ELB (create/modify ALB, listeners, target groups), Route53 (create records), ACM (describe/list certificates)
- **Ansible collections** installed:
  ```sh
  ansible-galaxy collection install amazon.aws community.aws
  ```
- A **Route53 public hosted zone** (e.g. `cnx-example.net`) already exists in your AWS account
- An **ACM certificate** covering your external Connections hostname (e.g. `*.cnx-example.net`) already exists and is in `ISSUED` state in the same region
- Backend EC2 instances (**HAProxy** and **IHS**) are running and reachable within the VPC
- **Security group IDs** for both backend instances are known (see `sg_frontend_lb` and `sg_ihs_server`)

---

## 1. Configure Inventory

The playbook uses two inventory groups to look up the EC2 instance IDs of the backend nodes. Update `environments/ALB/inventory.ini` (or your own inventory file) to point to the correct hostnames:

```ini
# Frontend LB node — HAProxy running mw-proxy and Grafana NodePorts
[frontend_lb]
web1.internal.example.com

# IHS / WebSphere Connections node
[was_servers:children]
cnx_was_servers

[cnx_was_servers]
connections1.internal.example.com
```

> The `frontend_lb` group feeds the first play (registers the HAProxy instance ID).
> The `was_servers` group feeds the second play (registers the IHS instance ID).
> The third play runs on `localhost` and makes all AWS API calls.

---

## 2. Configure group_vars

Add the following ALB block to your `group_vars/all.yml`. All values are required unless a default is shown.

```yaml
# --- AWS ALB Configuration ---
# VPC and networking
vpcid:           "vpc-xxxxxxxxxxxxxxxxx"
subnetid:
  - "subnet-xxxxxxxxxxxxxxxxx"   # AZ-a
  - "subnet-xxxxxxxxxxxxxxxxx"   # AZ-b
region:          "<region>"
hostedzone:      "cnx-example.net"

# ACM certificate ARN (must cover *.cnx-example.net)
certificatearn:  "arn:aws:acm:<region>:<account-id>:certificate/<certificate-id>"

# ALB name prefix (optional)
# When set, the ALB and all associated resources use this as the name prefix.
# When omitted, the prefix is auto-derived from the first 6 characters of the
# CNX server's AWS Name tag (e.g. 'connec' from 'connections1').
# alb_name: "myenv"

# ALB settings
idle_timeout:    300
ssl_policy:      "ELBSecurityPolicy-TLS13-1-2-2021-06"

# Security group IDs of backend instances
# The playbook adds inbound rules from the ALB security group into these
sg_frontend_lb:  "sg-xxxxxxxxxxxxxxxxx"   # HAProxy
sg_ihs_server:   "sg-xxxxxxxxxxxxxxxxx"   # IHS
```

Full variable reference:

| Variable | Default | Description |
|----------|---------|-------------|
| `alb_name` | *(auto-derived)* | Name prefix for the ALB and all associated resources. When omitted, the first 6 characters of the CNX server's AWS `Name` tag are used (e.g. `connec` from `connections1`) |
| `vpcid` | *required* | VPC ID containing the ALB and backend instances |
| `subnetid` | *required* | List of subnet IDs for the ALB (≥ 2 subnets, different AZs) |
| `region` | `us-east-2` | AWS region |
| `hostedzone` | `cnx-example.net` | Route53 hosted zone for the DNS alias record |
| `certificatearn` | *required* | ACM certificate ARN for the HTTPS listener |
| `idle_timeout` | `300` | ALB idle connection timeout in seconds |
| `ssl_policy` | `ELBSecurityPolicy-TLS13-1-2-2021-06` | TLS policy for the HTTPS listener |
| `cp_tls_enable` | `false` | When `true`, the mw-proxy and Collabora target groups switch to HTTPS (30443 / 32443) |
| `mw_proxy_port` | `30301` | mw-proxy HTTP port (used when `cp_tls_enable` is false) |
| `mw_proxy_port_https` | `30443` | mw-proxy HTTPS port (used when `cp_tls_enable` is true) |
| `sg_frontend_lb` | *required* | Security group ID of the HAProxy node |
| `sg_ihs_server` | *required* | Security group ID of the IHS node |
| `controller_https_node_port` | `32443` | Traefik ingress HTTPS NodePort (used when `cp_tls_enable` is true) |
| `controller_http_node_port` | `32080` | Traefik ingress HTTP NodePort (used when `cp_tls_enable` is false) |

---

## 3. Target Groups

The playbook creates four target groups, all of them unconditionally. The name prefix defaults to the first 6 characters of the CNX server's AWS `Name` tag (e.g. `connec` from `connections1`). Set `alb_name` in `group_vars/all.yml` to use a custom prefix instead.

| Target Group | Protocol | Port | Backend Node | Health Check Path | Healthy Codes |
|---|---|---|---|---|---|
| `<prefix>-mw-proxy` | HTTP or HTTPS | 30301 or 30443 | HAProxy | `/` | 200, 301 |
| `<prefix>-grafana` | HTTP | 31111 | HAProxy | `/grafana/` | 200, 302 |
| `<prefix>-connections` | HTTPS | 443 | IHS | `/` | 200, 301, 302 |
| `<prefix>-collabora` | HTTP or HTTPS | 32080 or 32443 | HAProxy | `/cool/hosting/discovery` | 200, 301, 302, 404 |

Health check settings for all groups: interval 15 s, timeout 3 s, healthy threshold 3, unhealthy threshold 2.

> The Collabora target group routes to HAProxy, which forwards to the Traefik ingress controller NodePort on the K8s node. Traefik then forwards to the `collabora-online` K8s service on port 9980. The protocol and port are determined by `cp_tls_enable` (HTTPS/32443 when true, HTTP/32080 when false).
>
> 32080/32443 are the **Traefik ingress** NodePorts, not Collabora-specific ports — other Component Pack routes such as CEC reach Traefik through the same HAProxy frontend. The target group is named `-collabora` because the only ALB rules forwarding to it are the Collabora WebSocket rules (P6–P7), and its health check (`/cool/hosting/discovery`) validates Collabora specifically. If Collabora is not deployed, the target group is still created and will simply report unhealthy; Traefik and all other ingress routes are unaffected.

---

## 4. ALB Listener Rules

### HTTP :80 Listener

All HTTP traffic is redirected to HTTPS with a `301` redirect. No further rules apply.

### HTTPS :443 Listener

Rules are evaluated in priority order. The first match wins.

| Priority | Path Pattern(s) | Action | Destination |
|---|---|---|---|
| 1 | `/robots.txt` | Fixed response `200 text/plain` | `User-agent: *\nDisallow: /\n` |
| 2 | `/files/customizer*` `/files/app*` `/communities/service/html*` `/forums/html*` `/search/web*` | Forward | `<prefix>-mw-proxy` TG |
| 3 | `/homepage/web*` `/social/home*` `/mycontacts*` `/wikis/home*` `/blogs*` | Forward | `<prefix>-mw-proxy` TG |
| 4 | `/news*` `/activities/service/html*` `/profiles/html*` `/viewer*` | Forward | `<prefix>-mw-proxy` TG |
| 5 | `/grafana*` | Forward | `<prefix>-grafana` TG |
| 6 | `/cool/adminws` `/cool/ws` `/cool/*/ws` `/controller/adminws` `/controller/ws` | Forward | `<prefix>-collabora` TG |
| 7 | `/controller/*/ws` | Forward | `<prefix>-collabora` TG |
| Default | *(all other paths, incl. `/browser/*` `/hosting/*` non-WS `/cool/*`)* | Forward | `<prefix>-connections` TG (IHS) |

> Priorities 2–4 all forward to the **mw-proxy** target group (Customizer). They are split across three rules because ALB limits the number of path patterns per rule.
>
> Priorities 6–7 route **only Collabora WebSocket upgrade paths** to the Traefik ingress controller. These patterns match the nginx rule `^/(cool|controller)/(adminws|ws|.+/ws)$`. All other Collabora HTTP paths (`/browser/*`, `/hosting/*`, `/cool/hosting/discovery`) fall through to IHS (default rule) and are proxied via IHS → HAProxy → Traefik. The ALB natively handles WebSocket upgrade — no separate configuration is needed. If Collabora is not deployed, these paths return 502 but do not affect any other Connections functionality.

---

## 5. Security Groups

The playbook manages security group rules automatically

**ALB security group** (`<prefix>-app-alb-sg`) — created by the playbook:
- Inbound TCP 80 from `0.0.0.0/0` (HTTP, redirected to HTTPS)
- Inbound TCP 443 from `0.0.0.0/0` (HTTPS)

**Frontend LB security group** (`sg_frontend_lb`) — modified by the playbook:
- Inbound TCP 30301 or 30443 from ALB SG (mw-proxy / Customizer, based on `cp_tls_enable`)
- Inbound TCP 31111 from ALB SG (Grafana)
- Inbound TCP 32443 or 32080 from ALB SG (Traefik for Collabora)

**IHS security group** (`sg_ihs_server`) — modified by the playbook:
- Inbound TCP 443 from ALB SG (HTTPS to IHS)

> You must set `sg_frontend_lb` and `sg_ihs_server` in `group_vars/all.yml` before running the playbook. The playbook will fail with a clear validation error if they are missing.

---

## 6. DNS

After the ALB is created, the playbook automatically creates a **Route53 ALIAS A record**:

```
<prefix>.<hostedzone>  →  ALIAS  →  <alb-dns-name>.elb.amazonaws.com
```

For example, with `hostedzone: cnx-example.net` and a CNX server named `connections1`, the record becomes:

```
connec.cnx-example.net  →  ALIAS  →  connec-app-alb-<id>.<aws-region>.elb.amazonaws.com
```

An ALIAS record is used (not a CNAME) because it resolves within AWS without an extra DNS query and incurs no Route53 query charges.

---

## 7. Run the Playbook

```sh
ansible-playbook -i environments/ALB/inventory.ini \
  playbooks/third_party/aws-alb/setup-app-load-balancer.yml
```

Override individual variables at runtime using `-e`:

```sh
ansible-playbook -i environments/ALB/inventory.ini \
  playbooks/third_party/aws-alb/setup-app-load-balancer.yml \
  -e "idle_timeout=600 ssl_policy=ELBSecurityPolicy-TLS13-1-2-2021-06"
```

### What the playbook does

The playbook runs three sequential plays:

1. **`frontend_lb` hosts** — reads the EC2 instance ID of the HAProxy node and writes it to `~/id_file_cp` on the control node
2. **`was_servers` hosts** — reads the EC2 instance ID of the IHS/Connections node and writes it to `~/id_file_cnx` on the control node
3. **`localhost`** — uses the collected instance IDs to:
   - Validate `sg_frontend_lb` and `sg_ihs_server` are set
   - Create the ALB security group
   - Create four target groups (mw-proxy, grafana, connections, collabora) and register instances
   - Create the ALB with HTTP redirect and HTTPS listener rules (P1–P7)
   - Create the Route53 ALIAS record
   - Add inbound rules to the backend security groups
   - Print the ALB URL

---

## 8. Post-Deployment Verification

After the playbook completes, the final debug task will print the ALB URL:

```
TASK [Display URL to access ALB]
ok: [localhost] => {
    "msg": "ALB is accessible at https://connec.cnx-example.net"
}
```

Run the following checks to verify the deployment. Use the ALB's auto-assigned DNS name (found in the EC2 console under **Load Balancers** or from the playbook output).

**Check the Route53 record:**
```sh
dig +short connec.cnx-example.net
```

**Test default routing (IHS / Connections):**
```sh
curl -kI https://<alb-dns-name>/
# Expected: HTTP 200, 301, or 302 from IHS
```

**Test Customizer routing:**
```sh
curl -kI https://<alb-dns-name>/files/customizer/share-extensions/ms-teams/connections-teams-share-extension-8.0.js
# Expected: response from mw-proxy
```

**Test Grafana routing (if Grafana is deployed):**
```sh
curl -kI https://<alb-dns-name>/grafana
# Expected: HTTP 302 redirect to Grafana login
```

**Test Collabora WebSocket upgrade (if Collabora is deployed):**
```sh
curl -kI -H "Upgrade: websocket" -H "Connection: Upgrade" \
  https://<alb-dns-name>/cool/adminws
# Expected: 101 Switching Protocols
```

**Verify all target group health:**
```sh
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn> \
  --region <your-region>
# All targets should show "healthy"
```

> **Important:** Resolve any unhealthy targets or routing issues before using this ALB for production traffic.

---
