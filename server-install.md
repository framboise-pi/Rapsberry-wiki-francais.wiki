- `sudo apt install apache2`
- `sudo chown -R pi:www-data /var/www/html/`
- `sudo chmod -R 770 /var/www/html/`

- `sudo apt install php php-mbstring`
- `sudo rm /var/www/html/index.html`
- `echo "<?php phpinfo(); ?>" > /var/www/html/index.php`

- sudo apt install php libapache2-mod-php
- sudo systemctl restart apache2