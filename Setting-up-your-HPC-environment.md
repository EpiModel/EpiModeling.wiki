## Connecting to HPC with SSH
You can use SSH keys to connect to the Emory HPC without the need to enter your password every time you connect. The steps here are first to generate a public/private ssh key pair and second to copy the key to the HPC system. We recommend following the steps [here](https://www.ssh.com/academy/ssh/keygen). 

`ssh-keygen` is used to generate the key and `ssh-copy-id` is used to copy it to the Emory HPC. For example:

```bash
ssh-keygen -f ~/.ssh/emory-hpc-key
```

will create a new key file `emory-hpc-key` in your `~/.ssh` folder. When running this command, you do not need a passphrase for this file (hit enter for no passphrase). 

For the second step, you would copy that key over to the Emory HPC with

```bash
ssh-copy-id -i ~/.ssh/emory-hpc-key NETID@clogin01.sph.emory.edu
```


## Setting up a SSH config File
Using a `config` file with your ssh further automate the process for logging in to the system. On your local computer, navigate to the `~/.ssh` folder and see if you already have a file there named `config`. If not, create one and put this block in it. 

```bash
Host sph
    HostName clogin01.sph.emory.edu
    User NETID
    ControlPath ~/.ssh/master-%r@%h:%p
    ControlMaster auto
    ControlPersist no
    ForwardX11 no
    XAuthLocation /opt/X11/bin/xauth
    Compression yes
```

Once complete, you can now connect to the HPC with only:

```bash
ssh sph
```

## Github PAT

```bash
touch ~/.Renviron
vi ~/.Renviron
```

add 

```bash
GITHUB_PAT="xxx"
```

## Shell Aliases