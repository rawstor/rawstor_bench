[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-11-28 15:17:39

refs/heads/ref/mds-database

[c42dca2](https://github.com/rawstor/librawstor/commit/c42dca22311ccdacf33ffbb8cdd12f5e770efb61)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17016: Sat Nov 28 15:17:12 2026
  read: IOPS=9789, BW=38.2MiB/s (40.1MB/s)(382MiB/10001msec)
    slat (nsec): min=3497, max=82654, avg=4908.41, stdev=1824.57
    clat (usec): min=71, max=1017, avg=95.83, stdev=16.38
     lat (usec): min=75, max=1025, avg=100.74, stdev=16.99
    clat percentiles (usec):
     |  1.00th=[   76],  5.00th=[   78], 10.00th=[   79], 20.00th=[   81],
     | 30.00th=[   83], 40.00th=[   87], 50.00th=[   96], 60.00th=[  103],
     | 70.00th=[  105], 80.00th=[  108], 90.00th=[  114], 95.00th=[  123],
     | 99.00th=[  137], 99.50th=[  145], 99.90th=[  204], 99.95th=[  245],
     | 99.99th=[  338]
   bw (  KiB/s): min=35920, max=43536, per=100.00%, avg=39180.75, stdev=1735.56, samples=20
   iops        : min= 8980, max=10884, avg=9795.05, stdev=433.85, samples=20
  lat (usec)   : 100=54.25%, 250=45.71%, 500=0.04%, 750=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=21.06%, sys=24.51%, ctx=97916, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=97908,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17020: Sat Nov 28 15:17:12 2026
  write: IOPS=1993, BW=7975KiB/s (8167kB/s)(77.9MiB/10001msec); 0 zone resets
    slat (nsec): min=6903, max=41767, avg=8983.25, stdev=2296.10
    clat (usec): min=322, max=16069, avg=490.81, stdev=350.51
     lat (usec): min=330, max=16079, avg=499.80, stdev=350.54
    clat percentiles (usec):
     |  1.00th=[  347],  5.00th=[  367], 10.00th=[  383], 20.00th=[  404],
     | 30.00th=[  424], 40.00th=[  441], 50.00th=[  457], 60.00th=[  474],
     | 70.00th=[  498], 80.00th=[  529], 90.00th=[  578], 95.00th=[  644],
     | 99.00th=[  889], 99.50th=[ 1401], 99.90th=[ 4228], 99.95th=[ 7963],
     | 99.99th=[15270]
   bw (  KiB/s): min= 7230, max= 8592, per=100.00%, avg=7978.25, stdev=347.43, samples=20
   iops        : min= 1807, max= 2148, avg=1994.50, stdev=86.92, samples=20
  lat (usec)   : 500=71.43%, 750=26.54%, 1000=1.26%
  lat (msec)   : 2=0.33%, 4=0.30%, 10=0.10%, 20=0.04%
  cpu          : usr=5.44%, sys=5.60%, ctx=19943, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,19940,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=38.2MiB/s (40.1MB/s), 38.2MiB/s-38.2MiB/s (40.1MB/s-40.1MB/s), io=382MiB (401MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=7975KiB/s (8167kB/s), 7975KiB/s-7975KiB/s (8167kB/s-8167kB/s), io=77.9MiB (81.7MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=7/50559, sectors=104/1212752, merge=0/76575, ticks=6/8108, in_queue=8115, util=30.39%
```
