[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-26 20:57:23

refs/heads/add/register-user-data

[9fa94a3](https://github.com/rawstor/librawstor/commit/9fa94a3a3b7eaa0937caaaf575afdc82e0e8ad91)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16902: Sat Dec 26 20:55:50 2026
  read: IOPS=35.0k, BW=137MiB/s (143MB/s)(1367MiB/10001msec)
    slat (nsec): min=865, max=1929.9k, avg=3624.58, stdev=3919.03
    clat (usec): min=25, max=2329, avg=52.93, stdev=17.10
     lat (usec): min=27, max=2332, avg=56.56, stdev=17.55
    clat percentiles (usec):
     |  1.00th=[   28],  5.00th=[   37], 10.00th=[   40], 20.00th=[   47],
     | 30.00th=[   48], 40.00th=[   49], 50.00th=[   51], 60.00th=[   53],
     | 70.00th=[   57], 80.00th=[   61], 90.00th=[   69], 95.00th=[   76],
     | 99.00th=[   90], 99.50th=[   98], 99.90th=[  127], 99.95th=[  163],
     | 99.99th=[  603]
   bw (  KiB/s): min=127496, max=150144, per=100.00%, avg=140052.25, stdev=7517.78, samples=20
   iops        : min=31874, max=37536, avg=35012.95, stdev=1879.52, samples=20
  lat (usec)   : 50=47.76%, 100=51.84%, 250=0.37%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=37.86%, sys=38.36%, ctx=146604, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=349958,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16907: Sat Dec 26 20:55:50 2026
  write: IOPS=4111, BW=16.1MiB/s (16.8MB/s)(161MiB/10001msec); 0 zone resets
    slat (nsec): min=1212, max=532079, avg=9084.77, stdev=4694.04
    clat (usec): min=287, max=8544, avg=475.67, stdev=163.87
     lat (usec): min=297, max=8563, avg=484.75, stdev=163.64
    clat percentiles (usec):
     |  1.00th=[  330],  5.00th=[  355], 10.00th=[  371], 20.00th=[  392],
     | 30.00th=[  408], 40.00th=[  424], 50.00th=[  441], 60.00th=[  461],
     | 70.00th=[  490], 80.00th=[  537], 90.00th=[  619], 95.00th=[  693],
     | 99.00th=[  938], 99.50th=[ 1106], 99.90th=[ 1876], 99.95th=[ 2507],
     | 99.99th=[ 6456]
   bw (  KiB/s): min=14080, max=17715, per=100.00%, avg=16455.30, stdev=760.59, samples=20
   iops        : min= 3520, max= 4428, avg=4113.70, stdev=190.15, samples=20
  lat (usec)   : 500=72.76%, 750=24.04%, 1000=2.42%
  lat (msec)   : 2=0.69%, 4=0.06%, 10=0.03%
  cpu          : usr=10.07%, sys=9.98%, ctx=37596, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,41122,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=137MiB/s (143MB/s), 137MiB/s-137MiB/s (143MB/s-143MB/s), io=1367MiB (1433MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=16.1MiB/s (16.8MB/s), 16.1MiB/s-16.1MiB/s (16.8MB/s-16.8MB/s), io=161MiB (168MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/100855, sectors=0/2249784, merge=0/150359, ticks=0/12251, in_queue=12252, util=28.88%
```
