# Setup
## Basics
Set up basic dns configurations for your Ubuntu dns server and client using [this guide](https://github.com/ethanallis/UTLGCapstone/blob/main/Ubuntu%2020.04%20LTS/Ubuntu20.04LTS.adoc).

## DNS RPZ
After your basic bind dns server configurations and your client have been set up, follow [this guide](https://www.linuxbabe.com/ubuntu/set-up-response-policy-zone-rpz-in-bind-resolver-on-debian-ubuntu) to set up your RPZ files.

In the /etc/bind/db.rpz.local file you can list all of the domains you want blocked using this format:

`example.com A 127.0.0.1`

`*.example.com A 127.0.0.1`

# Testing
After adding your hlocked domains, saving /etc/bind/db.rpz.local and restarting the bind9 service any attempts to ping the blocked domains will get responses from the localhost instead.

![image](https://user-images.githubusercontent.com/54853006/165995690-90c24e8e-ed4f-4257-b32f-3b419fde2663.png)

And attempts to browse to these domains on the client machine will say it is unable to connect.

![image](https://user-images.githubusercontent.com/54853006/165995616-5ccdc081-3545-4aa7-aa17-6f173fde1d14.png)
