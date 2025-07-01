# Copying from a local directory on windows to a remote samba server

If your samba config is this:

    [shared-resource]
        comment = my shared files
        path = /mnt/your-point-mount
        writeable = yes
        browseable = no
        guest user = no
        valid user = your-login-samba-user

If your user in the server is not in the group of samba, login to your server open a terminal and execute

    $ sudo smbpasswd -a your-user

Now your user was included into the samba group and samba services, remember you dont need use the same password like your user login, if you want the change your samba password, just execute again the above command.

## Step 1

Create a function in the last line in your `.bashrc` or `.bash_aliases`

    function mount-mysambarecource () { 
     mount -f //ip-server/shared-resource /mnt/your-point-mount
    }

Save, and execute the source command

    $ source ~/.bashrc

Close Cygwin console

## Step 2

We need open the shared resource via explorer windows first, open your Windows explorer file and write in the direction bar

    \\ip-server\shared-resource

Press Enter and login with your samba username and password. 

You can do this adding via location network too, Open your windows explorer file, Rigth clic and **add new network location**

## Step 3

Execute in cygwin console in windows the function writed in the `.bashrc` called `mount-mysambaresource`

    $ mount-mysambaresource

Executing dryncs `./dryncs` , when you choice the destination, just write `/` and navigate to `/mnt/your-point-mount`

# Mounting a remote samba resource for fill the local database from remote Linux to your local Linux

Scenario

In the Samba server we have a dir that contain stuffs

  /mnt/disk/REPO/REPO_FILM/

And your want fill your database with the content of REPO_FILM

and the shared resource in the remote samba server is `(smb.conf)`:

    [REPODIRS]
     comment = stuffs
     path = /mnt/disk/REPO
     browseable = no
     writeable = no
     valid users = ilovesamba
     guest ok = no

Restart Samba service daemon

    $ sudo systemctl restart smbd
    $ sudo systemctl restart nmbd

if your local mdialog_conf have:

    fsourcepath2=/mnt/server-fsourcepath2/REPO_FILM

You need mount the shared resource and mount in this location `/mnt/server-fsourcepath2` the dir `REPO_FILM` is part of the remote server.

So the remote path `/mnt/disk/REPO` is the shared resource mounted in the local point `/mnt/server-fsourcepath2` and the dir `REPO_FILM` is part of the physical directory in the remote server.

## Step 1

If you have a samba user in the remote called `ilovesamba` with some `password`\
In your local machine prepare for mount with credentials like this

    $ touch ~/.smbcredentials
    $ chmod 600 ~/.smbcredentials  # this for security
    $ nano ~/.smbcredentials
    username=ilovesamba-user-in-the-remote-samba-server
    password=your-samba-password-in-the-remote-samba-server

save with ´CTRL + O , CTRL + X´´

## Step 2

Mount 

    $ sudo mkdir /mnt/server-fsourcepath2
    $ sudo mount.cifs --options credentials=~/.smbcredentials //remote-ip/REPODIRS /mnt/server-fsourcepath2

If the samba server had an resource configuration with write perm and you want mount with write mode, then:

    $ sudo mount.cifs --options iocharset=utf8,file_mode=0775,dir_mode=0775 //remote-ip/REPODIRS /mnt/server-fsourepath2

Now your have mounted and you can see the samba shared files

    /mnt/server-fsourcepath2/REPO_FILM/-ALL-THE-STUFFS-IN-THE-SAMBA-SERVER

## Step 3

Update your FILM database with dryncs, and now you can copy the content of the shared resource to anywhere if you want.

# Other example for automate the automount resources with crontab and fstab

## Step 1

Add this line to /etc/crontab for delay the service by 60 seconds for mount the samba shared resources from the network

    @reboot root /usr/bin/bash -c 'sleep 60 && /usr/bin/mount -a'

## Step 2

Add this lines by example to the /etc/fstab, this lines are mounting to the shared resources when the sistem start


    //192.168.x.x/RESOURCE    /mnt/MOUNT-POINT    cifs    uid=0,credentials=/home/user/.smbcredentials,iocharset=utf8,vers=3.0,noperm,nofail 0 0

## Step 3

    sudo systemctl daemon-reload

## Step 4 
    sudo systemctl mount -a

Or restart the system
