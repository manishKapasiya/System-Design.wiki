https://www.youtube.com/watch?v=-W9F__D3oY4

Topics covered:
Vertical scaling
Horizontal scaling
Caching
Load balancing
Database replication
Database partitioning

Brief :

1) Hard disks : HDD vs SDD
2) Shared Storage : RAID : RAID0, RAID1, RAID5, RAID6, RAID10
3) MySQL Query Cache : query_cache_type=1 in mysql.cnf file
4) Memcached : FIFO , LRU , 
5) Myisam vs InnoDB
6) Master - Slave : Replication Read heavy
7) Master - Master : 
8) Active-Active or Active-Passive LB
9) TCP 80, 443 , 3306
10) Speed of Cache vs Database (SQL or NoSQL) 

Review the Scalability article :
1) Clones : 
* Every server contains exactly the same codebase and does not store any user-related data, like sessions or profile pictures, on local disc or memory.
* Capistrano
2) Database : 
* SQL : Master Slave , Sharding, Denormalization, SQL Tuning.
* NoSQL : 
3) Cache :
* MemCached
* Redis
4) Asynchronous : 
* RabbitMQ
* ActiveMQ
* Kafka


