[&lt; back](..)

# perftest-file-4k-1-1

2026-12-15 15:25:46

refs/heads/add/reconstruct-membership

[6ee68d2](https://github.com/rawstor/librawstor/commit/6ee68d2c3fcae99bbb0ccf69813bac2a2defad5d)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16875: Tue Dec 15 15:24:29 2026
  read: IOPS=458k, BW=1790MiB/s (1877MB/s)(17.5GiB/10001msec)
    slat (nsec): min=270, max=179362, avg=327.07, stdev=353.77
    clat (nsec): min=1362, max=168796, avg=1708.08, stdev=812.79
     lat (nsec): min=1673, max=181145, avg=2035.15, stdev=888.19
    clat percentiles (nsec):
     |  1.00th=[ 1528],  5.00th=[ 1560], 10.00th=[ 1560], 20.00th=[ 1592],
     | 30.00th=[ 1608], 40.00th=[ 1640], 50.00th=[ 1656], 60.00th=[ 1688],
     | 70.00th=[ 1736], 80.00th=[ 1768], 90.00th=[ 1832], 95.00th=[ 1896],
     | 99.00th=[ 2096], 99.50th=[ 2256], 99.90th=[ 8896], 99.95th=[ 9152],
     | 99.99th=[17792]
   bw (  MiB/s): min= 1679, max= 1841, per=100.00%, avg=1791.35, stdev=37.13, samples=20
   iops        : min=429842, max=471438, avg=458586.50, stdev=9505.90, samples=20
  lat (usec)   : 2=98.04%, 4=1.77%, 10=0.16%, 20=0.03%, 50=0.01%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=37.09%, sys=62.89%, ctx=68, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4583626,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16882: Tue Dec 15 15:24:29 2026
  write: IOPS=3314, BW=12.9MiB/s (13.6MB/s)(129MiB/10001msec); 0 zone resets
    slat (nsec): min=350, max=15543, avg=545.39, stdev=304.27
    clat (usec): min=209, max=2922, avg=300.92, stdev=78.57
     lat (usec): min=209, max=2923, avg=301.46, stdev=78.58
    clat percentiles (usec):
     |  1.00th=[  227],  5.00th=[  237], 10.00th=[  245], 20.00th=[  258],
     | 30.00th=[  273], 40.00th=[  281], 50.00th=[  289], 60.00th=[  297],
     | 70.00th=[  310], 80.00th=[  318], 90.00th=[  343], 95.00th=[  388],
     | 99.00th=[  660], 99.50th=[  775], 99.90th=[ 1004], 99.95th=[ 1287],
     | 99.99th=[ 1762]
   bw (  KiB/s): min=11768, max=13944, per=100.00%, avg=13263.30, stdev=458.75, samples=20
   iops        : min= 2942, max= 3486, avg=3315.70, stdev=114.67, samples=20
  lat (usec)   : 250=13.78%, 500=83.70%, 750=1.96%, 1000=0.46%
  lat (msec)   : 2=0.10%, 4=0.01%
  cpu          : usr=0.57%, sys=1.85%, ctx=33145, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,33145,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1790MiB/s (1877MB/s), 1790MiB/s-1790MiB/s (1877MB/s-1877MB/s), io=17.5GiB (18.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.9MiB/s (13.6MB/s), 12.9MiB/s-12.9MiB/s (13.6MB/s-13.6MB/s), io=129MiB (136MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/84826, sectors=16/1896496, merge=0/127614, ticks=2/20498, in_queue=20503, util=40.80%
```
