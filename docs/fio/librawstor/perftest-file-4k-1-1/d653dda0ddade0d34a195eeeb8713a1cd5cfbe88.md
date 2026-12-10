[&lt; back](..)

# perftest-file-4k-1-1

2026-12-10 21:57:15

refs/heads/ref/nil-account-owner

[d653dda](https://github.com/rawstor/librawstor/commit/d653dda0ddade0d34a195eeeb8713a1cd5cfbe88)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17171: Thu Dec 10 21:55:49 2026
  read: IOPS=358k, BW=1397MiB/s (1465MB/s)(13.6GiB/10001msec)
    slat (nsec): min=300, max=235886, avg=385.95, stdev=408.89
    clat (nsec): min=1562, max=255676, avg=2194.56, stdev=1305.65
     lat (nsec): min=1943, max=256016, avg=2580.50, stdev=1392.40
    clat percentiles (nsec):
     |  1.00th=[ 1848],  5.00th=[ 1928], 10.00th=[ 1976], 20.00th=[ 2040],
     | 30.00th=[ 2064], 40.00th=[ 2128], 50.00th=[ 2160], 60.00th=[ 2160],
     | 70.00th=[ 2192], 80.00th=[ 2256], 90.00th=[ 2320], 95.00th=[ 2384],
     | 99.00th=[ 2672], 99.50th=[ 2960], 99.90th=[11712], 99.95th=[17280],
     | 99.99th=[65280]
   bw (  MiB/s): min= 1316, max= 1434, per=100.00%, avg=1397.82, stdev=34.72, samples=20
   iops        : min=336990, max=367186, avg=357843.25, stdev=8888.86, samples=20
  lat (usec)   : 2=12.55%, 4=87.12%, 10=0.11%, 20=0.18%, 50=0.03%
  lat (usec)   : 100=0.01%, 250=0.01%, 500=0.01%
  cpu          : usr=34.10%, sys=65.88%, ctx=57, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3576416,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17176: Thu Dec 10 21:55:49 2026
  write: IOPS=1356, BW=5427KiB/s (5557kB/s)(53.4MiB/10085msec); 0 zone resets
    slat (nsec): min=511, max=118248, avg=1249.74, stdev=1449.15
    clat (usec): min=190, max=201195, avg=735.09, stdev=5119.69
     lat (usec): min=190, max=201196, avg=736.34, stdev=5119.73
    clat percentiles (usec):
     |  1.00th=[   223],  5.00th=[   243], 10.00th=[   258], 20.00th=[   277],
     | 30.00th=[   293], 40.00th=[   306], 50.00th=[   318], 60.00th=[   330],
     | 70.00th=[   343], 80.00th=[   363], 90.00th=[   408], 95.00th=[   635],
     | 99.00th=[ 10421], 99.50th=[ 17433], 99.90th=[ 96994], 99.95th=[132645],
     | 99.99th=[193987]
   bw (  KiB/s): min=  432, max=10416, per=100.00%, avg=5475.00, stdev=2777.54, samples=20
   iops        : min=  108, max= 2604, avg=1368.70, stdev=694.35, samples=20
  lat (usec)   : 250=7.48%, 500=86.19%, 750=1.99%, 1000=0.65%
  lat (msec)   : 2=1.28%, 4=0.68%, 10=0.69%, 20=0.59%, 50=0.30%
  lat (msec)   : 100=0.05%, 250=0.09%
  cpu          : usr=0.61%, sys=0.84%, ctx=13684, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,13683,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1397MiB/s (1465MB/s), 1397MiB/s-1397MiB/s (1465MB/s-1465MB/s), io=13.6GiB (14.6GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=5427KiB/s (5557kB/s), 5427KiB/s-5427KiB/s (5557kB/s-5557kB/s), io=53.4MiB (56.0MB), run=10085-10085msec

Disk stats (read/write):
  nvme0n1: ios=2/39536, sectors=16/977392, merge=0/59479, ticks=2/23210, in_queue=23213, util=44.76%
```
