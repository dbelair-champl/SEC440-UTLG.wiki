# Setup
## Basics
Set up basic dns configurations for your Ubuntu dns server and client using [this guide](https://github.com/ethanallis/UTLGCapstone/blob/main/Ubuntu%2020.04%20LTS/Ubuntu20.04LTS.adoc).

## DNS RPZ
After your basic bind dns server configurations and your client have been set up, follow [this guide](https://www.linuxbabe.com/ubuntu/set-up-response-policy-zone-rpz-in-bind-resolver-on-debian-ubuntu) to set up your RPZ files.

In the /etc/bind/db.rpz.local file you can list all of the domains you want blocked using this format:

`example.com A 127.0.0.1`

`*.example.com A 127.0.0.1`

After adding your hlocked domains, saving /etc/bind/db.rpz.local and restarting the bind9 service any attempts to ping the blocked domains will get responses from the localhost instead.
![](https://github.com/dbelair-champl/SEC440-UTLG/blob/main/image.png?raw=true)

And attempts to browse to these domains on the client machine will say it is unable to connect.
