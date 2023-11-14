Important notes: override read only with :wq! when you finish writing

to make it so you don't have to reenter the password forever, run the following: [(due to formatting reasons, I need to send this command in google docs)](https://docs.google.com/document/d/1tNt2vp-RbpCcfOg2GuQk5qIgUtNWMHDa0IYjcU5KAxw/edit) followed by `ssh-add -t 1h`. From here, you can move between the vms through ssh without the password. To sudo without a password, modify the file (in all relevant centos vms) named `/etc/sudoers`, uncommenting the line `# %wheel ALL=(ALL)    NOPASSWD: ALL` 

For the pssh_hosts file, you need to do [user@]host[:port]. For me this would be [timothy.price@]clone2[:22]