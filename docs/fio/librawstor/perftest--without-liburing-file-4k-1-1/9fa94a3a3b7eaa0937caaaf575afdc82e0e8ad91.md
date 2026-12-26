[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-26 20:57:23

refs/heads/add/register-user-data

[9fa94a3](https://github.com/rawstor/librawstor/commit/9fa94a3a3b7eaa0937caaaf575afdc82e0e8ad91)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16932: Sat Dec 26 20:56:30 2026
  read: IOPS=248k, BW=968MiB/s (1015MB/s)(9678MiB/10001msec)
    slat (nsec): min=1573, max=55164, avg=1675.21, stdev=434.02
    clat (nsec): min=1663, max=56816, avg=2096.21, stdev=512.50
     lat (nsec): min=3306, max=58469, avg=3771.43, stdev=691.94
    clat percentiles (nsec):
     |  1.00th=[ 1816],  5.00th=[ 1912], 10.00th=[ 1928], 20.00th=[ 1976],
     | 30.00th=[ 2008], 40.00th=[ 2024], 50.00th=[ 2064], 60.00th=[ 2064],
     | 70.00th=[ 2096], 80.00th=[ 2128], 90.00th=[ 2192], 95.00th=[ 2288],
     | 99.00th=[ 2864], 99.50th=[ 3376], 99.90th=[11328], 99.95th=[11584],
     | 99.99th=[17792]
   bw (  KiB/s): min=982984, max=1003615, per=100.00%, avg=991609.45, stdev=5086.75, samples=20
   iops        : min=245746, max=250903, avg=247902.45, stdev=1271.73, samples=20
  lat (usec)   : 2=26.94%, 4=72.76%, 10=0.09%, 20=0.21%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=51.59%, sys=48.39%, ctx=65, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2477620,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16938: Sat Dec 26 20:56:30 2026
  write: IOPS=2582, BW=10.1MiB/s (10.6MB/s)(101MiB/10001msec); 0 zone resets
    slat (nsec): min=2805, max=27942, avg=4247.31, stdev=1139.26
    clat (usec): min=245, max=14672, avg=381.55, stdev=269.75
     lat (usec): min=249, max=14677, avg=385.80, stdev=269.76
    clat percentiles (usec):
     |  1.00th=[  262],  5.00th=[  277], 10.00th=[  289], 20.00th=[  310],
     | 30.00th=[  326], 40.00th=[  338], 50.00th=[  351], 60.00th=[  367],
     | 70.00th=[  383], 80.00th=[  408], 90.00th=[  453], 95.00th=[  515],
     | 99.00th=[  783], 99.50th=[ 1188], 99.90th=[ 3687], 99.95th=[ 5997],
     | 99.99th=[11207]
   bw (  KiB/s): min= 9856, max=10744, per=100.00%, avg=10334.00, stdev=260.87, samples=20
   iops        : min= 2464, max= 2686, avg=2583.50, stdev=65.22, samples=20
  lat (usec)   : 250=0.07%, 500=94.28%, 750=4.50%, 1000=0.55%
  lat (msec)   : 2=0.22%, 4=0.29%, 10=0.07%, 20=0.02%
  cpu          : usr=2.80%, sys=2.86%, ctx=25833, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,25827,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=968MiB/s (1015MB/s), 968MiB/s-968MiB/s (1015MB/s-1015MB/s), io=9678MiB (10.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.1MiB/s (10.6MB/s), 10.1MiB/s-10.1MiB/s (10.6MB/s-10.6MB/s), io=101MiB (106MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/65982, sectors=0/1586224, merge=0/99849, ticks=0/9505, in_queue=9507, util=35.58%
```
