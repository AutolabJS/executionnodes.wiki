Prerequisite
------------

1. Ubuntu server 18.04 operating system.
1. Record the IP Address / domain name of the server machine. If your machine has multiple IP addresses, please use the public IP address for installation purposes. Because of ease of use, domain name (DNS) is a preferred option for hostname in all the configuration files.    
Most likely, your machine may be on a corporate private network with a gateway / proxy server / firewall connection to Internet. In that case, please use your machine's private IP address.    
You can locate the configured IP address of your machine using the following command.    
    ```
    ip addr show
    ```

Installation
------------

1. Download the code repository    
 `wget https://github.com/AutolabJS/executionnodes/archive/dev.zip -O enodes.zip`    
 `unzip enodes.zip`    
 `mv  executionnodes-dev enodes`
    
1. Change to deploy directory.    
 `cd enodes/deploy`

1. Configure the execution nodes by modifying `enodes` file. For non-production setups, you can leave the defaults. For production setups, at least perform the following configuration changes.
    - **Change host name** of the installation.    
        The host name of server machine is represented using `ansible_host` variable which is set to `localhost` as default. You **need to change** `ansible_host` **to either host name or IP address of the server machine**. Otherwise, the execution nodes will not be accessible to the rest of AutolabJS setup.    
        Just to be clear, the host name to be used here is the host name of the server on which the execution nodes are going to be installed. 

    - **AutolabJS config**. Set the configuration of AutolabJS as required by the following variables.     

       | Variable | Default Value | Explanation |
       |-------- |:----------:|:-----|
       | lb_hostname | ansible_host=localhost | The host name or IP address of the load balancer component. |
       | gitlab_hostname | ansible_host=localhost | The host name or IP address of the gitlab component. |
       | lb_port | 8081 | Port used by the load balancer component |
       | gitlab_port | 80 | Port used by the gitlab component |
       | gitlab_username | root | Administrator's username for GitLab |
       | gitlab_password | 12345678 | Administrator's password for GitLab |

   All the values of variables given in above table should match with the values given in `single_machine` file.

   See [AutolabJS Configuration Guide](https://github.com/AutolabJS/AutolabJS/wiki/v0.5.0-Configuration-Guide) for details of all the configuration options.

1. Install third-party software dependencies required for execution nodes. <br> Note: This step also downloads and builds the docker containers which are bulky and takes a lot of time. Due to network issues, this step might fail. You can run this step as many times as required till it succeeds.     
  `bash dependencies.sh enodes`

1. Adjust firewall settings on the AutolabJS server machine.    
   Create a UFW firewall rule such that the TCP connections from the server hosting the execution nodes are acceptable on the listening port of the load balancer component (specified by **lb_port** variable in `single_machine` file)

   OR, for verification purposes, you can disable firewall on main server of AutolabJS.    
   `sudo ufw disable`

   You are strongly encouraged to re-enable the firewall with appropriate firewall rules. Otherwise, the security of the AutolabJS system will be significantly compromised.

1. Install execution nodes:    
   `sudo ansible-playbook playbook.yml --ask-become-pass`    
   The password to be provided is that of sudo user of the machine.    
   Ansible installs the execution node components of AutolabJS. If the previous step executes successfully, the **installation is complete**.

1. Add the new execution nodes to the load balancer config file.    
    The config file to change is `/opt/autolabjs/deploy/configs/load_balancer/nodes_data_conf.json`. You can read the [JSON docs](https://github.com/AutolabJS/AutolabJS/wiki/v0.5.0-JSON-files-documentation#load_balancernodes_data_confjson) page for further details on the config file of the load balancer. This config file exists on the main AutolabJS server.

1. Restart the load balancer component.    
   On the main AutolabJS server, execute the following command.    
   `sudo docker restart loadbalancer`
   With restart, the load balancer uses the new configuration file.

1. You can follow the above steps to deploy additional execution nodes on as many servers as you want.

## Further Steps ##
1. In case of installation failure due to incorrect configuration, please uninstall and then try to reinstall.    
    1. The uninstall command is:    
      `ansible-playbook uninstall.yml --ask-become-pass`    
   The username and the password to be provided are the credentials of sudo user of the machine.
    
    1. Repeat the installation step-(5) given above to install the execution nodes again.

1. Installation creates containers for execution nodes. For further information on managing these containers see [container maintenance](https://github.com/AutolabJS/AutolabJS/wiki/v0.5.0-Container-Maintenance) page.

