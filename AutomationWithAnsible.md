# Initial Configuration
After networking our new boxes, we began the initial configuration to start our ansible development.
## Installing Ansible
Ansible can be installed on Ubuntu using:
```bash
sudo apt install ansible sshpass python3-paramiko -y
```
## Configuring Passless Deployer
To make our ansible changes run smoothly without requiring constant passwords, we gave the user passwordless SSH logins to each box and allowed the user to elevate to root without a password.

First, I created a file called ```/etc/sudoers.d/sys265:```
```bash
deployer        ALL=(ALL)        NOPASSWD: ALL
```
I then created an RSA keypair to be used with SSH logins, ensured ssh-agent was running, and added the key to our working ssh-agent:
```bash
ssh-keygen
eval $(ssh-agent)
ssh-add -t 14400
ssh-copy-id deployer@<linux_machine>
```
Finally, I verified everything was working by SSH-ing into each box and using ```sudo -i```. None of these should prompt for a password.
# Running Ansible in Ad-Hoc Mode
To get an understanding of how ansible operates, we tested one-liners, called "ad-hoc mode."
### Initialization
We first needed to create our environment and add the machines that ansible will communicate with in an inventory list.
```bash
mkdir -p ansible/roles
cd ansible/
echo ansible1-joseph >> inventory.txt
echo ansible2-joseph >> inventory.txt
```
## Running Commands
With this set, I verified ansible was working using a basic ping sweep and running a basic echo.
```bash
ansible all -m ping -i inventory.txt
ansible all -m ansible.builtin.shell -a 'echo "This is $(whoami) on $(hostname)!"' -i inventory.txt
```
By editing the inventory.txt file, I can also specify groups that each computer is assigned to:
```bash
[git]
ansible1-joseph
[apache]
ansible2-joseph
```
Now we are able to run commands that only target machines in a specific group. I performed another ping to verify:
```bash
ansible **apache** -m ping -i inventory.txt
```
*Stars added for emphasis, not included in command

The output should only return a ping from ansible2-joseph.
# Ansible Deployment with Playbooks
Playbooks are the most powerful tool in ansible and allow for just about any service to be installed and configured.
## Galaxy Installation
One central repository for ansible scripts is located at [galaxy.ansible.com](galaxy.ansible.com) which we used to test some basic playbooks. I configured both an Apache and Git playbook.
```bash
ansible-galaxy install geerlingguy.apache -p roles/
ansible-galaxy install geerlingguy.git -p roles/
```
## Playbook Creation/Execution
With our repositories installed, or "roles" as they're called, we started writing our first playbook. I created two files, [apache.yml](https://github.com/jfustolojr/SYS-265/blob/main/controller/apache.yml) and [git.yml](https://github.com/jfustolojr/SYS-265/blob/main/controller/git.yml).

One roadblock I ran into during this process was creating firewall rules. I discovered that, in order for the rules to take effect, I have to include the line ```immediate: yes``` However, I could not get the with_items loop to work, even though the sources I read had an identical structure. I solved this issue by manually adding these protocols to firewalld.

I executed the playbooks using:
```bash
ansible-playbook -i inventory.txt roles/apache.yml
ansible-playbook -i inventory.txt roles/git.yml
```
I was then able to access apache on ansible2-joseph and configure git on ansible1-joseph.
## Configuring Windows
To add Windows machines, we first need to install SSH on them. We also want the SSH shell to enter into PowerShell instead of a Command Prompt. In an Administrator PowerShell, enter:
```Powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```
We will use ansible to install Firefox, 7zip, and Notepad++ with windows_chocolatey. The playbook can be found [here](https://github.com/jfustolojr/SYS-265/blob/main/controller/windows_software.yml). In this example, we can just run the playbook and windows_chocolatey will be installed automatically. 