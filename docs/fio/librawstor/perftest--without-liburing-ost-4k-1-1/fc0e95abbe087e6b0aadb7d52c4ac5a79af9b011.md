[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-26 12:29:36

refs/heads/main

[fc0e95a](https://github.com/rawstor/librawstor/commit/fc0e95abbe087e6b0aadb7d52c4ac5a79af9b011)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17065: Sat Dec 26 12:27:33 2026
  read: IOPS=9543, BW=37.3MiB/s (39.1MB/s)(373MiB/10001msec)
    slat (usec): min=5, max=154, avg= 7.01, stdev= 2.10
    clat (usec): min=69, max=353, avg=96.46, stdev=15.67
     lat (usec): min=76, max=405, avg=103.47, stdev=16.76
    clat percentiles (usec):
     |  1.00th=[   78],  5.00th=[   81], 10.00th=[   81], 20.00th=[   82],
     | 30.00th=[   83], 40.00th=[   85], 50.00th=[   94], 60.00th=[  105],
     | 70.00th=[  108], 80.00th=[  110], 90.00th=[  115], 95.00th=[  125],
     | 99.00th=[  137], 99.50th=[  141], 99.90th=[  159], 99.95th=[  169],
     | 99.99th=[  258]
   bw (  KiB/s): min=33184, max=43576, per=100.00%, avg=38190.65, stdev=3339.72, samples=20
   iops        : min= 8296, max=10894, avg=9547.60, stdev=834.99, samples=20
  lat (usec)   : 100=53.21%, 250=46.78%, 500=0.01%
  cpu          : usr=23.79%, sys=25.59%, ctx=95453, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=95444,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17079: Sat Dec 26 12:27:33 2026
  write: IOPS=1991, BW=7967KiB/s (8158kB/s)(77.8MiB/10001msec); 0 zone resets
    slat (nsec): min=8265, max=49272, avg=10687.53, stdev=2629.06
    clat (usec): min=354, max=5895, avg=489.57, stdev=163.43
     lat (usec): min=364, max=5904, avg=500.25, stdev=163.46
    clat percentiles (usec):
     |  1.00th=[  375],  5.00th=[  392], 10.00th=[  404], 20.00th=[  429],
     | 30.00th=[  445], 40.00th=[  457], 50.00th=[  469], 60.00th=[  486],
     | 70.00th=[  502], 80.00th=[  523], 90.00th=[  562], 95.00th=[  611],
     | 99.00th=[  824], 99.50th=[ 1172], 99.90th=[ 2606], 99.95th=[ 4228],
     | 99.99th=[ 5473]
   bw (  KiB/s): min= 7696, max= 8192, per=100.00%, avg=7969.50, stdev=149.37, samples=20
   iops        : min= 1924, max= 2048, avg=1992.30, stdev=37.41, samples=20
  lat (usec)   : 500=69.99%, 750=28.54%, 1000=0.84%
  lat (msec)   : 2=0.43%, 4=0.14%, 10=0.06%
  cpu          : usr=6.46%, sys=5.99%, ctx=19921, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,19920,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=37.3MiB/s (39.1MB/s), 37.3MiB/s-37.3MiB/s (39.1MB/s-39.1MB/s), io=373MiB (391MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=7967KiB/s (8158kB/s), 7967KiB/s-7967KiB/s (8158kB/s-8158kB/s), io=77.8MiB (81.6MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/50961, sectors=8/1275440, merge=0/77124, ticks=2/7276, in_queue=7279, util=26.93%
```
