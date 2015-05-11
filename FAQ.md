### Issue with the VirtualBox DHCP Server

Receive this message: "A host only network interface you're attempting to configure via DHCP
already has a conflicting host only adapter with DHCP enabled. The
DHCP on this adapter is..."

    VBoxManage dhcpserver remove --netname HostInterfaceNetworking-vboxnet0

### Issue with the OSX DNS Server

Guest does not seem to answser. You can try to clear osx dns cache (before yosemite)

    sudo killall -HUP mDNSResponder

Guest does not seem to answser (in yosemite). If you ping and get `127.0.53.53`

    sudo discoveryutil mdnsflushcache
    sudo discoveryutil udnsflushcaches

### SSH Issues

To get rid of ssh issues, just add this to your ~/.ssh/config:

    Host 127.0.0.1
        Port 2222
        StrictHostKeyChecking no
        UserKnownHostsFile=/dev/null

Allow ssh key forwarding in Mac OSX:

    $ ssh-add -K ~/.ssh/[your_private_key]

### Tired of typing your password required for the NFS shared folders synchronization, here's a *tip* for you.

Run the following command to edit /etc/sudoers

    $ sudo visudo

Under the section `# Cmnd alias specification`, add the following lines

    # Cmnd alias specification
    Cmnd_Alias VAGRANT_EXPORTS_ADD = /usr/bin/tee -a /etc/exports
    Cmnd_Alias VAGRANT_NFSD = /sbin/nfsd restart
    Cmnd_Alias VAGRANT_EXPORTS_REMOVE = /usr/bin/sed -E -e /*/ d -ibak /etc/exports

Then in `# User privilege specification` section, append the following line underneath `%admin  ALL=(ALL) ALL`

    %admin	ALL=(root) NOPASSWD: VAGRANT_EXPORTS_ADD, VAGRANT_NFSD, VAGRANT_EXPORTS_REMOVE

### Cache & log directories in Vagrant environment

In Vagrant environment, cache and logs are not in Symfony tree:

    /srv/<project-name>/symfony/var/cache|logs/

But here:

    /srv/<project-name>/var/cache|logs/
