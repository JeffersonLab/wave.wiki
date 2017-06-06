# Approach for Load Testing - Based on MSDN

This is an outline of load and stress testing design.  It is based on [Load Testing - Microsoft Development Network](https://msdn.microsoft.com/en-us/library/bb924372.aspx).

The below represents a first pass at identifying metrics and performance requirements.  We'll need to discuss this further and refine the plan.

Since we're mainly concerned with the data services at this point (epicsweb, myaweb myget, etc.) there are essentially two dimensions to being busy, the number of clients and the size of the request.  I think it makes sense to test along the mixture of single client/large request -> medium number of clients / medium requests -> lots of clients / small requests.  This shows up throughout the below outline.

## Identify Performance Acceptance Criteria (POSSIBLE IDEAS)
 - myaweb (myget):
   - Min average throughput
     - MB/s data transmitted
     - Number of PV-updates/second
   - Min concurrent client load
     - Number clients
   - Max average response time
     - How to define a reasonable set of PVs?
       - PV updates per second?
 - epicsweb:
   - Min average throughput
     - MB/s data transmitted
     - Number of PV-updates/seconds
   - Min concurent client load
     - Number of clients
     - Number of client * Number of PVs?
   - Number of unique PV monitors
   - Number of non-unique PV updates to clients
   - Max averaged reponse time (over set of PVs)

##  Identify the performance-critical scenarios.
 - myaweb data services
   - Single request for lots of data all at once
   - Many requests for small amount of data
   - Mix of above
 - epicsweb data services
   - Requests that require monitoring lots of new PVs
   - Requests that require attaching to lots of currently monitored PVs
 - Real user scenarios and batch scripting scenarios
   - Requests from browsers
   - Requests from other clients (wget)
   - Other thoughts about relavent scenarios
	 - Poor client or server network connectivity?  Epicsweb buffering?
     - What if MYA or EPICS are busy?

## Identify the workload profile for distributing the entire load among the key scenarios / Identify the target load levels
 - How many users and how many PV should we be planning for?  Epicsweb?  Myaweb?
 - epicsweb and myaweb
   - lots of clients (10 - AMAP) monitoring single PV
   - some clients (10 - 1000) monitoring some PVs (2 - 50)
   - a single client monitoring lots of PVs (2 - AMAP)

## Identify the metrics that you want to collect in order to verify them against your performance objectives.

Should we use low-level (e.g. CPU load) or high-level (e.g. #clients) metrics to detect overloading?  
Probably low, but both are good to track efficiency gains in code or hardware.

From MSDN: 
>  Identify supporting metrics.  Using the same approach, you can identify lower-level metrics that focus on measuring the performance and identifying the
>  bottlenecks in the system. When identifying low-level metrics, most teams find it valuable to determine a baseline for those metrics under single-user and/
>  or normal load conditions. This helps you determine the acceptable load levels for your application. Baseline values help you analyze your application
>  performance at varying load levels and serve as a starting point for trend analysis across builds or releases. 

 - myaweb and epicsweb
   - Low-level metrics
     - response latency/update intervals - average < 0.5s, max < 1s
     - CPU Load - steady state average < #CPU
     - RAM utilization - no paging (can tune swapiness if needed), JVM considerations?
     - Buffer queue length - steady state average < #workers
     - Disk I/O
     - Network I/O
   - High level
     - request throughput?
     - #PVs monitored by epicsweb
     - #clients 
     - #PVs monitored by clients (sum_i (client_i * sum_j(pv_ij))

 - myaweb
   - response latency < 30s for myStats, < 2s for others
   - CPU Load (< #CPU),
   - RAM utilization (no paging, JVM consideration?)

 - JVM specific metrics
   - RAM utilization
   - Request servicing thread pool
   - Others?

 - Apache
   - Request servicing thread pool
   - Others?


## Design tests to simulate the load.
 - jMeter?  Artillery?

## Use tools to implement the load according to the designed tests, and capture the metrics.
 - jMeter?  Artillery?

## Analyze the metric data captured during the tests.
 - Do we meet minimum performance requirements?
 - Can we identify bottlenecks in the application or hardware resources?
 - If we can ID bottlenecks, can we gracefully handle or at least alert on 
   periods of peak activity?
