[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-22 20:49:01

refs/heads/main

[fc0b0f7](https://github.com/rawstor/librawstor/commit/fc0b0f722bdbff04d59630ff973e5ea265daacab)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16917: Tue Dec 22 20:48:33 2026
  read: IOPS=18.4k, BW=72.0MiB/s (75.5MB/s)(720MiB/10001msec)
    slat (nsec): min=2341, max=85661, avg=2932.12, stdev=1029.70
    clat (usec): min=36, max=1296, avg=50.91, stdev= 9.44
     lat (usec): min=39, max=1299, avg=53.85, stdev= 9.71
    clat percentiles (usec):
     |  1.00th=[   40],  5.00th=[   45], 10.00th=[   46], 20.00th=[   46],
     | 30.00th=[   47], 40.00th=[   48], 50.00th=[   49], 60.00th=[   50],
     | 70.00th=[   52], 80.00th=[   55], 90.00th=[   61], 95.00th=[   68],
     | 99.00th=[   81], 99.50th=[   88], 99.90th=[  118], 99.95th=[  143],
     | 99.99th=[  314]
   bw (  KiB/s): min=64320, max=77048, per=100.00%, avg=73760.75, stdev=2995.58, samples=20
   iops        : min=16080, max=19262, avg=18440.05, stdev=748.88, samples=20
  lat (usec)   : 50=61.85%, 100=37.94%, 250=0.19%, 500=0.02%, 750=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=22.96%, sys=21.69%, ctx=184320, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=184305,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16920: Tue Dec 22 20:48:33 2026
  write: IOPS=1584, BW=6339KiB/s (6491kB/s)(61.9MiB/10001msec); 0 zone resets
    slat (nsec): min=3799, max=60428, avg=6686.30, stdev=2461.09
    clat (usec): min=436, max=1770, avg=623.47, stdev=77.64
     lat (usec): min=441, max=1788, avg=630.15, stdev=77.93
    clat percentiles (usec):
     |  1.00th=[  486],  5.00th=[  515], 10.00th=[  529], 20.00th=[  562],
     | 30.00th=[  578], 40.00th=[  603], 50.00th=[  619], 60.00th=[  635],
     | 70.00th=[  660], 80.00th=[  685], 90.00th=[  717], 95.00th=[  758],
     | 99.00th=[  840], 99.50th=[  889], 99.90th=[ 1090], 99.95th=[ 1156],
     | 99.99th=[ 1303]
   bw (  KiB/s): min= 6136, max= 6472, per=100.00%, avg=6341.80, stdev=106.71, samples=20
   iops        : min= 1534, max= 1618, avg=1585.45, stdev=26.68, samples=20
  lat (usec)   : 500=2.34%, 750=92.18%, 1000=5.31%
  lat (msec)   : 2=0.18%
  cpu          : usr=3.07%, sys=3.15%, ctx=15850, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,15849,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=72.0MiB/s (75.5MB/s), 72.0MiB/s-72.0MiB/s (75.5MB/s-75.5MB/s), io=720MiB (755MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=6339KiB/s (6491kB/s), 6339KiB/s-6339KiB/s (6491kB/s-6491kB/s), io=61.9MiB (64.9MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/41066, sectors=8/1058184, merge=0/61560, ticks=1/46011, in_queue=46014, util=37.06%
```
