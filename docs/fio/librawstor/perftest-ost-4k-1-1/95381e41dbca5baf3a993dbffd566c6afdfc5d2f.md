[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-30 11:19:13

refs/heads/add/exclusive-writer

[95381e4](https://github.com/rawstor/librawstor/commit/95381e41dbca5baf3a993dbffd566c6afdfc5d2f)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2588: Wed Dec 30 11:17:48 2026
  read: IOPS=10.5k, BW=41.1MiB/s (43.1MB/s)(411MiB/10001msec)
    slat (nsec): min=5029, max=40074, avg=6349.34, stdev=1804.85
    clat (usec): min=69, max=1912, avg=87.29, stdev=16.96
     lat (usec): min=74, max=1917, avg=93.64, stdev=17.73
    clat percentiles (usec):
     |  1.00th=[   72],  5.00th=[   74], 10.00th=[   75], 20.00th=[   76],
     | 30.00th=[   77], 40.00th=[   79], 50.00th=[   82], 60.00th=[   88],
     | 70.00th=[   96], 80.00th=[  101], 90.00th=[  104], 95.00th=[  112],
     | 99.00th=[  128], 99.50th=[  131], 99.90th=[  141], 99.95th=[  147],
     | 99.99th=[  302]
   bw (  KiB/s): min=36793, max=46032, per=100.00%, avg=42136.45, stdev=3102.72, samples=20
   iops        : min= 9198, max=11508, avg=10534.00, stdev=775.70, samples=20
  lat (usec)   : 100=78.43%, 250=21.56%, 500=0.01%, 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=22.09%, sys=28.92%, ctx=105335, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=105296,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2593: Wed Dec 30 11:17:48 2026
  write: IOPS=2081, BW=8325KiB/s (8525kB/s)(81.3MiB/10001msec); 0 zone resets
    slat (nsec): min=7955, max=44122, avg=10487.86, stdev=2886.04
    clat (usec): min=336, max=17195, avg=468.12, stdev=224.19
     lat (usec): min=345, max=17205, avg=478.61, stdev=224.21
    clat percentiles (usec):
     |  1.00th=[  359],  5.00th=[  375], 10.00th=[  383], 20.00th=[  404],
     | 30.00th=[  420], 40.00th=[  433], 50.00th=[  445], 60.00th=[  457],
     | 70.00th=[  474], 80.00th=[  494], 90.00th=[  529], 95.00th=[  578],
     | 99.00th=[  857], 99.50th=[ 1418], 99.90th=[ 3228], 99.95th=[ 3523],
     | 99.99th=[ 6718]
   bw (  KiB/s): min= 7936, max= 8705, per=100.00%, avg=8328.05, stdev=214.94, samples=20
   iops        : min= 1984, max= 2176, avg=2082.00, stdev=53.71, samples=20
  lat (usec)   : 500=83.10%, 750=15.26%, 1000=0.96%
  lat (msec)   : 2=0.29%, 4=0.35%, 10=0.03%, 20=0.01%
  cpu          : usr=6.95%, sys=5.59%, ctx=20821, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20814,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=41.1MiB/s (43.1MB/s), 41.1MiB/s-41.1MiB/s (43.1MB/s-43.1MB/s), io=411MiB (431MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8325KiB/s (8525kB/s), 8325KiB/s-8325KiB/s (8525kB/s-8525kB/s), io=81.3MiB (85.3MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/53127, sectors=8/1231912, merge=0/80469, ticks=0/7409, in_queue=7411, util=26.39%
```
