[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-26 20:57:23

refs/heads/add/register-user-data

[9fa94a3](https://github.com/rawstor/librawstor/commit/9fa94a3a3b7eaa0937caaaf575afdc82e0e8ad91)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16713: Sat Dec 26 20:55:27 2026
  read: IOPS=265k, BW=1034MiB/s (1085MB/s)(10.1GiB/10001msec)
    slat (nsec): min=1272, max=159964, avg=1559.84, stdev=463.14
    clat (usec): min=4, max=204, avg= 5.80, stdev= 1.28
     lat (usec): min=6, max=206, avg= 7.36, stdev= 1.38
    clat percentiles (nsec):
     |  1.00th=[ 5216],  5.00th=[ 5408], 10.00th=[ 5472], 20.00th=[ 5536],
     | 30.00th=[ 5600], 40.00th=[ 5664], 50.00th=[ 5728], 60.00th=[ 5792],
     | 70.00th=[ 5792], 80.00th=[ 5920], 90.00th=[ 5984], 95.00th=[ 6112],
     | 99.00th=[ 7328], 99.50th=[13504], 99.90th=[17792], 99.95th=[22144],
     | 99.99th=[56064]
   bw (  MiB/s): min=  966, max= 1052, per=100.00%, avg=1035.04, stdev=17.69, samples=20
   iops        : min=247372, max=269382, avg=264969.75, stdev=4528.04, samples=20
  lat (usec)   : 10=99.34%, 20=0.60%, 50=0.05%, 100=0.01%, 250=0.01%
  cpu          : usr=39.64%, sys=60.35%, ctx=55, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2648286,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16718: Sat Dec 26 20:55:27 2026
  write: IOPS=2912, BW=11.4MiB/s (11.9MB/s)(114MiB/10001msec); 0 zone resets
    slat (nsec): min=1562, max=107598, avg=3160.30, stdev=1672.67
    clat (usec): min=201, max=181080, avg=682.73, stdev=3321.92
     lat (usec): min=203, max=181084, avg=685.89, stdev=3321.99
    clat percentiles (usec):
     |  1.00th=[   233],  5.00th=[   255], 10.00th=[   273], 20.00th=[   302],
     | 30.00th=[   322], 40.00th=[   343], 50.00th=[   363], 60.00th=[   383],
     | 70.00th=[   408], 80.00th=[   453], 90.00th=[   635], 95.00th=[   955],
     | 99.00th=[  8717], 99.50th=[ 16319], 99.90th=[ 31327], 99.95th=[ 43779],
     | 99.99th=[166724]
   bw (  KiB/s): min= 4272, max=19200, per=100.00%, avg=11654.85, stdev=3987.79, samples=20
   iops        : min= 1068, max= 4800, avg=2913.60, stdev=996.99, samples=20
  lat (usec)   : 250=3.59%, 500=80.62%, 750=8.68%, 1000=2.38%
  lat (msec)   : 2=2.31%, 4=0.84%, 10=0.64%, 20=0.60%, 50=0.28%
  lat (msec)   : 100=0.02%, 250=0.03%
  cpu          : usr=2.05%, sys=2.45%, ctx=25641, majf=0, minf=38
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,29128,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1034MiB/s (1085MB/s), 1034MiB/s-1034MiB/s (1085MB/s-1085MB/s), io=10.1GiB (10.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.4MiB/s (11.9MB/s), 11.4MiB/s-11.4MiB/s (11.9MB/s-11.9MB/s), io=114MiB (119MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/68975, sectors=16/1614136, merge=0/101231, ticks=18/44677, in_queue=44698, util=43.64%
```
