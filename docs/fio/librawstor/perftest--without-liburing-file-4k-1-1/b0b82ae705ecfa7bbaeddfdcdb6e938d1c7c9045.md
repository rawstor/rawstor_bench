[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-24 21:16:37

refs/heads/del/vhost-qemu

[b0b82ae](https://github.com/rawstor/librawstor/commit/b0b82ae705ecfa7bbaeddfdcdb6e938d1c7c9045)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16929: Thu Dec 24 21:15:37 2026
  read: IOPS=251k, BW=979MiB/s (1026MB/s)(9790MiB/10001msec)
    slat (nsec): min=1552, max=41317, avg=1658.10, stdev=463.65
    clat (nsec): min=1683, max=82775, avg=2071.24, stdev=540.15
     lat (nsec): min=3286, max=84388, avg=3729.34, stdev=745.73
    clat percentiles (nsec):
     |  1.00th=[ 1864],  5.00th=[ 1896], 10.00th=[ 1928], 20.00th=[ 1960],
     | 30.00th=[ 1976], 40.00th=[ 1992], 50.00th=[ 2008], 60.00th=[ 2040],
     | 70.00th=[ 2064], 80.00th=[ 2096], 90.00th=[ 2160], 95.00th=[ 2288],
     | 99.00th=[ 2992], 99.50th=[ 3408], 99.90th=[11200], 99.95th=[11968],
     | 99.99th=[19584]
   bw (  KiB/s): min=909306, max=1013152, per=100.00%, avg=1002911.15, stdev=22221.96, samples=20
   iops        : min=227326, max=253288, avg=250727.75, stdev=5555.60, samples=20
  lat (usec)   : 2=41.44%, 4=58.26%, 10=0.09%, 20=0.20%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=51.67%, sys=48.31%, ctx=71, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2506160,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16935: Thu Dec 24 21:15:37 2026
  write: IOPS=2495, BW=9982KiB/s (10.2MB/s)(97.5MiB/10001msec); 0 zone resets
    slat (nsec): min=2735, max=25578, avg=4121.59, stdev=1206.25
    clat (usec): min=256, max=13403, avg=395.24, stdev=280.76
     lat (usec): min=259, max=13407, avg=399.37, stdev=280.76
    clat percentiles (usec):
     |  1.00th=[  269],  5.00th=[  281], 10.00th=[  293], 20.00th=[  318],
     | 30.00th=[  334], 40.00th=[  347], 50.00th=[  359], 60.00th=[  371],
     | 70.00th=[  383], 80.00th=[  408], 90.00th=[  457], 95.00th=[  537],
     | 99.00th=[ 1483], 99.50th=[ 2376], 99.90th=[ 3720], 99.95th=[ 5014],
     | 99.99th=[ 7701]
   bw (  KiB/s): min= 9136, max=10448, per=100.00%, avg=9985.90, stdev=337.51, samples=20
   iops        : min= 2284, max= 2612, avg=2496.40, stdev=84.42, samples=20
  lat (usec)   : 500=93.57%, 750=4.52%, 1000=0.51%
  lat (msec)   : 2=0.71%, 4=0.59%, 10=0.09%, 20=0.01%
  cpu          : usr=2.97%, sys=2.54%, ctx=24959, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,24957,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=979MiB/s (1026MB/s), 979MiB/s-979MiB/s (1026MB/s-1026MB/s), io=9790MiB (10.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9982KiB/s (10.2MB/s), 9982KiB/s-9982KiB/s (10.2MB/s-10.2MB/s), io=97.5MiB (102MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/63522, sectors=8/1526280, merge=0/96068, ticks=2/9665, in_queue=9668, util=36.19%
```
