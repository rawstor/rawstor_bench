[&lt; back](..)

# perftest-file-4k-2-1

2026-12-10 21:57:15

refs/heads/ref/nil-account-owner

[d653dda](https://github.com/rawstor/librawstor/commit/d653dda0ddade0d34a195eeeb8713a1cd5cfbe88)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17226: Thu Dec 10 21:55:59 2026
  read: IOPS=535k, BW=2088MiB/s (2190MB/s)(20.4GiB/10001msec)
    slat (nsec): min=314, max=73090, avg=392.97, stdev=274.34
    clat (nsec): min=2381, max=189458, avg=3162.24, stdev=802.70
     lat (nsec): min=2754, max=189820, avg=3555.21, stdev=870.33
    clat percentiles (nsec):
     |  1.00th=[ 2768],  5.00th=[ 2864], 10.00th=[ 2928], 20.00th=[ 2992],
     | 30.00th=[ 3024], 40.00th=[ 3056], 50.00th=[ 3088], 60.00th=[ 3152],
     | 70.00th=[ 3184], 80.00th=[ 3248], 90.00th=[ 3312], 95.00th=[ 3408],
     | 99.00th=[ 3984], 99.50th=[ 4896], 99.90th=[13632], 99.95th=[18304],
     | 99.99th=[28032]
   bw (  MiB/s): min= 2048, max= 2111, per=100.00%, avg=2089.33, stdev=18.91, samples=20
   iops        : min=524372, max=540573, avg=534869.10, stdev=4840.19, samples=20
  lat (usec)   : 4=99.00%, 10=0.62%, 20=0.34%, 50=0.04%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=46.11%, sys=53.87%, ctx=59, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5346160,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17234: Thu Dec 10 21:55:59 2026
  write: IOPS=2883, BW=11.3MiB/s (11.8MB/s)(113MiB/10001msec); 0 zone resets
    slat (nsec): min=546, max=28928, avg=1835.83, stdev=1565.17
    clat (usec): min=306, max=2171, avg=690.96, stdev=185.70
     lat (usec): min=307, max=2177, avg=692.80, stdev=185.53
    clat percentiles (usec):
     |  1.00th=[  363],  5.00th=[  400], 10.00th=[  429], 20.00th=[  494],
     | 30.00th=[  570], 40.00th=[  627], 50.00th=[  734], 60.00th=[  775],
     | 70.00th=[  816], 80.00th=[  848], 90.00th=[  906], 95.00th=[  963],
     | 99.00th=[ 1090], 99.50th=[ 1156], 99.90th=[ 1336], 99.95th=[ 1418],
     | 99.99th=[ 2114]
   bw (  KiB/s): min=11000, max=12008, per=100.00%, avg=11539.70, stdev=312.99, samples=20
   iops        : min= 2750, max= 3002, avg=2884.80, stdev=78.28, samples=20
  lat (usec)   : 500=20.67%, 750=32.62%, 1000=43.76%
  lat (msec)   : 2=2.93%, 4=0.02%
  cpu          : usr=2.00%, sys=1.83%, ctx=29865, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,28839,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=2088MiB/s (2190MB/s), 2088MiB/s-2088MiB/s (2190MB/s-2190MB/s), io=20.4GiB (21.9GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.3MiB/s (11.8MB/s), 11.3MiB/s-11.3MiB/s (11.8MB/s-11.8MB/s), io=113MiB (118MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/69360, sectors=0/1557064, merge=0/103197, ticks=0/36655, in_queue=36656, util=41.82%
```
