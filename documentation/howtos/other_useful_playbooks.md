# Optional but Useful Playbooks

This document describes a list of playbooks for optional tasks.

## Set applications user/group mapping to All Authenticated
This playbook is useful when removing anonymous access from Connections apps.  
To set roles to "All Authenticated in Application's Realm", add the following to the inventory
```
restrict_reader_access:  true
```
To set roles to "All Authenticated in Trusted Realms", add the following to the inventory
```
restrict_reader_access__trusted_realms:  true
```
then run this playbook:
```
ansible-playbook -i <your inventory.ini> playbooks/hcl/connections-restrict-access.yml
```

## Set global moderator
This playbook is useful to set global moderator after installation.  Add the following var to the inventory, assign it to the target user
```
global_moderator:  jjones2
```
then run this playbook:
```
ansible-playbook -i <your inventory.ini> playbooks/hcl/connections-set-global-moderator.yml
```

## Install Tiny Editors
This playbook is useful to install Tiny Editors. The Tiny editors are alternative rich-text editors which can be installed for HCL Connections. They provide additional features and extensive customization options not available with the default editor. Add the following var to the inventory
```
tinyeditors_download_location: << Tiny Editors kit download location. This field is required >>
tinyeditors_username: << Tiny Editors user. Default is tinyeditorsuser >>
tinyeditors_password: << Tiny Editors password. This field is required >>
```
then run this playbook:
```
ansible-playbook -i <your inventory.ini> playbooks/third_party/setup-tiny-editors.yml
```

## Regenerate IHS SSL Certificate
This playbook is useful when the IHS SSL certificate in your test environment has expired and needs another self-signed certificate.
```
ansible-playbook -i <your inventory.ini> playbooks/third_party/ibm-http-server-create-cert.yml
```

## Update IHS configuration for the Docs proxy server after regenerating plugin
This playbook rerun the Docs `update_webserver.sh` script needed after regenerating plugin
```
ansible-playbook -i <your inventory.ini> playbooks/hcl/update-webserver-for-docs.yml
```

## Renew Kubernetes self generated kubeadm-managed certificates
This playbook is useful for renewing Kubernetes self-generated, kubeadm-managed certificates that are close to expiration.
```
ansible-playbook -i <your inventory.ini> playbooks/third_party/kubernetes/renew-kubernetes-cert.yml
```

## Enable or Disable secure traffic to the Ingress Controller and mw-proxy
This playbook imports the ingress-nginx TLS certificate to IHS keystore and updates IHS and NGINX
configuration to use HTTPS or HTTP based on `cp_tls_enable` in `group_vars/all.yml`.

Set `cp_tls_enable: true` in `all.yml` to enable TLS, `cp_tls_enable: false` to disable.
```
ansible-playbook -i <your inventory.ini> playbooks/hcl/harbor/configure-ingress-tls.yml
```

## Set Files collabora-editor/reader role mappings
See [Restoring Files collabora-editor/reader Role Mappings After Upgrade](collabora-online-deployment.md#5-restoring-files-collabora-editorreader-role-mappings-after-upgrade)
in the Collabora Online Deployment Guide.
