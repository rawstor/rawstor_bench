[&lt; back](..)

# perftest-file-4k-1-1

2026-12-15 14:39:24

refs/heads/rawlogstore/04a-store-core

[60ea373](https://github.com/rawstor/librawstor/commit/60ea373cf7b8bbcda6f7bdf8af60be9498ac72b2)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17443: Tue Dec 15 14:38:00 2026
  read: IOPS=367k, BW=1435MiB/s (1505MB/s)(14.0GiB/10001msec)
    slat (nsec): min=330, max=41791, avg=400.51, stdev=200.36
    clat (nsec): min=1563, max=76663, avg=2101.00, stdev=475.96
     lat (nsec): min=1943, max=77063, avg=2501.51, stdev=524.07
    clat percentiles (nsec):
     |  1.00th=[ 1752],  5.00th=[ 1912], 10.00th=[ 1928], 20.00th=[ 1960],
     | 30.00th=[ 2008], 40.00th=[ 2040], 50.00th=[ 2064], 60.00th=[ 2096],
     | 70.00th=[ 2128], 80.00th=[ 2160], 90.00th=[ 2224], 95.00th=[ 2288],
     | 99.00th=[ 2672], 99.50th=[ 2864], 99.90th=[10432], 99.95th=[11584],
     | 99.99th=[16192]
   bw (  MiB/s): min= 1358, max= 1448, per=100.00%, avg=1435.84, stdev=19.30, samples=20
   iops        : min=347824, max=370818, avg=367575.05, stdev=4941.16, samples=20
  lat (usec)   : 2=26.54%, 4=73.19%, 10=0.12%, 20=0.14%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=34.83%, sys=65.15%, ctx=254, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3673910,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17447: Tue Dec 15 14:38:00 2026
  write: IOPS=3717, BW=14.5MiB/s (15.2MB/s)(145MiB/10001msec); 0 zone resets
    slat (nsec): min=480, max=16855, avg=1118.13, stdev=554.94
    clat (usec): min=181, max=18640, avg=267.26, stdev=218.62
     lat (usec): min=182, max=18642, avg=268.38, stdev=218.62
    clat percentiles (usec):
     |  1.00th=[  194],  5.00th=[  204], 10.00th=[  208], 20.00th=[  217],
     | 30.00th=[  231], 40.00th=[  249], 50.00th=[  262], 60.00th=[  273],
     | 70.00th=[  281], 80.00th=[  289], 90.00th=[  306], 95.00th=[  322],
     | 99.00th=[  461], 99.50th=[  578], 99.90th=[ 2606], 99.95th=[ 5145],
     | 99.99th=[ 9372]
   bw (  KiB/s): min=13968, max=15408, per=100.00%, avg=14877.80, stdev=407.48, samples=20
   iops        : min= 3492, max= 3852, avg=3719.40, stdev=101.86, samples=20
  lat (usec)   : 250=40.78%, 500=58.48%, 750=0.42%, 1000=0.09%
  lat (msec)   : 2=0.10%, 4=0.06%, 10=0.06%, 20=0.01%
  cpu          : usr=1.17%, sys=2.59%, ctx=37183, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,37182,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1435MiB/s (1505MB/s), 1435MiB/s-1435MiB/s (1505MB/s-1505MB/s), io=14.0GiB (15.0GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.5MiB/s (15.2MB/s), 14.5MiB/s-14.5MiB/s (15.2MB/s-15.2MB/s), io=145MiB (152MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/93918, sectors=8/2083272, merge=0/141154, ticks=0/22676, in_queue=22677, util=37.67%
```
