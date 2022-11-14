# SSH setup and connect to the docker container


## Objective: 
We will set up SSH and connect to a docker container from the host shell.

## Motivation: 
This can be a bit tricky since most cases docker containers do not set passwords in Dockerfile or docker-compose. In such cases, we will learn how to we can SSH to a container that does not have a predefined root password configured.

## Prerequisite: 
Spin up at least one Linux-based (**ubuntu**) container.

## Future plan: 
1. Connect to a docker container from a remote server.
2. Over time we will explore SSH between Linux and windows based docker containers.
3. Create a FAQ section in order to address generic issues and solutions.

## Summary of tasks we gonna follow:
* We will create a new user in the destination machine and see how to SSH to that user
* We will learn to SSH to the root user (By default cannot SSH to the root user due to the setting "PermitRootLogin no" in /etc/ssh/sshd_config)
* we will see how to SSH without prompting for a password by sharing the SSH public key.

## SSH to a new user

Create a generic user in the destination machine:        
`useradd ubuntu1`

In order to create a root user use     
`useradd -ou 0 -g 0 ubuntu1`

Note: _using "-m" (`useradd -m ubuntu1`) would create a home directory called "ubuntu1" otherwise would share /home directory._

Grant Root Privileges (if want to),   
`usermod -aG sudo ubuntu1`

Set a password to the user "ubuntu1"     
`passwd ubuntu1`

## Installing SSH server + Client
There are a couple of SSH server & client tools available in the market. Some are open-source, and some are proprietary. This journey will move with widely used OpenSSH hence in this Ubuntu container we need to install the OpenSSH server (this tool comes with SSH client as well)        
`apt update && apt upgrade && apt install openssh-server -y`


**Verify that ssh service running**    
`service ssh status` or `systemctl status ssh`

If not running enable the ssh server and start it as follows by typing the command:     
`service ssh enable && service ssh start` or `systemctl enable ssh && systemctl start ssh`

**Now SSH from the host computer**
ssh ubuntu1@<ipaddress> (in my case 172.17.0.3 is my docker container IP)      
`ssh ubuntu1@172.17.0.3`

_Successful? not? then follow the steps again carefully and do some research as well._

***

## Now SSH from the source/host computer without using a password

**Create the SSH key Pair (In Source/host Machine)**    
`ssh-keygen`

**Copying the Source Machine's SSH Public Key to the Ubuntu Server (Destination Machine)**

**Try 1**: Will try to use build-in command to copy "id_rsa.pub" content into the destination Machine's "authorized_keys" file.      
ssh-copy-id username@remote_host      
`ssh-copy-id ubuntu1@172.17.0.3`      
**Result**: Failed!      
**Reason**: The user _ubuntu1_ does not have the required read/write privileges to the .ssh directory and file.

**Try 2**: Grant permission to the user _ubuntu1_ to its home folder      
login as root using:      
`su && chown -R ubuntu1: /home/ubuntu1 && chmod u+w /home/ubuntu1`

Back to user ubuntu1 by typing: `exit`


Try again to copy the source/host Machine's public key using:     
`ssh-copy-id ubuntu1@172.17.0.3`      
**result**: Success

Now try to SSH from the source/host machine to the destination machine. This time no password would be required since the destination Machine's ubuntu1 user already has the source Machine's SSH public key and hence can authenticate the source Machine's request accordingly. 

But to clarify destination machine's root user still does not aware of the source machine's SSH public key (see: /root/.ssh/authorized_keys in destination Machine. It's blank or does not contain the Source machine's SSH public key)

Now try with from the source/host machine,
`ssh ubuntu1@172.17.0.3`

**Try 3**: Try to SSH with the root user
`ssh root@172.17.0.3`
**Result**: Asking for a password
**Reason**: The destination Machine's root user doesn't have the source Machine's SSH public key although the destination Machine's ubuntu1 user has that. In the next section, we will see this in more detail.


***


## SSH to root user from the host machine

We will set the root password in each of the containers (if there is no password set by default). In our case ubuntu docker container.

Change/set the root password
`sudo passwd root`


Verify that SSH service running
`service ssh status` or `systemctl status ssh`

If not running enable the ssh server and start it as follows by typing the command:
`service ssh enable && service ssh start` or `systemctl enable ssh && systemctl start ssh`

Add a password
passwd root

Enable root login from ssh configuration file
`vi /etc/ssh/sshd_config`
_Set "PermitRootLogin" to "yes" which would look like "PermitRootLogin yes". Save then exit._

Restart the SSH: `systemctl restart ssh` or `service ssh restart` or `/etc/init.d/ssh start`

### Create the SSH key Pair (In Source/host Machine)
`ssh-keygen`

### Copying the Public Key to Your Ubuntu Server
ssh-copy-id username@remote_host
`ssh-copy-id root@172.17.0.3`

Now SSH to the docker container as root user### 
ssh root@<ipaddress>
`ssh root@172.17.0.3`
