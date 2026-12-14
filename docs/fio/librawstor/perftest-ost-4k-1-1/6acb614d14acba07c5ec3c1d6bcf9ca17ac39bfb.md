[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-14 08:40:09

refs/heads/add/mds-writer-takeover

[6acb614](https://github.com/rawstor/librawstor/commit/6acb614d14acba07c5ec3c1d6bcf9ca17ac39bfb)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17271: Mon Dec 14 08:39:22 2026
  read: IOPS=11.1k, BW=43.2MiB/s (45.3MB/s)(432MiB/10001msec)
    slat (nsec): min=3938, max=73267, avg=5209.93, stdev=1661.84
    clat (usec): min=65, max=2253, avg=83.79, stdev=15.91
     lat (usec): min=69, max=2262, avg=89.00, stdev=16.69
    clat percentiles (usec):
     |  1.00th=[   68],  5.00th=[   69], 10.00th=[   71], 20.00th=[   72],
     | 30.00th=[   73], 40.00th=[   75], 50.00th=[   78], 60.00th=[   89],
     | 70.00th=[   94], 80.00th=[   96], 90.00th=[  100], 95.00th=[  109],
     | 99.00th=[  123], 99.50th=[  127], 99.90th=[  139], 99.95th=[  149],
     | 99.99th=[  192]
   bw (  KiB/s): min=40216, max=49216, per=100.00%, avg=44299.25, stdev=2919.92, samples=20
   iops        : min=10054, max=12304, avg=11074.75, stdev=730.00, samples=20
  lat (usec)   : 100=90.19%, 250=9.81%, 500=0.01%, 750=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=21.61%, sys=28.06%, ctx=110723, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=110698,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17352: Mon Dec 14 08:39:22 2026
  write: IOPS=2087, BW=8350KiB/s (8550kB/s)(81.5MiB/10001msec); 0 zone resets
    slat (nsec): min=7214, max=50856, avg=9344.63, stdev=2385.41
    clat (usec): min=304, max=9603, avg=467.87, stdev=246.18
     lat (usec): min=313, max=9612, avg=477.22, stdev=246.21
    clat percentiles (usec):
     |  1.00th=[  334],  5.00th=[  363], 10.00th=[  379], 20.00th=[  400],
     | 30.00th=[  416], 40.00th=[  429], 50.00th=[  445], 60.00th=[  461],
     | 70.00th=[  478], 80.00th=[  498], 90.00th=[  537], 95.00th=[  594],
     | 99.00th=[  791], 99.50th=[ 1139], 99.90th=[ 5145], 99.95th=[ 6259],
     | 99.99th=[ 8586]
   bw (  KiB/s): min= 7928, max= 8800, per=100.00%, avg=8353.25, stdev=259.16, samples=20
   iops        : min= 1982, max= 2200, avg=2088.30, stdev=64.78, samples=20
  lat (usec)   : 500=80.12%, 750=18.56%, 1000=0.75%
  lat (msec)   : 2=0.20%, 4=0.27%, 10=0.11%
  cpu          : usr=5.64%, sys=6.03%, ctx=20879, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20876,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=43.2MiB/s (45.3MB/s), 43.2MiB/s-43.2MiB/s (45.3MB/s-45.3MB/s), io=432MiB (453MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8350KiB/s (8550kB/s), 8350KiB/s-8350KiB/s (8550kB/s-8550kB/s), io=81.5MiB (85.5MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=3/53068, sectors=24/1262720, merge=0/80236, ticks=1/7846, in_queue=7848, util=28.16%
```
