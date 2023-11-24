# Local Module

Run `main.yml` from `{{ retronas_path }}/config/modules` if present. This can be handy if you want to provide your own local customisations to your RetroNAS system

See the [Ansible Documentation](https://docs.ansible.com/) for some of the options available.

## Examples
Run a script (as root) on your device, you can do so with the Ansible `shell` module
```
---
- hosts: localhost
  gather_facts: no
  become: yes

  tasks:
  - name: "Run a script"
    shell:
      cmd: ./main.sh
```

then create `main.sh` next to the `main.yaml` and set it as executable