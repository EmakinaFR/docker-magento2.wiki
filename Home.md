This repository allows the creation of a Docker environment that meets
[Magento2](http://devdocs.magento.com/guides/v2.2/install-gde/system-requirements-tech.html) requirements.

## Architecture
![Architecture overview](https://github.com/EmakinaFR/docker-magento2/blob/master/docs/architecture.png "Architecture")

## Services
* `blackfire`: [blackfire/blackfire:2](https://hub.docker.com/r/blackfire/blackfire/) image (application profiling).
* `elasticsearch`: [docker.elastic.co/elasticsearch/elasticsearch:7.6](https://github.com/EmakinaFR/docker-magento2/blob/master/elasticsearch/Dockerfile) custom image with some plugins (search engine).
* `maildev`: [djfarrelly/maildev:latest](https://hub.docker.com/r/djfarrelly/maildev/) image (emails debugging).
* `mysql`: [mysql:8.0](https://store.docker.com/images/mysql) image (Magento database).
* `nginx`: [nginx:1.15-alpine](https://github.com/EmakinaFR/docker-magento2/blob/master/nginx/Dockerfile) custom image with HTTPS (web server).
* `php` : [ajardin/php:7.4](https://github.com/origamiphp/docker-images/tree/main/php) custom image with additional extensions and Composer.
* `redis`: [redis:6.2-alpine](https://store.docker.com/images/redis) image (Magento session and caches).

## Documentation
> In order to make things more readable, and maintainable, the documentation has been migrated to
the [repository Wiki](https://github.com/EmakinaFR/docker-magento2/wiki). Where you will find all details about the 
installation process along the available instructions for the day-to-day work. 