# Carrier - Project secrets

Each project has its own set of secrets, which are stored in Vault. 
By default, a project has a number of standard secrets at creation. Some of them are open - 
you may see them on the secrets page in the upper right corner - the key icon. Some of them are hidden. 
In order to override a hidden secret, you need to create a new one and then you can hide it by clicking on the lock icon.

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Project_default_secrets.png)

List of the default secrets:

`galloper_url` - DNS or IP with protocol to your Carrier deployment

`project_id` - Your project id in Galloper

`auth_token` - Access token. You have to generate it on the secrets page

List of the default hidden secrets:

`post_processor` - web hook to your post processor task - <galloper_url>/task/<post_processor_id>

`post_processor_id` - post processor task id

`control_tower_id` - control tower task id

`email_notification_id` - email notification task id

`redis_host` - Redis host (DNS or IP) without protocol

`redis_password` - Redis password

`loki_host` - Loki host (DNS or IP) with protocol

`loki_port` - Loki port (Default - 3100)

`influx_ip` - Influx host (DNS or IP) without protocol

`influx_port` - Influx port (Default - 8086)

`influx_user` - Influx user

`influx_password` - Influx password

You can create new secrets in order to use them in a test planner. 
To access a secret in a test planner, use the following syntax - {{secret.secret_name}}



