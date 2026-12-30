[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-30 13:01:33

refs/heads/main

[ed84c5e](https://github.com/rawstor/librawstor/commit/ed84c5edef197cdd2bd0e76bc0bdbe9bcff184e3)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2581: Wed Dec 30 13:00:38 2026
  read: IOPS=236k, BW=923MiB/s (968MB/s)(9236MiB/10001msec)
    slat (nsec): min=1612, max=61324, avg=1701.22, stdev=487.53
    clat (nsec): min=1763, max=66584, avg=2245.53, stdev=584.81
     lat (nsec): min=3406, max=68267, avg=3946.75, stdev=781.92
    clat percentiles (nsec):
     |  1.00th=[ 1928],  5.00th=[ 2008], 10.00th=[ 2064], 20.00th=[ 2096],
     | 30.00th=[ 2160], 40.00th=[ 2160], 50.00th=[ 2192], 60.00th=[ 2224],
     | 70.00th=[ 2256], 80.00th=[ 2320], 90.00th=[ 2384], 95.00th=[ 2480],
     | 99.00th=[ 2960], 99.50th=[ 3536], 99.90th=[11968], 99.95th=[12992],
     | 99.99th=[20608]
   bw (  KiB/s): min=935184, max=962272, per=100.00%, avg=946219.10, stdev=7524.49, samples=20
   iops        : min=233796, max=240566, avg=236554.65, stdev=1881.20, samples=20
  lat (usec)   : 2=3.65%, 4=96.00%, 10=0.12%, 20=0.22%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=51.26%, sys=48.72%, ctx=74, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2364362,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2588: Wed Dec 30 13:00:38 2026
  write: IOPS=2510, BW=9.81MiB/s (10.3MB/s)(98.1MiB/10001msec); 0 zone resets
    slat (nsec): min=3366, max=34274, avg=4790.65, stdev=1332.07
    clat (usec): min=242, max=8357, avg=392.06, stdev=223.36
     lat (usec): min=246, max=8361, avg=396.86, stdev=223.39
    clat percentiles (usec):
     |  1.00th=[  269],  5.00th=[  285], 10.00th=[  297], 20.00th=[  322],
     | 30.00th=[  338], 40.00th=[  351], 50.00th=[  363], 60.00th=[  379],
     | 70.00th=[  396], 80.00th=[  416], 90.00th=[  457], 95.00th=[  519],
     | 99.00th=[ 1037], 99.50th=[ 1795], 99.90th=[ 3458], 99.95th=[ 4424],
     | 99.99th=[ 7570]
   bw (  KiB/s): min= 9144, max=10864, per=100.00%, avg=10047.10, stdev=454.05, samples=20
   iops        : min= 2286, max= 2716, avg=2511.70, stdev=113.56, samples=20
  lat (usec)   : 250=0.01%, 500=94.12%, 750=4.19%, 1000=0.64%
  lat (msec)   : 2=0.62%, 4=0.35%, 10=0.08%
  cpu          : usr=3.21%, sys=2.84%, ctx=25117, majf=0, minf=39
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,25109,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=923MiB/s (968MB/s), 923MiB/s-923MiB/s (968MB/s-968MB/s), io=9236MiB (9684MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9.81MiB/s (10.3MB/s), 9.81MiB/s-9.81MiB/s (10.3MB/s-10.3MB/s), io=98.1MiB (103MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/63536, sectors=8/1403696, merge=0/96542, ticks=5/9396, in_queue=9404, util=34.96%
```
