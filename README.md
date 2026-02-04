# Kong api gateway deployment with konga UI
## 
I'm installing and running the gateway, the database, and the admin UI on ubuntu. depending on you machine OS your are going to download the community edition from this link[https://cloudsmith.io/~kong/repos/].
Kong community edition is not supported after version 3.9.x, its `gateway-39` on the website. I've added the version of the binary I'm using to the repo.
## commands to run the kong api 
```
wget https://packages.konghq.com/public/gateway-39/deb/debian/pool/bookworm/main/k/ko/kong_3.9.1/kong_3.9.1_amd64.deb
```
navigate to where the file is and unpack it. when unpacking, you might need to install missing dependencies
```
dpkg -i kong_3.9.1_amd64.deb
```
what you need to do next is navigate to the configuration file in `/etc/kong`
and you will find a file with the name `kong.conf.default` you need to copy it to a file `kong.conf`
```
sudo cp kong.conf.default kong.conf
```

