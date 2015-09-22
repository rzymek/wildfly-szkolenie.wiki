
    sudo apt-get install apache2 libapache2-mod-jk

`/etc/apache2/sites-enabled/000-default.conf`:

    <VirtualHost *:80>
        JkMount /* loadbalancer
        ...

`/etc/libapache2-mod-jk/workers.properties`:

    worker.list=ajp13_worker,worker1,worker2
    
    #
    #------ ajp13_worker WORKER DEFINITION ------------------------------
    worker.worker1.type=ajp13
    worker.worker1.host=s1
    worker.worker1.port=8080
    
    worker.worker2.type=ajp13
    worker.worker2.host=s2
    worker.worker2.port=8080



