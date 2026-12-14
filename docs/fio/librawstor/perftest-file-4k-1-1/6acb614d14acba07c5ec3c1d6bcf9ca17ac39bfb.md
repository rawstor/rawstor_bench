[&lt; back](..)

# perftest-file-4k-1-1

2026-12-14 08:40:09

refs/heads/add/mds-writer-takeover

[6acb614](https://github.com/rawstor/librawstor/commit/6acb614d14acba07c5ec3c1d6bcf9ca17ac39bfb)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16945: Mon Dec 14 08:36:43 2026
  read: IOPS=389k, BW=1520MiB/s (1594MB/s)(14.8GiB/10001msec)
    slat (nsec): min=300, max=60050, avg=369.67, stdev=215.29
    clat (nsec): min=1562, max=107863, avg=2016.23, stdev=527.27
     lat (nsec): min=1922, max=108233, avg=2385.90, stdev=574.97
    clat percentiles (nsec):
     |  1.00th=[ 1736],  5.00th=[ 1800], 10.00th=[ 1832], 20.00th=[ 1880],
     | 30.00th=[ 1912], 40.00th=[ 1944], 50.00th=[ 1976], 60.00th=[ 2008],
     | 70.00th=[ 2040], 80.00th=[ 2096], 90.00th=[ 2160], 95.00th=[ 2256],
     | 99.00th=[ 2704], 99.50th=[ 3088], 99.90th=[10432], 99.95th=[10944],
     | 99.99th=[18048]
   bw (  MiB/s): min= 1400, max= 1552, per=100.00%, avg=1521.54, stdev=32.69, samples=20
   iops        : min=358496, max=397522, avg=389514.60, stdev=8368.40, samples=20
  lat (usec)   : 2=57.88%, 4=41.86%, 10=0.07%, 20=0.18%, 50=0.01%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=35.64%, sys=64.34%, ctx=62, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3892794,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16948: Mon Dec 14 08:36:43 2026
  write: IOPS=3298, BW=12.9MiB/s (13.5MB/s)(129MiB/10001msec); 0 zone resets
    slat (nsec): min=390, max=17596, avg=692.68, stdev=391.42
    clat (usec): min=219, max=55296, avg=302.19, stdev=549.67
     lat (usec): min=220, max=55297, avg=302.88, stdev=549.67
    clat percentiles (usec):
     |  1.00th=[  231],  5.00th=[  241], 10.00th=[  249], 20.00th=[  260],
     | 30.00th=[  273], 40.00th=[  281], 50.00th=[  289], 60.00th=[  297],
     | 70.00th=[  306], 80.00th=[  310], 90.00th=[  322], 95.00th=[  334],
     | 99.00th=[  388], 99.50th=[  482], 99.90th=[ 1205], 99.95th=[15926],
     | 99.99th=[17433]
   bw (  KiB/s): min=12456, max=13611, per=100.00%, avg=13200.40, stdev=334.12, samples=20
   iops        : min= 3114, max= 3402, avg=3300.00, stdev=83.49, samples=20
  lat (usec)   : 250=11.19%, 500=88.41%, 750=0.28%, 1000=0.02%
  lat (msec)   : 2=0.02%, 4=0.01%, 10=0.01%, 20=0.06%, 50=0.01%
  lat (msec)   : 100=0.01%
  cpu          : usr=0.75%, sys=1.96%, ctx=32987, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,32987,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1520MiB/s (1594MB/s), 1520MiB/s-1520MiB/s (1594MB/s-1594MB/s), io=14.8GiB (15.9GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.9MiB/s (13.5MB/s), 12.9MiB/s-12.9MiB/s (13.5MB/s-13.5MB/s), io=129MiB (135MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/85189, sectors=16/2364464, merge=0/126684, ticks=2/58178, in_queue=58180, util=40.61%
```
