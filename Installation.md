The following process assumes that [Docker Engine](https://www.docker.com/docker-engine) and [Docker Compose](https://docs.docker.com/compose/) are correctly installed.
Otherwise, you should have a look to the [installation documentation](https://docs.docker.com/engine/installation/) before proceeding further. This is the only thing required in addition of a terminal.

> For better performances with Magento2 on macOS, we suggest you to also install [Docker Machine NFS](https://github.com/adlogix/docker-machine-nfs). It adds some complexity as you are forced to use Docker Machine, but it definitely worth it.

## Installation
This Docker environment is available as a Composer package, and thus, can be retrieved like a PHP dependency. The installation process is composed of two steps: the addition of auto-scripts, and the addition of the package.

### Configure the auto-scripts
These scripts are needed to copy environment files outside the `vendor` directory. If you prefer to implement your own deployment strategy, instead of using the built-in script, you can put something else here. 
```
  "scripts": {
    "auto-scripts": [
      "bash vendor/emakinafr/docker-magento2/composer_deploy.sh ."
    ],
    "post-install-cmd": "@auto-scripts",
    "post-update-cmd": "@auto-scripts"
  }
```

### Add the package to development requirements
To add the environment as a development requirement, just type the following command inside your project directory.
```
$ composer require --dev emakinafr/docker-magento2:dev-master`
```

### Docker integration
If you already have a `Makefile` in your project directory, the installation process will suggest you to add a short snippet at the top of your Makefile. Why? Because it will allow you to manage your Docker environment along your project from the same place.

## Customize the configuration

### Environment variables
Multiple environment variables are described inside the `.env` file.  There is a [dedicated page](https://github.com/EmakinaFR/docker-magento2/wiki/Environment-variables) about this subject.  

### Nginx servers
An example configuration for Nginx is available in `nginx/servers/magento.conf`. You can describe your own in `nginx/servers/custom.conf` Your changes won't be reverted by an environment update.

### PHP configuration
The `php/conf.d/custom.ini` file describes the custom configuration that will be used by PHP. You can edit it as you want, but any change will be reverted when the environment will be updated.

***

**When you edit a configuration file (either PHP or Nginx), you have to restart your environment to let the services refresh their configuration.**

## Start the environment
```bash
$ make start
```
**That's all!** :rocket:  
If your hosts file is already updated, you can now access the custom virtual host with HTTPS.