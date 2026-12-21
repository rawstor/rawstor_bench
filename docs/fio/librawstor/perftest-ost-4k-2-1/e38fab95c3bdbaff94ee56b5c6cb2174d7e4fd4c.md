[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-21 11:56:09

refs/heads/rawlogstore/04c-subau-ec-fastpath

[e38fab9](https://github.com/rawstor/librawstor/commit/e38fab95c3bdbaff94ee56b5c6cb2174d7e4fd4c)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17491: Mon Dec 21 11:55:23 2026
  read: IOPS=53.1k, BW=207MiB/s (218MB/s)(2075MiB/10001msec)
    slat (nsec): min=581, max=95937, avg=1958.89, stdev=752.01
    clat (usec): min=22, max=2278, avg=35.40, stdev= 9.72
     lat (usec): min=24, max=2280, avg=37.36, stdev= 9.89
    clat percentiles (usec):
     |  1.00th=[   24],  5.00th=[   24], 10.00th=[   25], 20.00th=[   30],
     | 30.00th=[   33], 40.00th=[   35], 50.00th=[   36], 60.00th=[   37],
     | 70.00th=[   39], 80.00th=[   40], 90.00th=[   45], 95.00th=[   49],
     | 99.00th=[   61], 99.50th=[   65], 99.90th=[   79], 99.95th=[   87],
     | 99.99th=[  114]
   bw (  KiB/s): min=184824, max=225322, per=100.00%, avg=212542.00, stdev=14327.62, samples=20
   iops        : min=46206, max=56330, avg=53135.35, stdev=3581.88, samples=20
  lat (usec)   : 50=95.57%, 100=4.41%, 250=0.02%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=33.63%, sys=52.29%, ctx=197093, majf=0, minf=40
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=531074,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17497: Mon Dec 21 11:55:23 2026
  write: IOPS=3747, BW=14.6MiB/s (15.3MB/s)(146MiB/10001msec); 0 zone resets
    slat (nsec): min=921, max=35675, avg=6211.23, stdev=1868.19
    clat (usec): min=277, max=210802, avg=526.14, stdev=2080.27
     lat (usec): min=283, max=210808, avg=532.35, stdev=2080.27
    clat percentiles (usec):
     |  1.00th=[  306],  5.00th=[  322], 10.00th=[  334], 20.00th=[  355],
     | 30.00th=[  371], 40.00th=[  383], 50.00th=[  400], 60.00th=[  416],
     | 70.00th=[  441], 80.00th=[  490], 90.00th=[  578], 95.00th=[  652],
     | 99.00th=[ 1516], 99.50th=[ 4686], 99.90th=[18220], 99.95th=[29230],
     | 99.99th=[99091]
   bw (  KiB/s): min= 5608, max=19120, per=100.00%, avg=14998.10, stdev=3385.82, samples=20
   iops        : min= 1402, max= 4780, avg=3749.45, stdev=846.44, samples=20
  lat (usec)   : 500=81.82%, 750=15.25%, 1000=1.04%
  lat (msec)   : 2=1.03%, 4=0.32%, 10=0.23%, 20=0.24%, 50=0.05%
  lat (msec)   : 100=0.01%, 250=0.01%
  cpu          : usr=6.45%, sys=8.36%, ctx=35770, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,37480,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=207MiB/s (218MB/s), 207MiB/s-207MiB/s (218MB/s-218MB/s), io=2075MiB (2175MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.6MiB/s (15.3MB/s), 14.6MiB/s-14.6MiB/s (15.3MB/s-15.3MB/s), io=146MiB (154MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/91128, sectors=8/2036912, merge=0/135730, ticks=0/33654, in_queue=33656, util=37.71%
```
