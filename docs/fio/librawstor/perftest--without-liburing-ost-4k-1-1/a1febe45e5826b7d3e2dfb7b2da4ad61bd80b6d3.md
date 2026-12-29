[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-29 17:47:26

refs/heads/mds-pg/03-dbpool-ha

[a1febe4](https://github.com/rawstor/librawstor/commit/a1febe45e5826b7d3e2dfb7b2da4ad61bd80b6d3)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2699: Tue Dec 29 17:45:44 2026
  read: IOPS=24.7k, BW=96.5MiB/s (101MB/s)(965MiB/10001msec)
    slat (nsec): min=1873, max=52448, avg=2137.91, stdev=623.18
    clat (usec): min=27, max=761, avg=38.12, stdev= 5.12
     lat (usec): min=29, max=763, avg=40.26, stdev= 5.23
    clat percentiles (usec):
     |  1.00th=[   34],  5.00th=[   34], 10.00th=[   35], 20.00th=[   35],
     | 30.00th=[   36], 40.00th=[   37], 50.00th=[   38], 60.00th=[   39],
     | 70.00th=[   40], 80.00th=[   41], 90.00th=[   43], 95.00th=[   47],
     | 99.00th=[   57], 99.50th=[   62], 99.90th=[   80], 99.95th=[   90],
     | 99.99th=[  108]
   bw (  KiB/s): min=92472, max=107168, per=100.00%, avg=98873.15, stdev=3879.46, samples=20
   iops        : min=23118, max=26792, avg=24718.15, stdev=969.86, samples=20
  lat (usec)   : 50=97.11%, 100=2.87%, 250=0.02%, 500=0.01%, 1000=0.01%
  cpu          : usr=15.24%, sys=32.64%, ctx=247080, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=247075,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2706: Tue Dec 29 17:45:44 2026
  write: IOPS=2992, BW=11.7MiB/s (12.3MB/s)(117MiB/10001msec); 0 zone resets
    slat (nsec): min=2403, max=33300, avg=3337.72, stdev=956.99
    clat (usec): min=251, max=1115, avg=330.46, stdev=40.00
     lat (usec): min=254, max=1123, avg=333.80, stdev=40.07
    clat percentiles (usec):
     |  1.00th=[  269],  5.00th=[  281], 10.00th=[  285], 20.00th=[  297],
     | 30.00th=[  310], 40.00th=[  322], 50.00th=[  330], 60.00th=[  338],
     | 70.00th=[  343], 80.00th=[  351], 90.00th=[  367], 95.00th=[  383],
     | 99.00th=[  457], 99.50th=[  537], 99.90th=[  652], 99.95th=[  701],
     | 99.99th=[  979]
   bw (  KiB/s): min=11648, max=12240, per=100.00%, avg=11975.05, stdev=141.64, samples=20
   iops        : min= 2912, max= 3060, avg=2993.65, stdev=35.47, samples=20
  lat (usec)   : 500=99.35%, 750=0.63%, 1000=0.02%
  lat (msec)   : 2=0.01%
  cpu          : usr=2.33%, sys=4.53%, ctx=29930, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,29928,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=96.5MiB/s (101MB/s), 96.5MiB/s-96.5MiB/s (101MB/s-101MB/s), io=965MiB (1012MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.7MiB/s (12.3MB/s), 11.7MiB/s-11.7MiB/s (12.3MB/s-12.3MB/s), io=117MiB (123MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/78083, sectors=16/2354928, merge=0/116647, ticks=2/122805, in_queue=122809, util=39.38%
```
