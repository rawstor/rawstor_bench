[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-28 18:04:56

refs/heads/fix/test-mirror-dynamic-ports

[ab99cf1](https://github.com/rawstor/librawstor/commit/ab99cf175baa5da0cd3162e7e2ea28fef3775fdb)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18347: Mon Dec 28 18:01:20 2026
  read: IOPS=16.0k, BW=62.7MiB/s (65.7MB/s)(627MiB/10001msec)
    slat (usec): min=3, max=166, avg= 4.03, stdev= 1.50
    clat (usec): min=45, max=1247, avg=57.67, stdev=14.18
     lat (usec): min=48, max=1256, avg=61.70, stdev=14.85
    clat percentiles (usec):
     |  1.00th=[   47],  5.00th=[   47], 10.00th=[   48], 20.00th=[   49],
     | 30.00th=[   50], 40.00th=[   51], 50.00th=[   52], 60.00th=[   56],
     | 70.00th=[   64], 80.00th=[   70], 90.00th=[   73], 95.00th=[   77],
     | 99.00th=[   93], 99.50th=[   99], 99.90th=[  204], 99.95th=[  260],
     | 99.99th=[  375]
   bw (  KiB/s): min=55192, max=73899, per=100.00%, avg=64193.55, stdev=4916.67, samples=20
   iops        : min=13798, max=18474, avg=16048.30, stdev=1229.12, samples=20
  lat (usec)   : 50=36.09%, 100=63.45%, 250=0.40%, 500=0.06%
  lat (msec)   : 2=0.01%
  cpu          : usr=19.32%, sys=28.28%, ctx=160417, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=160407,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18358: Mon Dec 28 18:01:20 2026
  write: IOPS=1269, BW=5079KiB/s (5201kB/s)(49.6MiB/10001msec); 0 zone resets
    slat (usec): min=4, max=134, avg= 8.85, stdev= 3.32
    clat (usec): min=285, max=255308, avg=777.18, stdev=4655.52
     lat (usec): min=293, max=255328, avg=786.03, stdev=4655.70
    clat percentiles (usec):
     |  1.00th=[   318],  5.00th=[   343], 10.00th=[   359], 20.00th=[   375],
     | 30.00th=[   392], 40.00th=[   404], 50.00th=[   416], 60.00th=[   429],
     | 70.00th=[   445], 80.00th=[   474], 90.00th=[   578], 95.00th=[   979],
     | 99.00th=[  7177], 99.50th=[ 15270], 99.90th=[ 52691], 99.95th=[ 79168],
     | 99.99th=[233833]
   bw (  KiB/s): min= 2384, max= 7368, per=100.00%, avg=5080.75, stdev=1416.78, samples=20
   iops        : min=  596, max= 1842, avg=1270.10, stdev=354.20, samples=20
  lat (usec)   : 500=84.71%, 750=8.44%, 1000=1.95%
  lat (msec)   : 2=2.39%, 4=0.83%, 10=0.91%, 20=0.45%, 50=0.20%
  lat (msec)   : 100=0.09%, 250=0.02%, 500=0.01%
  cpu          : usr=2.96%, sys=3.15%, ctx=12698, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,12698,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=62.7MiB/s (65.7MB/s), 62.7MiB/s-62.7MiB/s (65.7MB/s-65.7MB/s), io=627MiB (657MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=5079KiB/s (5201kB/s), 5079KiB/s-5079KiB/s (5201kB/s-5201kB/s), io=49.6MiB (52.0MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=20/31788, sectors=1088/687944, merge=0/48195, ticks=7/10673, in_queue=10723, util=38.74%
```
