* apache 2.2 -> mod_cluster 1.2
* apache 2.4 -> mod_cluster 1.3

[linux-x86_64 mod_cluster binaries](http://downloads.jboss.org/mod_cluster//1.3.1.Final/linux-x86_64/mod_cluster-1.3.1.Final-linux2-x64-so.tar.gz)

    
    mkdir tmp; cd tmp
    tar zxvf ../mod_cluster-1.3.1.Final-linux2-x64-so.tar.gz
    mv -i mod_* /usr/lib/apache2/modules/`

`/etc/apache2/mods-available/mod_cluster.load` (new file):


    LoadModule proxy_module /usr/lib/apache2/modules/mod_proxy.so 
    LoadModule proxy_http_module /usr/lib/apache2/modules/mod_proxy_http.so 
    LoadModule proxy_ajp_module_module /usr/lib/apache2/modules/mod_proxy_ajp.so 
    LoadModule cluster_slotmem_module /usr/lib/apache2/modules/mod_cluster_slotmem.so
    LoadModule manager_module /usr/lib/apache2/modules/mod_manager.so 
    LoadModule proxy_cluster_module/ usr/lib/apache2/modules/mod_proxy_cluster.so 
    LoadModule advertise_module /usr/lib/apache2/modules/mod_advertise.so
    