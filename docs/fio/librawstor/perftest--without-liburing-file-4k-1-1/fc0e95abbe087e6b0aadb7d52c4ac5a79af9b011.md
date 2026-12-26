[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-26 12:29:36

refs/heads/main

[fc0e95a](https://github.com/rawstor/librawstor/commit/fc0e95abbe087e6b0aadb7d52c4ac5a79af9b011)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16716: Sat Dec 26 12:26:39 2026
  read: IOPS=258k, BW=1009MiB/s (1058MB/s)(9.85GiB/10001msec)
    slat (nsec): min=1291, max=48221, avg=1486.16, stdev=364.40
    clat (nsec): min=1582, max=48081, avg=2175.72, stdev=454.43
     lat (nsec): min=3035, max=50485, avg=3661.89, stdev=588.70
    clat percentiles (nsec):
     |  1.00th=[ 1960],  5.00th=[ 1976], 10.00th=[ 2008], 20.00th=[ 2064],
     | 30.00th=[ 2096], 40.00th=[ 2128], 50.00th=[ 2128], 60.00th=[ 2160],
     | 70.00th=[ 2192], 80.00th=[ 2256], 90.00th=[ 2288], 95.00th=[ 2352],
     | 99.00th=[ 2640], 99.50th=[ 2832], 99.90th=[10304], 99.95th=[11200],
     | 99.99th=[14528]
   bw (  KiB/s): min=1022488, max=1040480, per=100.00%, avg=1033729.90, stdev=4803.88, samples=20
   iops        : min=255622, max=260120, avg=258432.35, stdev=1200.87, samples=20
  lat (usec)   : 2=7.66%, 4=92.07%, 10=0.11%, 20=0.16%, 50=0.01%
  cpu          : usr=41.63%, sys=58.36%, ctx=68, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2583028,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16723: Sat Dec 26 12:26:39 2026
  write: IOPS=2326, BW=9307KiB/s (9530kB/s)(90.9MiB/10001msec); 0 zone resets
    slat (nsec): min=1712, max=21052, avg=2608.68, stdev=868.55
    clat (usec): min=191, max=204461, avg=426.60, stdev=3289.55
     lat (usec): min=193, max=204464, avg=429.21, stdev=3289.57
    clat percentiles (usec):
     |  1.00th=[   208],  5.00th=[   219], 10.00th=[   227], 20.00th=[   245],
     | 30.00th=[   265], 40.00th=[   273], 50.00th=[   281], 60.00th=[   293],
     | 70.00th=[   302], 80.00th=[   314], 90.00th=[   338], 95.00th=[   392],
     | 99.00th=[  1319], 99.50th=[  4621], 99.90th=[ 23462], 99.95th=[ 58983],
     | 99.99th=[198181]
   bw (  KiB/s): min= 2848, max=12312, per=100.00%, avg=9310.05, stdev=2650.65, samples=20
   iops        : min=  712, max= 3078, avg=2327.45, stdev=662.65, samples=20
  lat (usec)   : 250=21.89%, 500=75.19%, 750=1.15%, 1000=0.40%
  lat (msec)   : 2=0.65%, 4=0.18%, 10=0.24%, 20=0.16%, 50=0.08%
  lat (msec)   : 100=0.03%, 250=0.03%
  cpu          : usr=1.24%, sys=1.91%, ctx=23282, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,23269,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1009MiB/s (1058MB/s), 1009MiB/s-1009MiB/s (1058MB/s-1058MB/s), io=9.85GiB (10.6GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9307KiB/s (9530kB/s), 9307KiB/s-9307KiB/s (9530kB/s-9530kB/s), io=90.9MiB (95.3MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=3/54595, sectors=24/1343256, merge=0/82017, ticks=353/30689, in_queue=31042, util=44.31%
```
