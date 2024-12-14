# macos.softwareupdate ansible module

## Use cases

* In case if we wanna have automation update minor MacOS verison
* In case if we wanna have full controll for MacOS verison without MDM solutions

## How to install

```bash
ansible-galaxy collection install git+git@github.com:kostakoff/macos.softwareupdate.git,main --upgrade
```

## Configuration example

* [Install updates](install_updates)
* [Reinstall macOS](reInstall_macos)
