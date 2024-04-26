# Copying from a local directory on windows to a remote samba server

If your samba config is this:

    [resource-shared]
        comment = my shared file
        path = /mnt/your-point-mount
        writeable = yes
        browseable = no
        guest user = no
        valid user = your-login-name

## Step 1

Create a function in the last line in your .bashrc or .bash_aliases

    function mount-mysambarecource { 
     mount -f //ip-server/shared-resource /mnt/your-point-mount
    }

## Step 2

On windows, open your explorer file and write in the direction bar

    \\ip-server\shared-resource

Press Enter and enter your name login and password

## Step 3

Execute in console cygwin on windows

    $ mount-mysambaresource

Executing dryncs `./dryncs.scr` , when you choice the destination, just write `/` and navigate to `/mnt/your-point-mount`