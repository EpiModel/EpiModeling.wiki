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


## Setting up a SSH config File (Optional)
This is an optional but recommended step. It reduces the amount of typing/code needed to log in to the HPC and transfer files between computers.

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

## Shell Aliases
On linux, aliases are helpful shortcuts to running common commands. On the HPC, you can see a current list of your aliases by just typing `alias`. 

Some helpful aliases for monitoring your HPC jobs and the state of the HPC nodes are:

```bash
alias myq='squeue -u NETID'
alias noderep1='sinfo -o '\''%n %e %m %a %c %C'\'' '
alias noderep2='sinfo --Node --long'
alias noderep3='scontrol show node'
```

Anything that you type interactively on a repeated basis might be a good candidate for an alias.

To create a new alias, you just need to edit the `.bashrc` file in your home directory. You can do that with the text editor Vim. To edit `.bashrc`, just type:

```bash
vim .bashrc
```

This will open the file in view mode. To edit the file, type `i` to enter interactive mode. Use the cursor to edit the file at the bottom of the file (after any existing code you see in the file).

Continue editing the file as needed. When done editing, hit your escape key, then type `:wq` to save and quit. You can see any changes to your alias file with `cat .bashrc`. 

The next time you log in to the HPC, these will be loaded. You can log out and log in again to check. If loaded correctly, they should should up when you type `alias` (this will show a listing of all the currently defined aliases).
