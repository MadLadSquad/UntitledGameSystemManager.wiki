Recently, the larger [LXD](https://canonical.com/lxd) project was transferred to Canonical. Due to a change in licensing after the transition, LXD is no longer viable to use, however a fork of [LXD](https://canonical.com/lxd) called [incus](https://linuxcontainers.org/incus/) was made by the original development team, which we can safely consume.

However, this means that updating the manager is not as straight forward as it may seem. In this guide, we will help you transition your `v1.X.X.X` install to `v2.X.X.X`

## Install incus
First, install incus:

1. Gentoo: `root # emerge incus`
1. Arch: `root # pacman -S incus`
1. Ubuntu: `root # apt install incus`

After that, make sure your user is in the `incus` and `incus-admin` groups:

1. `root # usermod -a -G incus,incus-admin my-user`

At this point, it is recommended to reboot/log out of the session to update the groups.

Finally, start the Incus daemon and start it by default:
1. OpenRC: `root # /etc/init.d/incus start && rc-service add incus default`
1. SystemD: `root # systemctl start incus.service && systemctl enable incus.service`

Next, set up the incus daemon:
1. Initialise the daemon: `incus admin init --auto --storage-backend=dir`
1. Set up the network bridge settings: `incus network set incusbr0 ipv6.nat=false ipv6.address=none`
1. Restart the daemon: 
   1. OpenRC: `root # /etc/init.d/incus restart`
   1. SystemD: `root # systemctl restart incus.service`

## Transfer containers from LXD to Incus
First, we have to connect LXD with Incus:
1. Configure them to listen on the same network: `lxc config set core.https_address :8444 && incus config set core.https_address :8443`
1. Add LXD remote in Incus: `incus remote add my-lxd unix:///var/lib/lxd/unix.socket`. Note: the location may be different, i.e. `/var/snap/lxd/common/lxd/`
1. List the LXD containers from Incus: `incus list my-lxd:`. If all is successful, they should appear.
1. Stop all active LXD containers using: `lxc stop <container-name-here>`
1. Transfer the container: `incus move my-lxd:<container-name-here> local:`
1. Finally, close the connection: `lxc config unset core.https_address && incus config unset core.https_address`

## Update the application
Now, update the application to `v2.X.X.X`. All code referencing LXD has now been transferred to incus, so nothing much has to be done.
