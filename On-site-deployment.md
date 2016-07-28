Tengu has te ability to do on-site deployments. This page will collect information relevant to such deployments.

# Ports accessible from outside

If you want to bootstrap an on-site deployment using a hosted Hauchiwa, the following ports on the bootstrap-host have to be accessible by the Hauchiwa.

    17070 - Juju API
    22    - SSH

The following ports, although not required, can provide a better user experience if opened.

    80  -  Juju GUI 
    443 - Juju GUI
    8080 - Tengu-hosted OpenVPN (tcp only)

After the boostrap is complete, the hosted Hauchiwa can seed the on-site deployment with an on-site Hauchiwa. After this is done, all ports can be closed. Please note that it might be required to keep OpenVPN accessible if you want to connect to the Hauchiwa from outside the internal network.