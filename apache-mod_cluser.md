
    sudo apt-get install apache2 libapache2-mod-jk

`/etc/apache2/sites-enabled/000-default.conf`:

    <VirtualHost *:80>
        JkMount /* loadbalancer
        ...

`/etc/libapache2-mod-jk/workers.properties`:

    worker.list=loadbalancer
    
    worker.worker1.type=ajp13
	worker.worker1.host=s1
	worker.worker1.port=8009
    
	worker.worker2.type=ajp13
	worker.worker2.host=s2
	worker.worker2.port=8009
	
	worker.loadbalancer.balance_workers=ajp13_worker,worker1,worker2


