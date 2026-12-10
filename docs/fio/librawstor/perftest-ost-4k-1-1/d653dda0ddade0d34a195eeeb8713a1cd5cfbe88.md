[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-10 21:57:15

refs/heads/ref/nil-account-owner

[d653dda](https://github.com/rawstor/librawstor/commit/d653dda0ddade0d34a195eeeb8713a1cd5cfbe88)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16952: Thu Dec 10 21:55:53 2026
  read: IOPS=22.7k, BW=88.5MiB/s (92.8MB/s)(885MiB/10001msec)
    slat (nsec): min=1909, max=28095, avg=2174.39, stdev=614.57
    clat (usec): min=32, max=494, avg=41.63, stdev= 7.18
     lat (usec): min=34, max=498, avg=43.81, stdev= 7.36
    clat percentiles (usec):
     |  1.00th=[   37],  5.00th=[   38], 10.00th=[   38], 20.00th=[   38],
     | 30.00th=[   39], 40.00th=[   39], 50.00th=[   39], 60.00th=[   41],
     | 70.00th=[   42], 80.00th=[   45], 90.00th=[   50], 95.00th=[   55],
     | 99.00th=[   67], 99.50th=[   73], 99.90th=[   88], 99.95th=[   97],
     | 99.99th=[  269]
   bw (  KiB/s): min=81984, max=96096, per=100.00%, avg=90672.15, stdev=4005.97, samples=20
   iops        : min=20496, max=24024, avg=22668.00, stdev=1001.53, samples=20
  lat (usec)   : 50=89.85%, 100=10.11%, 250=0.03%, 500=0.01%
  cpu          : usr=20.32%, sys=22.51%, ctx=226589, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=226580,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16957: Thu Dec 10 21:55:53 2026
  write: IOPS=2224, BW=8897KiB/s (9111kB/s)(86.9MiB/10001msec); 0 zone resets
    slat (nsec): min=2792, max=44974, avg=3842.24, stdev=1476.85
    clat (usec): min=308, max=2210, avg=445.22, stdev=58.36
     lat (usec): min=311, max=2213, avg=449.06, stdev=58.47
    clat percentiles (usec):
     |  1.00th=[  347],  5.00th=[  367], 10.00th=[  379], 20.00th=[  400],
     | 30.00th=[  416], 40.00th=[  429], 50.00th=[  441], 60.00th=[  453],
     | 70.00th=[  469], 80.00th=[  486], 90.00th=[  515], 95.00th=[  537],
     | 99.00th=[  611], 99.50th=[  660], 99.90th=[  783], 99.95th=[  848],
     | 99.99th=[ 1336]
   bw (  KiB/s): min= 8296, max= 9232, per=100.00%, avg=8900.65, stdev=221.88, samples=20
   iops        : min= 2074, max= 2308, avg=2225.10, stdev=55.44, samples=20
  lat (usec)   : 500=85.99%, 750=13.85%, 1000=0.13%
  lat (msec)   : 2=0.03%, 4=0.01%
  cpu          : usr=3.32%, sys=2.38%, ctx=22247, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,22245,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=88.5MiB/s (92.8MB/s), 88.5MiB/s-88.5MiB/s (92.8MB/s-92.8MB/s), io=885MiB (928MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8897KiB/s (9111kB/s), 8897KiB/s-8897KiB/s (9111kB/s-9111kB/s), io=86.9MiB (91.1MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/56760, sectors=8/1329264, merge=0/85416, ticks=0/19208, in_queue=19210, util=36.21%
```
