Welcome to the front-page wiki!

The front-page source code is currently hosted on the `companion.ac.uk` server. It is served by nginx, and its config is located at `/etc/nginx/sites-available/companion.ac.uk`

### Updating source code
Source code is located at `/var/www/companion.ac.uk/`. You'll notice that ownership of this directory is with `www-data` user. In order to issue git commands (pull, diff, etc) you will need to be logged in as a user with sudo, and issue commands with `sudo -u www-data` as a prefix, e.g.

    sudo -u www-data git pull