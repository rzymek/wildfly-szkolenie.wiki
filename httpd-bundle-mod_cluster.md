http://downloads.jboss.org/mod_cluster//1.3.1.Final/linux-x86_64/mod_cluster-1.3.1.Final-linux2-x64-ssl.tar.gz
Unpack in `/` (apache must be in `/opt/jboss/httpd`)

    systemctl stop firewalld
    
    sudo /opt/jboss/httpd/sbin/apachectl restart

`/opt/jboss/httpd/httpd/conf/httpd.conf`:

	<IfModule manager_module>
	  Listen 6666
	  ManagerBalancerName mycluster

	  <VirtualHost *:6666>
	    <Location />
	       Require ip 192.168
	    </Location>

	    KeepAliveTimeout 300
	    MaxKeepAliveRequests 0
	    ServerAdvertise on http://192.168.1.208:6666
	    AdvertiseFrequency 5
	    #AdvertiseSecurityKey secret
	    #AdvertiseGroup @ADVIP@:23364
	    EnableMCPMReceive

	    <Location /mod_cluster_manager>
	       SetHandler mod_cluster-manager
	       Require ip 192.168
	    </Location>

	  </VirtualHost>
	</IfModule>