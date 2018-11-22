The following process assumes that [Docker Engine](https://www.docker.com/docker-engine) and [Docker Compose](https://docs.docker.com/compose/) are correctly installed.
Otherwise, you should have a look to the [installation documentation](https://docs.docker.com/engine/installation/) before proceeding further. This is the only thing required in addition of a terminal.

> For better performances with Magento2 on macOS, we suggest you to also install [Docker Machine NFS](https://github.com/adlogix/docker-machine-nfs). It adds some complexity as you are forced to use Docker Machine, but it definitely worth it.

## Installation
This Docker environment is available as a Composer package, and thus, can be retrieved like a PHP dependency.

### Add the package to development requirements
To add the environment as a development requirement, just type the following commands inside your project directory.
```
$ composer require --dev emakinafr/docker-magento2
$ composer exec docker-local-install
```
The second command will copy several files in your project so that you can customize the environment without modifying vendor files. If you are curious about what is performed, you can check the source code of the script [here](https://github.com/EmakinaFR/docker-magento2/blob/master/bin/docker-local-install).

### Docker integration
A file called `Makefile` is copied at your project root directory during the installation. Why? Because it will allow you to manage your Docker environment along your project, from the same place, by using the `make` command.

## Customize the configuration

### Environment variables
Multiple environment variables are described inside the `docker/local/.env.dist` file.  There is a [dedicated page](https://github.com/EmakinaFR/docker-magento2/wiki/Environment-variables) about this subject.  

### Nginx servers
A default Nginx configuration is installed at `docker/local/nginx.conf`. You are free to modify it as you want, to configure your own local domain(s) for instance. Your changes won't be reverted by an environment update.

***

## Start the environment
> Be sure to have a `docker/local/.env` file before starting the environment. Otherwise, you will receive an error saying that the file is missing. 😉 

```bash
$ make start
```
**That's all!** :rocket:  

If your hosts file is already updated, you can now access the custom virtual host with HTTPS (https://www.magento.localhost/ by default).