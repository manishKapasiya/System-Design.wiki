CAP Theorem :
* Consistency , Availability, Partition Tolerance.
* CP or AP.

Consistency Patterns : 
With multiple copies of the same data, we are faced with options on how to synchronize them so clients have a consistent view of the data. Every read receives the most recent write or an error.

* Weak Consistency : After a write, reads may or may not see it. if you are on a phone call and lose reception for a few seconds, when you regain connection you do not hear what was spoken during connection loss.
* Eventual Consistency : After a write, reads will eventually see it (typically within milliseconds). Data is replicated asynchronously. This approach is seen in systems such as DNS and email.
* Strong Consistency : After a write, reads will see it. Data is replicated synchronously.This approach is seen in file systems and RDBMSes. Strong consistency works well in systems that need transactions.

Availability Patterns : 
* fail-over and replication
* Fail - over : Active Passive and Active Active
* Active Passive : Also known as Master slave failover. Only active server handles the traffic.
* Active Active : Both servers take the traffic, spreading the load b/w them. Master-Master failover.
* Disadvantage : Potential loss of data.
* Replication : Master-slave and Master-Master
* Availability in parallel vs in sequence

DNS : Domain Name System
CDN : Content Delivery Network
* Your servers do not have to serve requests that the CDN fulfills
* Push CDNs
* Pull CDNs
* Akamai vs Amazon CloudFront
Load Balancer : 
* Preventing requests from going to unhealthy servers, Preventing overloading resources, Helping eliminate single points of failure.
* SSL termination, Session persistence.
* Random, Least loaded, Session/cookies, Round robin or weighted round robin, Layer4 and Layer7.


