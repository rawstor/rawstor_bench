[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-29 17:47:26

refs/heads/mds-pg/03-dbpool-ha

[a1febe4](https://github.com/rawstor/librawstor/commit/a1febe45e5826b7d3e2dfb7b2da4ad61bd80b6d3)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2374: Tue Dec 29 17:40:37 2026
  read: IOPS=30.6k, BW=119MiB/s (125MB/s)(1195MiB/10001msec)
    slat (nsec): min=611, max=54542, avg=3804.61, stdev=1541.21
    clat (usec): min=29, max=2234, avg=61.08, stdev=17.10
     lat (usec): min=31, max=2237, avg=64.88, stdev=17.43
    clat percentiles (usec):
     |  1.00th=[   32],  5.00th=[   40], 10.00th=[   44], 20.00th=[   50],
     | 30.00th=[   55], 40.00th=[   58], 50.00th=[   60], 60.00th=[   63],
     | 70.00th=[   67], 80.00th=[   72], 90.00th=[   79], 95.00th=[   87],
     | 99.00th=[  104], 99.50th=[  114], 99.90th=[  137], 99.95th=[  169],
     | 99.99th=[  326]
   bw (  KiB/s): min=106360, max=133304, per=100.00%, avg=122407.25, stdev=8598.12, samples=20
   iops        : min=26590, max=33326, avg=30601.70, stdev=2149.43, samples=20
  lat (usec)   : 50=20.53%, 100=78.11%, 250=1.35%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=32.12%, sys=43.89%, ctx=139529, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=305876,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=2382: Tue Dec 29 17:40:37 2026
  write: IOPS=4269, BW=16.7MiB/s (17.5MB/s)(167MiB/10001msec); 0 zone resets
    slat (nsec): min=901, max=41311, avg=8342.78, stdev=2615.88
    clat (usec): min=268, max=30683, avg=458.72, stdev=1002.14
     lat (usec): min=276, max=30689, avg=467.06, stdev=1002.17
    clat percentiles (usec):
     |  1.00th=[  302],  5.00th=[  318], 10.00th=[  326], 20.00th=[  347],
     | 30.00th=[  363], 40.00th=[  375], 50.00th=[  388], 60.00th=[  400],
     | 70.00th=[  412], 80.00th=[  433], 90.00th=[  465], 95.00th=[  515],
     | 99.00th=[ 1020], 99.50th=[ 2008], 99.90th=[19530], 99.95th=[20317],
     | 99.99th=[21365]
   bw (  KiB/s): min=13944, max=18928, per=100.00%, avg=17085.70, stdev=1245.22, samples=20
   iops        : min= 3486, max= 4732, avg=4271.35, stdev=311.31, samples=20
  lat (usec)   : 500=94.22%, 750=3.89%, 1000=0.86%
  lat (msec)   : 2=0.54%, 4=0.15%, 10=0.09%, 20=0.21%, 50=0.05%
  cpu          : usr=9.78%, sys=10.61%, ctx=39591, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,42699,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=119MiB/s (125MB/s), 119MiB/s-119MiB/s (125MB/s-125MB/s), io=1195MiB (1253MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=16.7MiB/s (17.5MB/s), 16.7MiB/s-16.7MiB/s (17.5MB/s-17.5MB/s), io=167MiB (175MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=0/103719, sectors=0/3863152, merge=0/148824, ticks=0/219909, in_queue=219915, util=44.20%
```
