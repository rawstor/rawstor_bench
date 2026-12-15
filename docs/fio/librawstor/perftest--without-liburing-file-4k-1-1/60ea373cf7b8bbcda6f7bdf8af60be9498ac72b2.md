[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-15 14:39:24

refs/heads/rawlogstore/04a-store-core

[60ea373](https://github.com/rawstor/librawstor/commit/60ea373cf7b8bbcda6f7bdf8af60be9498ac72b2)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17267: Tue Dec 15 14:38:29 2026
  read: IOPS=304k, BW=1188MiB/s (1245MB/s)(11.6GiB/10001msec)
    slat (nsec): min=440, max=43170, avg=549.68, stdev=246.04
    clat (nsec): min=1783, max=63579, avg=2464.37, stdev=561.49
     lat (nsec): min=2264, max=64150, avg=3014.05, stdev=629.77
    clat percentiles (nsec):
     |  1.00th=[ 1992],  5.00th=[ 2040], 10.00th=[ 2096], 20.00th=[ 2192],
     | 30.00th=[ 2416], 40.00th=[ 2448], 50.00th=[ 2480], 60.00th=[ 2512],
     | 70.00th=[ 2544], 80.00th=[ 2576], 90.00th=[ 2640], 95.00th=[ 2736],
     | 99.00th=[ 3248], 99.50th=[ 3984], 99.90th=[11584], 99.95th=[11968],
     | 99.99th=[18048]
   bw (  MiB/s): min= 1176, max= 1200, per=100.00%, avg=1188.34, stdev= 6.74, samples=20
   iops        : min=301272, max=307362, avg=304214.00, stdev=1726.71, samples=20
  lat (usec)   : 2=1.62%, 4=97.90%, 10=0.24%, 20=0.24%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=55.61%, sys=44.37%, ctx=57, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3040634,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17271: Tue Dec 15 14:38:29 2026
  write: IOPS=3086, BW=12.1MiB/s (12.6MB/s)(121MiB/10001msec); 0 zone resets
    slat (nsec): min=1503, max=22783, avg=2625.48, stdev=906.27
    clat (usec): min=184, max=10825, avg=319.94, stdev=198.54
     lat (usec): min=185, max=10828, avg=322.57, stdev=198.57
    clat percentiles (usec):
     |  1.00th=[  223],  5.00th=[  237], 10.00th=[  245], 20.00th=[  260],
     | 30.00th=[  273], 40.00th=[  285], 50.00th=[  293], 60.00th=[  306],
     | 70.00th=[  322], 80.00th=[  343], 90.00th=[  383], 95.00th=[  441],
     | 99.00th=[  717], 99.50th=[ 1004], 99.90th=[ 3425], 99.95th=[ 3752],
     | 99.99th=[ 5538]
   bw (  KiB/s): min=11294, max=13216, per=100.00%, avg=12351.45, stdev=579.89, samples=20
   iops        : min= 2823, max= 3304, avg=3087.80, stdev=145.07, samples=20
  lat (usec)   : 250=14.05%, 500=82.98%, 750=2.09%, 1000=0.37%
  lat (msec)   : 2=0.24%, 4=0.23%, 10=0.04%, 20=0.01%
  cpu          : usr=2.66%, sys=11.10%, ctx=62044, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,30872,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1188MiB/s (1245MB/s), 1188MiB/s-1188MiB/s (1245MB/s-1245MB/s), io=11.6GiB (12.5GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.1MiB/s (12.6MB/s), 12.1MiB/s-12.1MiB/s (12.6MB/s-12.6MB/s), io=121MiB (126MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/78553, sectors=0/1789728, merge=0/118664, ticks=0/10060, in_queue=10060, util=37.47%
```
