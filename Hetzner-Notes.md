Follow instructions here to easily install Arch on a Hetzner VPS: https://wiki.archlinux.org/title/Arch_Linux_on_a_VPS#Hetzner_Cloud

When entering the cloud-init config, use this instead to also set the default user name:
```
#cloud-config
vendor_data:
  enabled: false
system_info:
  default_user:
    name: otherusername
```