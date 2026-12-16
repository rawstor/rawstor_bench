[&lt; back](..)

# perftest-file-4k-1-1

2026-12-16 14:06:03

refs/heads/rawlogstore/02-primitives

[2ab9eb9](https://github.com/rawstor/librawstor/commit/2ab9eb97df7dfacf948c2054f9bcedb3f3ddc269)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17250: Wed Dec 16 14:03:15 2026
  read: IOPS=351k, BW=1373MiB/s (1440MB/s)(13.4GiB/10001msec)
    slat (nsec): min=360, max=36825, avg=446.89, stdev=208.29
    clat (nsec): min=1632, max=69103, avg=2191.90, stdev=459.85
     lat (nsec): min=2053, max=69574, avg=2638.79, stdev=509.60
    clat percentiles (nsec):
     |  1.00th=[ 1960],  5.00th=[ 1992], 10.00th=[ 2008], 20.00th=[ 2096],
     | 30.00th=[ 2096], 40.00th=[ 2128], 50.00th=[ 2160], 60.00th=[ 2192],
     | 70.00th=[ 2224], 80.00th=[ 2256], 90.00th=[ 2320], 95.00th=[ 2384],
     | 99.00th=[ 2576], 99.50th=[ 2800], 99.90th=[10304], 99.95th=[11328],
     | 99.99th=[15808]
   bw (  MiB/s): min= 1357, max= 1386, per=100.00%, avg=1373.86, stdev= 7.35, samples=20
   iops        : min=347458, max=354982, avg=351708.15, stdev=1882.63, samples=20
  lat (usec)   : 2=6.54%, 4=93.20%, 10=0.10%, 20=0.15%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=37.39%, sys=62.59%, ctx=55, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3515350,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17255: Wed Dec 16 14:03:15 2026
  write: IOPS=3049, BW=11.9MiB/s (12.5MB/s)(119MiB/10001msec); 0 zone resets
    slat (nsec): min=521, max=28552, avg=1147.98, stdev=633.10
    clat (usec): min=180, max=44522, avg=326.15, stdev=811.35
     lat (usec): min=181, max=44522, avg=327.29, stdev=811.37
    clat percentiles (usec):
     |  1.00th=[  200],  5.00th=[  208], 10.00th=[  217], 20.00th=[  233],
     | 30.00th=[  249], 40.00th=[  262], 50.00th=[  273], 60.00th=[  281],
     | 70.00th=[  293], 80.00th=[  306], 90.00th=[  326], 95.00th=[  363],
     | 99.00th=[ 1123], 99.50th=[ 2057], 99.90th=[12256], 99.95th=[19268],
     | 99.99th=[28443]
   bw (  KiB/s): min= 9322, max=15008, per=100.00%, avg=12204.25, stdev=1789.87, samples=20
   iops        : min= 2330, max= 3752, avg=3051.00, stdev=447.50, samples=20
  lat (usec)   : 250=31.01%, 500=66.37%, 750=0.93%, 1000=0.45%
  lat (msec)   : 2=0.73%, 4=0.19%, 10=0.19%, 20=0.09%, 50=0.05%
  cpu          : usr=1.06%, sys=2.00%, ctx=30502, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,30501,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1373MiB/s (1440MB/s), 1373MiB/s-1373MiB/s (1440MB/s-1440MB/s), io=13.4GiB (14.4GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.9MiB/s (12.5MB/s), 11.9MiB/s-11.9MiB/s (12.5MB/s-12.5MB/s), io=119MiB (125MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/77102, sectors=8/1757848, merge=0/116101, ticks=1/26107, in_queue=26109, util=40.65%
```
