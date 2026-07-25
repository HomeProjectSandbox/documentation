# Homelab pihole setup

## Setup pihole for homelab

### Run with docker


### Use Pi-hole as your DNS server


### Store the manual settings
When it comes to storing your Pi-hole manually configured settings, you have a few options. Here are a few ideas:
- Create a separate repository for Pi-hole settings
    - Create a new GitHub repository (e.g., `pihole-config`) and add a `README.md` file to explain what's inside.
    -  Store your Pi-hole configuration files (e.g., `pihole-FTL.json`, `pihole-blocklist.json`, etc.) in the repository.
    - Add a `.gitignore` file to ignore any sensitive files (e.g., logs, credentials).
- Use a subdirectory within an existing repository
- Use a dedicated configuration management tool
    - Tools like `Ansible`, `Puppet`, or `SaltStack` allow you to manage and version control your configuration files, including Pi-hole settings.



pihole service (docker): https://github.com/HomeProjectSandbox/homelab_docker/tree/main/services/pihole
config : https://github.com/HomeProjectSandbox/homelab_docker_config