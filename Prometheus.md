## % Memory Used

```
(node_memory_MemTotal - node_memory_MemFree )/ node_memory_MemTotal * 100
```

## % Cpu

```
((sum(node_cpu{mode=~"user|nice|system|irq|softirq|steal|idle|iowait"}) by (instance, job)) - ( sum(node_cpu{mode=~"idle|iowait"}) by (instance,job) )   )   /  (sum(node_cpu{mode=~"user|nice|system|irq|softirq|steal|idle|iowait"}) by (instance, job)) * 100
```

http://stackoverflow.com/questions/23367857/accurate-calculation-of-cpu-usage-given-in-percentage-in-linux

According the htop source code at the time of writing:

https://github.com/hishamhm/htop/blob/master/ProcessList.c

// Guest time is already accounted in usertime
* usertime = usertime - guest;                     # As you see here, it subtracts guest from user time
* nicetime = nicetime - guestnice;                 # and guest_nice from nice time
// Fields existing on kernels >= 2.6
// (and RHEL's patched kernel 2.4...)
* idlealltime = idletime + ioWait;                 # ioWait is added in the idleTime
* systemalltime = systemtime + irq + softIrq;
* virtalltime = guest + guestnice;
* totaltime = usertime + nicetime + systemalltime + idlealltime + steal + virtalltime;

So from the following:

```
    user    nice   system  idle      iowait irq   softirq  steal  guest  guest_nice
cpu  74608   2520   24433   1117073   6176   4054  0        0      0      0
```

* PrevIdle=previdle+previowait
* Idle=idle+iowait
* PrevNonIdle=prevuser+prevnice+prevsystem+previrq+prevsoftirq+prevsteal
* NonIdle=user+nice+system+irq+softirq+steal
* PrevTotal=PrevIdle+PrevNonIdle
* Total=Idle+NonIdle
* CPU_Percentage=((Total-PrevTotal)-(Idle-PrevIdle))/(Total-PrevTotal)

## Disk

https://en.wikipedia.org/wiki/Df_(Unix)

Disk Percent Used - is off from what df returns because of how df calculates. space used / (space used + space free) However, we don't have "space used" from prometheus (free, avail, size).

### % Disk Used

```
100 *(1 - (node_filesystem_free{ filesystem="/"}  / node_filesystem_size{ filesystem="/"}) ) 
```

### % iNodes used

```
100 * (1 - (node_filesystem_files_free{filesystem="/"} / node_filesystem_files{filesystem="/"}))
```