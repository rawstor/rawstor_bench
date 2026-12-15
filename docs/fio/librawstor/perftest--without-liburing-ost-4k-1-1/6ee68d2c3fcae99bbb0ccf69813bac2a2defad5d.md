[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-15 15:25:45

refs/heads/add/reconstruct-membership

[6ee68d2](https://github.com/rawstor/librawstor/commit/6ee68d2c3fcae99bbb0ccf69813bac2a2defad5d)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16925: Tue Dec 15 15:24:17 2026
  read: IOPS=26.2k, BW=103MiB/s (107MB/s)(1025MiB/10001msec)
    slat (nsec): min=1101, max=100622, avg=1263.33, stdev=475.18
    clat (usec): min=31, max=1260, avg=36.64, stdev=11.32
     lat (usec): min=32, max=1263, avg=37.91, stdev=11.38
    clat percentiles (usec):
     |  1.00th=[   33],  5.00th=[   34], 10.00th=[   34], 20.00th=[   34],
     | 30.00th=[   35], 40.00th=[   35], 50.00th=[   36], 60.00th=[   37],
     | 70.00th=[   37], 80.00th=[   39], 90.00th=[   41], 95.00th=[   44],
     | 99.00th=[   52], 99.50th=[   57], 99.90th=[  221], 99.95th=[  293],
     | 99.99th=[  416]
   bw (  KiB/s): min=96296, max=110992, per=100.00%, avg=105027.60, stdev=3449.85, samples=20
   iops        : min=24074, max=27748, avg=26256.85, stdev=862.46, samples=20
  lat (usec)   : 50=98.55%, 100=1.21%, 250=0.17%, 500=0.07%, 750=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=13.38%, sys=31.65%, ctx=262451, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=262451,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16931: Tue Dec 15 15:24:17 2026
  write: IOPS=3153, BW=12.3MiB/s (12.9MB/s)(123MiB/10001msec); 0 zone resets
    slat (nsec): min=1592, max=424541, avg=2337.15, stdev=2517.08
    clat (usec): min=228, max=3008, avg=314.40, stdev=73.49
     lat (usec): min=230, max=3012, avg=316.73, stdev=74.04
    clat percentiles (usec):
     |  1.00th=[  245],  5.00th=[  258], 10.00th=[  265], 20.00th=[  281],
     | 30.00th=[  293], 40.00th=[  302], 50.00th=[  310], 60.00th=[  318],
     | 70.00th=[  326], 80.00th=[  334], 90.00th=[  355], 95.00th=[  371],
     | 99.00th=[  529], 99.50th=[  685], 99.90th=[ 1303], 99.95th=[ 1713],
     | 99.99th=[ 2573]
   bw (  KiB/s): min=11336, max=13040, per=100.00%, avg=12618.95, stdev=393.84, samples=20
   iops        : min= 2834, max= 3260, avg=3154.80, stdev=98.50, samples=20
  lat (usec)   : 250=2.14%, 500=96.65%, 750=0.87%, 1000=0.16%
  lat (msec)   : 2=0.16%, 4=0.03%
  cpu          : usr=2.11%, sys=4.26%, ctx=31541, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,31539,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=103MiB/s (107MB/s), 103MiB/s-103MiB/s (107MB/s-107MB/s), io=1025MiB (1075MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.3MiB/s (12.9MB/s), 12.3MiB/s-12.3MiB/s (12.9MB/s-12.9MB/s), io=123MiB (129MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/81014, sectors=16/1831856, merge=0/121838, ticks=3/22300, in_queue=22303, util=36.86%
```
