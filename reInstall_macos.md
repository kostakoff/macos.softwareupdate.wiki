## ansible reinstall mac os

* ansible hosts

```yaml
macmachines:
  hosts:
    macos-vm1:
      ansible_host: 192.168.0.61
      ansible_user: admin

  vars:
    ansible_python_interpreter: /opt/homebrew/bin/python3

```

* ansible playbook

```yaml
- hosts: macmachines
  gather_facts: false
  tasks:
    - name: Disable all automatic updates
      become: true
      softwareupdate_auto_settings:
        automatic_check_enabled: false
        automatic_download: false
        automatically_install_macos_updates: false
        config_data_install: false
        critical_update_install: false
        app_auto_update: false

    - name: List macOS installers
      softwareupdate_list_installers:
        latest_only: true
        version_pattern: '^14\.'
      register: installers_result

    - debug:
        var: installers_result.installers

    - name: Download a specific macOS installer by version
      softwareupdate_download_osapp:
        version: "{{ installers_result.installers[0].version }}"
      register: download_result

    - debug:
        var: download_result

    - name: Install macOS from full installer
      softwareupdate_osinstall:
        version: 14
        username: "admin"
        password: "newlife"
```
