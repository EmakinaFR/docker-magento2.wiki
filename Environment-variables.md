## Environment variables
Multiple environment variables are described inside the `docker/local/.env` file. They have a crucial role because a lot of features depend on them. Edit the `docker/local/.env` file with your needs.

### DOCKER_PHP_IMAGE
Defines which image will be used for the `php` container : 8.1, 8.0, 7.4...

### DOCKER_MYSQL_IMAGE
Defines which image will be used for the `mysql` container.

### DOCKER_ELASTICSEARCH_IMAGE
Defines which image will be used for the `elasticsearch` container.

### DOCKER_REDIS_IMAGE
Defines which image will be used for the `redis` container.

### BLACKFIRE_*
Defines the credentials needed to locally profile your application. You'll find more details in the [official documentation](https://blackfire.io/docs/integrations/docker).

### MYSQL_*
Defines the credentials needed to locally setup MySQL server. You'll find more details in the [official documentation](https://store.docker.com/images/mysql#environment-variables).
