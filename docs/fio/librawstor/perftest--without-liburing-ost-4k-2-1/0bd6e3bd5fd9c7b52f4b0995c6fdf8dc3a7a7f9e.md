[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-27 18:41:48

refs/heads/add/rawrdma-plugin

[0bd6e3b](https://github.com/rawstor/librawstor/commit/0bd6e3bd5fd9c7b52f4b0995c6fdf8dc3a7a7f9e)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18402: Sun Dec 27 18:41:09 2026
  read: IOPS=21.0k, BW=81.9MiB/s (85.9MB/s)(820MiB/10001msec)
    slat (nsec): min=842, max=109676, avg=5902.39, stdev=2066.07
    clat (usec): min=42, max=448, avg=88.44, stdev=18.17
     lat (usec): min=46, max=454, avg=94.35, stdev=18.58
    clat percentiles (usec):
     |  1.00th=[   47],  5.00th=[   62], 10.00th=[   70], 20.00th=[   77],
     | 30.00th=[   80], 40.00th=[   83], 50.00th=[   86], 60.00th=[   92],
     | 70.00th=[   97], 80.00th=[  101], 90.00th=[  110], 95.00th=[  119],
     | 99.00th=[  141], 99.50th=[  153], 99.90th=[  184], 99.95th=[  204],
     | 99.99th=[  277]
   bw (  KiB/s): min=75896, max=90749, per=100.00%, avg=83964.15, stdev=3992.95, samples=20
   iops        : min=18974, max=22687, avg=20990.95, stdev=998.22, samples=20
  lat (usec)   : 50=3.22%, 100=74.43%, 250=22.33%, 500=0.02%
  cpu          : usr=37.95%, sys=38.70%, ctx=92724, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=209807,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18407: Sun Dec 27 18:41:09 2026
  write: IOPS=3537, BW=13.8MiB/s (14.5MB/s)(138MiB/10001msec); 0 zone resets
    slat (nsec): min=1152, max=154210, avg=12569.94, stdev=4551.36
    clat (usec): min=354, max=6322, avg=550.77, stdev=260.28
     lat (usec): min=361, max=6331, avg=563.34, stdev=260.37
    clat percentiles (usec):
     |  1.00th=[  396],  5.00th=[  424], 10.00th=[  441], 20.00th=[  465],
     | 30.00th=[  482], 40.00th=[  498], 50.00th=[  510], 60.00th=[  529],
     | 70.00th=[  545], 80.00th=[  578], 90.00th=[  627], 95.00th=[  701],
     | 99.00th=[ 1401], 99.50th=[ 2835], 99.90th=[ 3556], 99.95th=[ 4621],
     | 99.99th=[ 5604]
   bw (  KiB/s): min=13632, max=14592, per=100.00%, avg=14158.00, stdev=325.06, samples=20
   iops        : min= 3408, max= 3648, avg=3539.50, stdev=81.26, samples=20
  lat (usec)   : 500=41.96%, 750=54.19%, 1000=2.13%
  lat (msec)   : 2=0.90%, 4=0.76%, 10=0.07%
  cpu          : usr=12.04%, sys=12.29%, ctx=32483, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,35382,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=81.9MiB/s (85.9MB/s), 81.9MiB/s-81.9MiB/s (85.9MB/s-85.9MB/s), io=820MiB (859MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=13.8MiB/s (14.5MB/s), 13.8MiB/s-13.8MiB/s (14.5MB/s-14.5MB/s), io=138MiB (145MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/88123, sectors=8/1803872, merge=0/131431, ticks=2/12670, in_queue=12673, util=30.11%
```
