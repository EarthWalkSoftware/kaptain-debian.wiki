### Internal Documentation

Included in the container is a copy of the _man page_ (manual pages) and _info_ (information document).

#### manual pages (man)  

1. kaptain-debian is not running.  

    docker run --name=kaptain --rm -it earthwalksoftware/kaptain-debian man kaptain  

2. kaptain-debian is running (with --name=kaptain)  

    docker exec -it kaptain man kaptain  

#### information document (info)  
The _info_ document is a copy of the original Kaptain documentation.  

1. kaptain-debian is not running.  

    docker run --name=kaptain --rm -it earthwalksoftware/kaptain-debian info kaptain  

2. kaptain-debian is running (with --name=kaptain)  

    docker exec -it kaptain info kaptain  


