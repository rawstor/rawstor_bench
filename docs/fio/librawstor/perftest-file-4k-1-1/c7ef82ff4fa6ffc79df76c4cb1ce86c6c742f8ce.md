[&lt; back](..)

# perftest-file-4k-1-1

2026-12-23 12:19:43

refs/heads/fix/resync-across-close

[c7ef82f](https://github.com/rawstor/librawstor/commit/c7ef82ff4fa6ffc79df76c4cb1ce86c6c742f8ce)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16695: Wed Dec 23 12:14:49 2026
  read: IOPS=398k, BW=1554MiB/s (1629MB/s)(15.2GiB/10001msec)
    slat (nsec): min=331, max=222776, avg=405.40, stdev=539.79
    clat (nsec): min=1442, max=252231, avg=1933.48, stdev=1205.10
     lat (nsec): min=1832, max=252631, avg=2338.88, stdev=1327.90
    clat percentiles (nsec):
     |  1.00th=[ 1640],  5.00th=[ 1688], 10.00th=[ 1736], 20.00th=[ 1768],
     | 30.00th=[ 1816], 40.00th=[ 1848], 50.00th=[ 1880], 60.00th=[ 1912],
     | 70.00th=[ 1960], 80.00th=[ 2008], 90.00th=[ 2064], 95.00th=[ 2128],
     | 99.00th=[ 2416], 99.50th=[ 2640], 99.90th=[10048], 99.95th=[15040],
     | 99.99th=[57600]
   bw (  MiB/s): min= 1434, max= 1591, per=100.00%, avg=1554.77, stdev=43.57, samples=20
   iops        : min=367180, max=407362, avg=398022.50, stdev=11155.22, samples=20
  lat (usec)   : 2=79.64%, 4=20.04%, 10=0.21%, 20=0.07%, 50=0.02%
  lat (usec)   : 100=0.01%, 250=0.01%, 500=0.01%
  cpu          : usr=38.23%, sys=61.75%, ctx=79, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3977727,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16699: Wed Dec 23 12:14:49 2026
  write: IOPS=3201, BW=12.5MiB/s (13.1MB/s)(125MiB/10001msec); 0 zone resets
    slat (nsec): min=380, max=111388, avg=634.96, stdev=713.40
    clat (usec): min=208, max=16031, avg=311.42, stdev=144.80
     lat (usec): min=208, max=16032, avg=312.06, stdev=144.82
    clat percentiles (usec):
     |  1.00th=[  235],  5.00th=[  247], 10.00th=[  258], 20.00th=[  269],
     | 30.00th=[  281], 40.00th=[  293], 50.00th=[  302], 60.00th=[  310],
     | 70.00th=[  322], 80.00th=[  330], 90.00th=[  351], 95.00th=[  375],
     | 99.00th=[  660], 99.50th=[  840], 99.90th=[ 1254], 99.95th=[ 1532],
     | 99.99th=[ 3064]
   bw (  KiB/s): min=11760, max=13498, per=100.00%, avg=12812.70, stdev=494.55, samples=20
   iops        : min= 2940, max= 3374, avg=3203.05, stdev=123.64, samples=20
  lat (usec)   : 250=6.36%, 500=91.80%, 750=1.11%, 1000=0.50%
  lat (msec)   : 2=0.22%, 4=0.02%, 20=0.01%
  cpu          : usr=0.69%, sys=1.84%, ctx=32019, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,32018,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1554MiB/s (1629MB/s), 1554MiB/s-1554MiB/s (1629MB/s-1629MB/s), io=15.2GiB (16.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.5MiB/s (13.1MB/s), 12.5MiB/s-12.5MiB/s (13.1MB/s-13.1MB/s), io=125MiB (131MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/81996, sectors=16/1874864, merge=0/123300, ticks=2/23405, in_queue=23410, util=40.16%
```
