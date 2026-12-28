[&lt; back](..)

# perftest-file-4k-1-1

2026-12-28 18:04:56

refs/heads/fix/test-mirror-dynamic-ports

[ab99cf1](https://github.com/rawstor/librawstor/commit/ab99cf175baa5da0cd3162e7e2ea28fef3775fdb)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18577: Mon Dec 28 18:02:16 2026
  read: IOPS=312k, BW=1217MiB/s (1276MB/s)(11.9GiB/10001msec)
    slat (nsec): min=570, max=43390, avg=626.31, stdev=305.45
    clat (nsec): min=1914, max=87453, avg=2324.30, stdev=597.98
     lat (nsec): min=2525, max=88064, avg=2950.61, stdev=690.28
    clat percentiles (nsec):
     |  1.00th=[ 2096],  5.00th=[ 2160], 10.00th=[ 2160], 20.00th=[ 2192],
     | 30.00th=[ 2224], 40.00th=[ 2256], 50.00th=[ 2256], 60.00th=[ 2288],
     | 70.00th=[ 2320], 80.00th=[ 2352], 90.00th=[ 2416], 95.00th=[ 2512],
     | 99.00th=[ 3120], 99.50th=[ 3888], 99.90th=[11584], 99.95th=[16768],
     | 99.99th=[20352]
   bw (  MiB/s): min= 1191, max= 1229, per=100.00%, avg=1217.88, stdev=11.40, samples=20
   iops        : min=305028, max=314878, avg=311776.60, stdev=2917.39, samples=20
  lat (usec)   : 2=0.08%, 4=99.48%, 10=0.21%, 20=0.23%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=44.61%, sys=55.37%, ctx=63, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3116211,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18583: Mon Dec 28 18:02:16 2026
  write: IOPS=2959, BW=11.6MiB/s (12.1MB/s)(116MiB/10001msec); 0 zone resets
    slat (nsec): min=1502, max=24135, avg=2760.45, stdev=982.64
    clat (usec): min=229, max=5233, avg=333.81, stdev=165.09
     lat (usec): min=232, max=5235, avg=336.57, stdev=165.11
    clat percentiles (usec):
     |  1.00th=[  249],  5.00th=[  262], 10.00th=[  269], 20.00th=[  281],
     | 30.00th=[  293], 40.00th=[  306], 50.00th=[  314], 60.00th=[  322],
     | 70.00th=[  334], 80.00th=[  355], 90.00th=[  388], 95.00th=[  437],
     | 99.00th=[  652], 99.50th=[  824], 99.90th=[ 3032], 99.95th=[ 3490],
     | 99.99th=[ 4686]
   bw (  KiB/s): min=11136, max=12384, per=100.00%, avg=11843.00, stdev=354.77, samples=20
   iops        : min= 2784, max= 3096, avg=2960.65, stdev=88.78, samples=20
  lat (usec)   : 250=1.20%, 500=95.92%, 750=2.26%, 1000=0.25%
  lat (msec)   : 2=0.07%, 4=0.28%, 10=0.02%
  cpu          : usr=2.78%, sys=2.65%, ctx=29598, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,29597,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1217MiB/s (1276MB/s), 1217MiB/s-1217MiB/s (1276MB/s-1276MB/s), io=11.9GiB (12.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.6MiB/s (12.1MB/s), 11.6MiB/s-11.6MiB/s (12.1MB/s-12.1MB/s), io=116MiB (121MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/75660, sectors=0/1560920, merge=0/114483, ticks=0/9122, in_queue=9125, util=34.26%
```
