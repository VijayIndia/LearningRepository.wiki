# Load Balancer:

Load balancer ips are directly exposed to public whereas internal servers are not exposed<br> 
In Stateful architecture, where Each machine has its own session data, Load balancer needs to redirect to the proper machine this is done through Sticky Sessions <br>


# Cache:

Types of Cache 

Cache Types|Usage|Details
--|--|--
read-through cache|Queries Cache first, if not then queries DB|details

**Memcache :**<br> 
        &emsp;&emsp;&emsp;i)When we are updating some entry in DB,we don't update that in Cache instead we delete that entry in cache because deletes are idempotent<br>
       &emsp;&emsp;&emsp;ii)its an in-memory hashtable running only on a single server, how distribution is achieved is by <br>
       &emsp;&emsp;&emsp;iii)It slightly exposes slight stale(Out-of-date) data in exchange to prevent excessive workloads in backend storage systems<br>
       &emsp;&emsp;&emsp;iv)They needed to choose between Latency of fetching cache data vs Load imposed due to cache miss<br>

 


