# Ansxiety

![alt text](logo.png)

Ansxiety is a proxy configuration program that uses Ansible scripts to configure **Bouncing** and **Forward** servers for red team operations, penetration testing, and bug bounty hunting.

### Built With
[![Icons](https://readme-icons.com/api/icons?i=ansible)](https://readme-icons.com)

## Table of Contents
- [About](#about)
- [Requirements](#requirements)
- [Install & Configuration](#install--configuration)
- [Quickstart](#quickstart)
- [Feedback and Contributions](#feedback-and-contributions)
- [License](#license)
- [Contact](#contact)

## 🚀 About 

**Ansxiety** simplifies server set up and configuration with the use of [Ansible](https://www.redhat.com/en/ansible-collaborative). Instead of repeatedly configuring and installing various pentesting tools (Metasploit, Nmap, Hydra), Ansxiety follows traditional Ansible YAML / Hosts files to install and configure applications from user input.

*Whether you are familiar with Ansible or not, this program will be easy to use!*

- Installs FOSS security applications
- GPLv3
- Simple configuration and ease of use

![alt text](Ansxiety.png)

## Requirements

* **Ansxiety** works best with proxy servers. Ideally two Debian / Ubuntu SSH servers (one bouncing server -> one forward proxy), should be enough but more is encouraged. Any VPS will do (DigitalOcean, ServersGuru, AWS) use the provider that fits your needs the best (and wallet too)!

* **Ansible** must be installed for this program to work. Install with your package manager or via pipx. 
    
    ```sudo apt install ansible -y``` 

    ```pipx install --include-deps ansible```

## Install & Configuration

* Clone repo via git

    ```git clone https://github.com/S1aX0r/Ansxiety.git```

* Change to Ansxiety Directory

    ```cd Ansxiety```

* Edit hosts file for bouncing servers

    ```[TEXT EDITOR] hosts``` *example ->* ```nvim hosts```

    * Under the section "[bouncing_servers]" enter your bouncing server IP's

        ```
        [bouncing_servers]
        132.200.122.87
        98.125.86.129
        ```
    * Under the section "[bouncing_servers:vars]" enter key file path and username

        ```
        ansible_user='bouncer'
        ansible_ssh_private_key_file=/home/user/.ssh/id_ed25519
        ```

## Quickstart

* Run **bouncing.yml** via ansible-playbook with hosts on your local system

    ```ansible-playbook -i bouncing_hosts bouncing_servers.yml```

* **bouncing_servers.yml** will do the following to your bouncing servers:

    - OS Detection
    - Update & full-upgrade system
    - Autoremove & Autoclean packages
    - Installs necessary applications:
        - Ansible
        - Terraform
        - Docker
        - Containerd
        - Nmap
        - Curl
    - System reboot when finished

* Run **update_bouncing_serves.yml** to update servers

    ```ansible-playbook -i bouncing_hosts update_bouncing_servers.yml```

### Optional Configurations
It is optional to add only one bouncing server host to the hosts file:

**Local -> Bouncing Server I**
```
[bouncing_servers]
132.200.122.87
```
Then run the Ansible command again. 

```ansible-playbook -i bouncing_hosts bouncing_servers.yml```

This will only configure one bouncing server, but the local **bouncing_server.yml** and the **bouncing_hosts** file can be transferred to separate bouncing servers and configured for the correct host.

You can transfer the files via [SFTP](https://www.geeksforgeeks.org/computer-networks/sftp-file-transfer-protocol/), [SCP](https://www.geeksforgeeks.org/linux-unix/scp-command-in-linux-with-examples/), or other file transfer methods.

On **Bouncing Server I** configure "**bouncing_hosts**" for the second bouncing server:

**Bouncing Server I -> Bouncing Server II**
```
[bouncing_servers]
98.125.86.129
```
Execute the Ansible command again:

```ansible-playbook -i bouncing_hosts bouncing_servers.yml```

Now Bouncing Server I will do the updates and installs as needed on Bouncing Server II. 

### Password Login

Majority of VPS providers use SSH key based authentication. It's recommended that all private keys be password protected.

Or you may be asked to provide a password to login to your SSH server.

To use the Ansible playbook with password protected ssh keys or password authentication add the flag **-k**.

```ansible-playbook -i bouncing_hosts bouncing_servers.yml -k```

Then enter your password and the playbook should run. 

*NOTE: Your password will be written in plaintext! Remove $HISTFILE when done!*

## Feedback and Contributions

All feedback and contributions are welcome. If you feel there are security issues or code improvements fork the repo and merges will be approved if needed.

## License

GPLv3 refer to LICENSE file.

## Contact

Leave messages within forks
