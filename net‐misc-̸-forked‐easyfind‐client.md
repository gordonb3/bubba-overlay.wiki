net-misc/forked-easyfind-client interfaces with the easyfind dynamic DNS service

### USE flags
* dhcp: installs the dhcpcd hook scripts to update easyfind if your WAN IP changes (default: enabled)
* remote-router: installs the easyfind service to verify the public IP of your external router (default: enabled)
* systemd: installs systemd unit files instead of initd scripts (default: disabled)