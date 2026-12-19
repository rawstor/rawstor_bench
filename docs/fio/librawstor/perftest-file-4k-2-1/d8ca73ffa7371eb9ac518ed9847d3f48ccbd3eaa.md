[&lt; back](..)

# perftest-file-4k-2-1

2026-12-19 14:21:26

refs/heads/fix/quorum-recovery

[d8ca73f](https://github.com/rawstor/librawstor/commit/d8ca73ffa7371eb9ac518ed9847d3f48ccbd3eaa)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16913: Sat Dec 19 14:20:44 2026
  read: IOPS=367k, BW=1433MiB/s (1502MB/s)(14.0GiB/10001msec)
    slat (nsec): min=480, max=48691, avg=586.53, stdev=291.05
    clat (nsec): min=3707, max=108112, avg=4633.54, stdev=885.10
     lat (nsec): min=4298, max=108673, avg=5220.07, stdev=948.34
    clat percentiles (nsec):
     |  1.00th=[ 4128],  5.00th=[ 4256], 10.00th=[ 4320], 20.00th=[ 4384],
     | 30.00th=[ 4448], 40.00th=[ 4512], 50.00th=[ 4576], 60.00th=[ 4576],
     | 70.00th=[ 4640], 80.00th=[ 4704], 90.00th=[ 4832], 95.00th=[ 4960],
     | 99.00th=[ 6752], 99.50th=[ 9792], 99.90th=[15808], 99.95th=[21632],
     | 99.99th=[26496]
   bw (  MiB/s): min= 1409, max= 1450, per=100.00%, avg=1433.56, stdev=10.49, samples=20
   iops        : min=360731, max=371454, avg=366992.60, stdev=2685.31, samples=20
  lat (usec)   : 4=0.09%, 10=99.42%, 20=0.43%, 50=0.06%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=45.90%, sys=54.08%, ctx=71, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3667970,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16916: Sat Dec 19 14:20:44 2026
  write: IOPS=3759, BW=14.7MiB/s (15.4MB/s)(147MiB/10001msec); 0 zone resets
    slat (nsec): min=621, max=24656, avg=2734.96, stdev=1312.34
    clat (usec): min=248, max=9123, avg=527.80, stdev=319.06
     lat (usec): min=250, max=9125, avg=530.54, stdev=319.00
    clat percentiles (usec):
     |  1.00th=[  285],  5.00th=[  310], 10.00th=[  334], 20.00th=[  367],
     | 30.00th=[  392], 40.00th=[  420], 50.00th=[  449], 60.00th=[  490],
     | 70.00th=[  553], 80.00th=[  635], 90.00th=[  734], 95.00th=[  857],
     | 99.00th=[ 1991], 99.50th=[ 2409], 99.90th=[ 4178], 99.95th=[ 5669],
     | 99.99th=[ 6390]
   bw (  KiB/s): min=13936, max=15864, per=100.00%, avg=15043.10, stdev=557.28, samples=20
   iops        : min= 3484, max= 3966, avg=3760.70, stdev=139.27, samples=20
  lat (usec)   : 250=0.01%, 500=61.78%, 750=29.41%, 1000=5.66%
  lat (msec)   : 2=2.15%, 4=0.89%, 10=0.11%
  cpu          : usr=3.54%, sys=3.97%, ctx=39925, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,37594,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1433MiB/s (1502MB/s), 1433MiB/s-1433MiB/s (1502MB/s-1502MB/s), io=14.0GiB (15.0GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.7MiB/s (15.4MB/s), 14.7MiB/s-14.7MiB/s (15.4MB/s-15.4MB/s), io=147MiB (154MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/91208, sectors=8/2024872, merge=0/135175, ticks=0/14078, in_queue=14078, util=36.63%
```
