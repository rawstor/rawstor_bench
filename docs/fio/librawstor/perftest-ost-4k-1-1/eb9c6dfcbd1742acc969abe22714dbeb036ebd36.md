[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-09 17:42:22

refs/heads/add/raw-logstore

[eb9c6df](https://github.com/rawstor/librawstor/commit/eb9c6dfcbd1742acc969abe22714dbeb036ebd36)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17769: Wed Dec  9 17:41:47 2026
  read: IOPS=11.0k, BW=42.9MiB/s (45.0MB/s)(429MiB/10001msec)
    slat (nsec): min=3507, max=37690, avg=4725.08, stdev=1693.68
    clat (usec): min=55, max=3237, avg=84.98, stdev=17.49
     lat (usec): min=59, max=3242, avg=89.70, stdev=18.18
    clat percentiles (usec):
     |  1.00th=[   68],  5.00th=[   70], 10.00th=[   72], 20.00th=[   73],
     | 30.00th=[   74], 40.00th=[   76], 50.00th=[   80], 60.00th=[   87],
     | 70.00th=[   96], 80.00th=[   98], 90.00th=[  102], 95.00th=[  110],
     | 99.00th=[  126], 99.50th=[  129], 99.90th=[  139], 99.95th=[  145],
     | 99.99th=[  161]
   bw (  KiB/s): min=38256, max=49330, per=100.00%, avg=43988.80, stdev=3258.92, samples=20
   iops        : min= 9564, max=12332, avg=10997.10, stdev=814.74, samples=20
  lat (usec)   : 100=86.22%, 250=13.78%, 500=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=20.87%, sys=28.50%, ctx=109949, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=109926,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17772: Wed Dec  9 17:41:47 2026
  write: IOPS=2005, BW=8022KiB/s (8214kB/s)(78.3MiB/10001msec); 0 zone resets
    slat (nsec): min=7033, max=42729, avg=9184.11, stdev=2390.67
    clat (usec): min=340, max=12809, avg=487.65, stdev=323.30
     lat (usec): min=348, max=12818, avg=496.83, stdev=323.35
    clat percentiles (usec):
     |  1.00th=[  363],  5.00th=[  379], 10.00th=[  392], 20.00th=[  412],
     | 30.00th=[  433], 40.00th=[  445], 50.00th=[  461], 60.00th=[  474],
     | 70.00th=[  490], 80.00th=[  510], 90.00th=[  553], 95.00th=[  611],
     | 99.00th=[  865], 99.50th=[ 1237], 99.90th=[ 4621], 99.95th=[ 9896],
     | 99.99th=[12125]
   bw (  KiB/s): min= 7336, max= 8392, per=100.00%, avg=8025.10, stdev=240.90, samples=20
   iops        : min= 1834, max= 2098, avg=2006.20, stdev=60.28, samples=20
  lat (usec)   : 500=74.85%, 750=23.37%, 1000=1.10%
  lat (msec)   : 2=0.27%, 4=0.29%, 10=0.08%, 20=0.05%
  cpu          : usr=5.58%, sys=5.69%, ctx=20057, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20056,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=42.9MiB/s (45.0MB/s), 42.9MiB/s-42.9MiB/s (45.0MB/s-45.0MB/s), io=429MiB (450MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8022KiB/s (8214kB/s), 8022KiB/s-8022KiB/s (8214kB/s-8214kB/s), io=78.3MiB (82.1MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/51066, sectors=0/1236784, merge=0/77281, ticks=0/8067, in_queue=8068, util=28.69%
```
