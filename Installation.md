The following process assumes that [Docker Engine](https://www.docker.com/docker-engine) and [Docker Compose](https://docs.docker.com/compose/) are correctly installed.
Otherwise, you should have a look to the [installation documentation](https://docs.docker.com/engine/installation/) before proceeding further. This is the only thing required in addition of a terminal.

## Installation
Several system dependencies are required to run the environment.
```
gem install docker-sync

brew install unison
brew install eugenmayer/dockersync/unox
brew install rsync
```

If you face the issue `You don't have write permissions for the /Library/Ruby/Gems/2.3.0 directory.`, run the following commands:
```
brew install ruby 

echo '# Install Ruby Gems to ~/gems' >> ~/.bash_profile
echo 'export GEM_HOME=$HOME/gems' >> ~/.bash_profile
echo 'export PATH=$HOME/gems/bin:$PATH' >> ~/.bash_profile
source ~/.bash_profile
```

### Add the package to development requirements
This Docker environment is available as a Composer package, and thus, can be retrieved like a PHP dependency. To add the environment as a development requirement, just type the following commands inside your project directory.
```
# Add the package to your development dependencies
composer require --dev emakinafr/docker-magento2

# Move several configuration files into your projet directory
composer exec docker-local-install

# Create the file where environment variables will be defined
cp docker/local/.env.dist docker/local/.env
```
The second command will copy several files in your project so that you can customize the environment without modifying vendor files. If you are curious about what is performed, you can check the source code of the script [here](https://github.com/EmakinaFR/docker-magento2/blob/master/bin/docker-local-install).

### Docker integration
A file called `Makefile` is copied at your project root directory during the installation. Why? Because it will allow you to manage your Docker environment along your project, from the same place, by using the `make` command.

## Customize the configuration

### Environment variables
Multiple environment variables are described inside the `docker/local/.env` file.  There is a [dedicated page](https://github.com/EmakinaFR/docker-magento2/wiki/Environment-variables) about this subject.  

### Nginx servers
A default Nginx configuration is installed at `docker/local/nginx.conf`. You are free to modify it as you want, to configure your own local domain(s) for instance. Your changes won't be reverted by an environment update.

***

## Start the environment

```bash
# Start the environment
make start
```
**That's all, you're done!** :rocket:  

If your hosts file is already updated, you can now access the custom virtual host with HTTPS (https://www.magento.localhost/ by default).