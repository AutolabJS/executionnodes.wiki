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
 `unzip AutolabJS.zip`    
 `mv AutolabJS-autolabjs-v0.5.0 AutolabJS`    
1. Change to deploy directory.    
 `cd AutolabJS/deploy`

1. Configure the software by modifying `single_machine` file. For non-production setups, you can leave the defaults. For production setups, at least perform the following configuration changes.
    - **Change host name** of the installation.    
        The host name of server machine is represented using `ansible_host` variable which is set to `localhost` as default. You **need to change** `ansible_host` **to either host name or IP address of the server machine**. Otherwise, the AutolabJS installation will not be accessible on other computers. 

    - **change the default passwords**. The four passwords to change are:     

       | Password for | Variable | Default Value | Explanation |
       |-------- |:----------:|:-----:|:-----|
       | Database | mysql_root_pass | root | Root password for MySQL DB |
       | Gitlab | gitlab_password | 12345678 | Root password for GitLab |
       | Course IC | ms_admin_pass | 12345678 | Course Instructor's password for updating labs on website |
       | Root Certificate |password | autolabjs | Password for Root CA certificate |

   See [Configuration Guide](https://github.com/AutolabJS/AutolabJS/wiki/v0.5.0-Configuration-Guide) for details of all the configuration options.

1. Install third-party software dependencies required for AutolabJS. <br> Note: This step also downloads and builds the docker containers which are bulky and takes a lot of time. Due to network issues, this step might fail. You can run this step as many times as required till it succeeds.     
  `bash dependencies.sh single_machine`

1. Install AutolabJS software:    
   `sudo ansible-playbook playbook.yml --ask-become-pass`    
   The password to be provided is that of sudo user of the machine.    
   Ansible installs all the components of AutolabJS. If the previous step executes successfully, the **installation is complete**.


## Further Steps ##
1. Remember to successfully complete the [post-install checklist](https://github.com/AutolabJS/AutolabJS/wiki/v0.5.0-Post-install-checklist).
1. In case of installation failure due to incorrect configuration, please see the [FAQ](https://github.com/AutolabJS/AutolabJS/wiki/v0.5.0-Administrator-FAQs) page to see if you can resolve the error. If not, you can run the following commands to uninstall AutolabJS.    
    1. The uninstall command is:    
      `ansible-playbook uninstall.yml --ask-become-pass`    
   The username and the password to be provided are the credentials of sudo user of the machine.
    
    1. Repeat the installation step-(5) given above to install AutolabJS again.

1. Installation creates containers for main server, load balancer, execution node, data base and Gitlab. For further information on managing these containers see [container maintenance](https://github.com/AutolabJS/AutolabJS/wiki/v0.5.0-Container-Maintenance) page.

