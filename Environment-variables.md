## Environment variables
Multiple environment variables are described inside the `.env` file. They have a crucial role because a lot of features depend on them. Here are more details.

### DOCKER_PHP_IMAGE
Defines which image will be used for the `php` container. There are three possible values: `magento2_php`, `magento2_php_blackfire` or `magento2_php_xdebug`. And the last one is the default.

### BLACKFIRE_*
Defines the credentials needed to locally profile your application. You'll find more details in the [official documentation](https://blackfire.io/docs/integrations/docker).

### MYSQL_*
Defines the credentials needed to locally setup MySQL server. You'll find more details in the [official documentation](https://store.docker.com/images/mysql#environment-variables).
