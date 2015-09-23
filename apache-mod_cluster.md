* apache 2.2 -> mod_cluster 1.2 (recommended)
* apache 2.4 -> mod_cluster 1.3

Wildfly Cookbook - książka

https://github.com/stuartwdouglas/modcluster-example

[linux-x86_64 mod_cluster binaries](http://downloads.jboss.org/mod_cluster//1.3.1.Final/linux-x86_64/mod_cluster-1.3.1.Final-linux2-x64-so.tar.gz)

    
    mkdir tmp; cd tmp
    tar zxvf ../mod_cluster-1.3.1.Final-linux2-x64-so.tar.gz
    mv -i mod_* /usr/lib/apache2/modules/`

https://gist.github.com/slok/1543449/585706b9bab166f26d8abc3fa9d91af2d8fcb059

`/etc/apache2/mods-enabled/mod_cluster.load` (new file):


    LoadModule proxy_module /usr/lib/apache2/modules/mod_proxy.so 
    LoadModule proxy_http_module /usr/lib/apache2/modules/mod_proxy_http.so 
    LoadModule proxy_ajp_module_module /usr/lib/apache2/modules/mod_proxy_ajp.so 
    LoadModule cluster_slotmem_module /usr/lib/apache2/modules/mod_cluster_slotmem.so
    LoadModule manager_module /usr/lib/apache2/modules/mod_manager.so 
    LoadModule proxy_cluster_module/ usr/lib/apache2/modules/mod_proxy_cluster.so 
    LoadModule advertise_module /usr/lib/apache2/modules/mod_advertise.so
    
    
`/etc/apache2/mods-enabled/mod_cluster.conf`:

    CreateBalancers 1
    
    <IfModule manager_module>
        Listen 127.0.0.1:6666
        ManagerBalancerName mycluster
    
        <VirtualHost 127.0.0.1:6666>
            KeepAliveTimeout 300
            MaxKeepAliveRequests 0
            AdvertiseFrequency 5
            ServerAdvertise On
    
            <Location />
                Order deny,allow
                Allow from all
            </Location>
    
         </VirtualHost>
    
    </IfModule>
    

`/etc/apache2/sites-enabled/mod_cluser.conf`:
    NameVirtualHost *:80
    <VirtualHost *:80>
    
        ProxyPass / balancer://mycluster stickysession=JSESSIONID|jsessionid nofailover=On
        ProxyPassReverse / balancer://mycluster
        ProxyPreserveHost On
    
        <Location />
            Order deny,allow
            Allow from All
        </Location>
    
       <Location /mod_cluster-manager>
          SetHandler mod_cluster-manager
          Order deny,allow
          #Deny from all
          Allow from All
       </Location>
    
    </VirtualHost>
