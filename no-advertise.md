6) MODCLUSTER000032: Listening to proxy advertisements on /224.0.1.105:23364


    ./bin/standalone.sh -b `hostname -I` -bmanagement=`hostname -I` -c standalone-full-ha.xml


    /socket-binding-group=standard-sockets/remote-destination-outbound-socket-binding=balancer:add(host=192.168.1.169, port=6666)
    /subsystem=modcluster/mod-cluster-config=configuration:write-attribute(name=proxy-url,value=/)
    /subsystem=modcluster/mod-cluster-config=configuration:list-add(name=proxies,value=balancer)
