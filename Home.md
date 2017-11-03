Welcome to the NCSystemDesign wiki!
# User System
   1. Estimate amount of users and frequency of activities.
   2. Calculate QPS and peak QPS: peak QPS = QPS * (any number between 2 - 10).
   3. Choose correct storage db according to QPS.
   4. User system is "read heavy" system. Read queries are much much more than write quires. For a read heavy system, we use cache to optimize it.

1. SQL vs NoSQL
   * MySQL and PosgreSQL: support roughly 1K QPS
   * MongoDB and Cassandra (those db stores data on "DISK" and read data from disk when you query something): support roughly 10K QPS
   * Memcached and Redis (those db stores data in "Memory" and read data from RAM when you query something): supports roughly 100K ~ 1M QPS

2. Consistent Hashing

3. Features in User System 
   * User sign in/ sign up
   * User data persistence and query
   * Friend relationship persistence and query
4. Common cache software
   * Memcached: doesn't support data persistence
   * Redis: support data persistence
   * Memcached vs Redis: both are really fast, in-memory data storage. both are good but redis is better. 
     1. Redis can do data persistence but memcached can't. It's actually not a big deal because we don't expect cache do data persistence. 
     2. Memory grows a little more than the size it is used every time when you insert a k-v pair to memcached. Memcached doesn't reclaim memory usage after you flush it. So if you have 256MB data in memcached and the capacity of memcache is still 256MB even though you flush everything. Redis is able to reclaim memory usage. 
     3. Redis can dump data to disk and memcached can't. 
     4. Redis inlcudes cluster support so that you can have multiple Redius nodes working as a shared storage. It is able to continue operations when some of the nodes are experiencing failures or are unable to communicate with the rest of the cluster. 
     5. In datatype, Memcached is limited to strings and Redis supports multiple data type (string, hash, list, set and sorted set...).

# Real-time Service(message system)
1. Features in message system
   * Sending and receiving messages
   * Message persistence and query
   * Type indicator

# Online Status(red/green light, user online or not)
  * User online status