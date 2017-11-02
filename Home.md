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
    public class Java {
    }
# Real-time Service(message system)
1. Features in message system
   * Sending and receiving messages
   * Message persistence and query
   * Type indicator

# Online Status(red/green light, user online or not)
  * User online status