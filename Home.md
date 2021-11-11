## Useful commands

### To empty a directory:

`rm -rf ..?* .[!.]* *`

***

### Set the DATABASE_URL for a Symfony based on this docker compose file:

`DATABASE_URL="mysql://root:secret@database:3306/symfony_docker?serverVersion=8.0"`

***

### Run this for set you as owner of Symfony4/5 main files:

`sudo chown $(whoami). app;sudo chown -R $(whoami). app/src;sudo chown -R $(whoami). app/templates;sudo chown -R $(whoami). app/config`

## Based on

https://www.twilio.com/blog/get-started-docker-symfony