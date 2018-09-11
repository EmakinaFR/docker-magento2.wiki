The following process assumes that [Docker Engine](https://www.docker.com/docker-engine) and [Docker Compose](https://docs.docker.com/compose/) are correctly installed.
Otherwise, you should have a look to the [installation documentation](https://docs.docker.com/engine/installation/) before proceeding further. This is the only thing required in addition of a terminal.

_For better performances with Magento2 on macOS, we suggest you to also install [Docker Machine NFS](https://github.com/adlogix/docker-machine-nfs). It adds some complexity as you are forced to use Docker Machine, but it definitely worth it._

## Clone the repository
```bash
$ git clone git@github.com:EmakinaFR/docker-magento2.git magento2
```
Pay attention to the name of the directory where you are cloning the project: it will be the prefix of your containers. That's why we remove `docker-` in the example above. It didn't make sense to have a container with this kind of prefix...

It's also possible to download it as a [ZIP archive](https://github.com/EmakinaFR/docker-magento2/archive/master.zip). 

## Configure the environment
Several environment variables are available to let you customize the environment. If nothing is defined prior to the environment starting, these values will be used. To edit them, have a look to the file `.env.dist` and make a copy called `.env`.

Don't forget that the environment needs to be rebuilt when an environment variable is modified.
```
##### BLACKFIRE
BLACKFIRE_PORT=8707
BLACKFIRE_LOG_LEVEL=4
BLACKFIRE_SERVER_ID=
BLACKFIRE_SERVER_TOKEN=
BLACKFIRE_CLIENT_ID=
BLACKFIRE_CLIENT_TOKEN=

##### MYSQL
MYSQL_ALLOW_EMPTY_PASSWORD=1
MYSQL_ROOT_PASSWORD=
MYSQL_USER=
MYSQL_PASSWORD=
MYSQL_DATABASE=
```

## Customize the environment
Multiple things are shared between the host and the container to make the local development easier. Here is a summary, but you can also see them in the `docker-compose.yml` file.

* `~/www:/var/www/html:rw,delegated` means that the `www` directory inside your home directory will be mounted as the web root in the `apache` and `php` containers. Feel free to change this mapping as it's completely subjective.
* `./apache/conf.d/magento.conf:/usr/local/apache2/conf/extra/httpd-vhosts/magento.conf:ro` means that the `magento.conf` file will be used by Apache as a configuration file. It contains the default settings for a Magento2 project and a sample for the file described below.
* `./apache/conf.d/custom.conf:/usr/local/apache2/conf/extra/httpd-vhosts/custom.conf:ro` means that the `custom.conf` file will be used by Apache as another configuration file. It doesn't exist by default and it will be created as en empty file if you didn't specify something. And it allows the addition of projects specific configuration like virtual hosts.
* `./php/conf.d/custom.ini:/usr/local/etc/php/conf.d/custom.ini:ro` means that the `custom.ini` file will be used by PHP as a configuration file. And it allows to customize the PHP settings.
* `~/.ssh:/root/.ssh:ro` means that your `.ssh` directory located on your host will be shared (in read-only) with the `php` container. If you don't plan to use Composer within the container, you can safely remove this line.

When starting a new project, the only thing to do is the virtual host creation in `custom.conf`.

## Start the environment
```bash
$ make start
```
**That's all!** :rocket:

If your hosts file is already updated, you can now access the custom virtual host with HTTPS.
