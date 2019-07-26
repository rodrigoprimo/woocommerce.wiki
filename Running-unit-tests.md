## Running unit tests in VVV

Unit tests are ran using [phpunit](https://packagist.org/packages/phpunit/phpunit). We install this as one of our Composer dependencies, so if you've followed the steps above, the following should work for you. 

1. Log into the Vagrant virtual machine from vagrant-local directory
    ```sh
    $ vagrant ssh
    ```
    
2. In the Vagrant VM, go to the WooCommerce directory. If you've not yet installed composer, do so now.
    ```sh
    $ cd /srv/www/wordpress-local/public_html/wp-content/plugins/woocommerce
    $ composer install
    ```
    
3. You can now run unit tests using the following command:
    ```sh
    $ ./vendor/bin/phpunit
    ```
    
7. It should finish with something like:
    > Time: 2.5 minutes, Memory: 84.25MB
    >
    > OK (1404 tests, 5226 assertions)
