# Basic Information
Nextcloud server is not secure enough and needs to be reworked. I don't know what all is running in a Docker container and what was installed outside the Docker container. There is an option to set mountpoints for Docker on a server so that Nextcloud itself runs in a Docker container but the storage is separate and Docker can access the mountpoints. <p>
I also still need to set up SSL encryption for communications to send my data securely over the Internet. LetsEncrypt can be used to create this encryption. A free provider, whose certificates you have to renew every 90 days. However, there are also Cert-Bots that do this job automatically. Security gaps, to which one should particularly pay attention, are the following: <p>
* Web server (Apache)

A VPN service can be installed on the server, so that I can set up my connection to the VPN server and then via localhost to the Nextcloud.
There is also the question of how I keep my Linux version up to date when a new version comes. <p>
