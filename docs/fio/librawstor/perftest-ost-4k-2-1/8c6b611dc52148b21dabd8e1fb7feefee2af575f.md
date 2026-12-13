[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-13 22:57:02

refs/heads/add/mds-resize-operation

[8c6b611](https://github.com/rawstor/librawstor/commit/8c6b611dc52148b21dabd8e1fb7feefee2af575f)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17162: Sun Dec 13 22:55:51 2026
  read: IOPS=38.9k, BW=152MiB/s (159MB/s)(1519MiB/10001msec)
    slat (nsec): min=519, max=83067, avg=2481.88, stdev=835.36
    clat (usec): min=20, max=1239, avg=48.60, stdev=11.06
     lat (usec): min=22, max=1243, avg=51.08, stdev=11.06
    clat percentiles (usec):
     |  1.00th=[   23],  5.00th=[   29], 10.00th=[   41], 20.00th=[   44],
     | 30.00th=[   45], 40.00th=[   46], 50.00th=[   47], 60.00th=[   49],
     | 70.00th=[   51], 80.00th=[   55], 90.00th=[   62], 95.00th=[   68],
     | 99.00th=[   79], 99.50th=[   85], 99.90th=[  104], 99.95th=[  125],
     | 99.99th=[  200]
   bw (  KiB/s): min=136104, max=167150, per=100.00%, avg=155660.50, stdev=8398.85, samples=20
   iops        : min=34026, max=41787, avg=38914.95, stdev=2099.69, samples=20
  lat (usec)   : 50=64.93%, 100=34.95%, 250=0.11%, 500=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=36.99%, sys=33.40%, ctx=183796, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=388927,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17164: Sun Dec 13 22:55:51 2026
  write: IOPS=2971, BW=11.6MiB/s (12.2MB/s)(116MiB/10001msec); 0 zone resets
    slat (nsec): min=1073, max=61232, avg=8014.84, stdev=3882.78
    clat (usec): min=401, max=5905, avg=663.61, stdev=168.97
     lat (usec): min=409, max=5918, avg=671.62, stdev=168.64
    clat percentiles (usec):
     |  1.00th=[  474],  5.00th=[  506], 10.00th=[  529], 20.00th=[  562],
     | 30.00th=[  586], 40.00th=[  603], 50.00th=[  627], 60.00th=[  652],
     | 70.00th=[  685], 80.00th=[  742], 90.00th=[  857], 95.00th=[  938],
     | 99.00th=[ 1090], 99.50th=[ 1188], 99.90th=[ 2212], 99.95th=[ 3621],
     | 99.99th=[ 5735]
   bw (  KiB/s): min=11543, max=12240, per=100.00%, avg=11891.10, stdev=172.27, samples=20
   iops        : min= 2885, max= 3060, avg=2972.70, stdev=43.15, samples=20
  lat (usec)   : 500=3.75%, 750=77.37%, 1000=16.36%
  lat (msec)   : 2=2.42%, 4=0.08%, 10=0.04%
  cpu          : usr=7.68%, sys=5.95%, ctx=28726, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,29715,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=152MiB/s (159MB/s), 152MiB/s-152MiB/s (159MB/s-159MB/s), io=1519MiB (1593MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.6MiB/s (12.2MB/s), 11.6MiB/s-11.6MiB/s (12.2MB/s-12.2MB/s), io=116MiB (122MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/74498, sectors=8/1753120, merge=0/120951, ticks=1/21386, in_queue=21388, util=34.83%
```
