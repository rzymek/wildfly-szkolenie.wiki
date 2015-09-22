
    sudo apt-get install apache2 libapache2-mod-jk

`/etc/apache2/sites-enabled/000-default.conf`:

    <VirtualHost *:80>
        JkMount /* loadbalancer
        ...
