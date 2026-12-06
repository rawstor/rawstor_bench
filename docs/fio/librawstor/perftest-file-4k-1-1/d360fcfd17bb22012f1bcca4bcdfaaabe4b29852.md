[&lt; back](..)

# perftest-file-4k-1-1

2026-12-06 21:57:51

refs/heads/docs/migration-membership

[d360fcf](https://github.com/rawstor/librawstor/commit/d360fcfd17bb22012f1bcca4bcdfaaabe4b29852)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17204: Sun Dec  6 21:57:13 2026
  read: IOPS=500k, BW=1952MiB/s (2047MB/s)(19.1GiB/10001msec)
    slat (nsec): min=258, max=47073, avg=312.07, stdev=196.80
    clat (nsec): min=867, max=547402, avg=1486.03, stdev=515.52
     lat (nsec): min=1146, max=547883, avg=1798.10, stdev=560.97
    clat percentiles (nsec):
     |  1.00th=[ 1240],  5.00th=[ 1288], 10.00th=[ 1320], 20.00th=[ 1368],
     | 30.00th=[ 1400], 40.00th=[ 1432], 50.00th=[ 1464], 60.00th=[ 1480],
     | 70.00th=[ 1528], 80.00th=[ 1560], 90.00th=[ 1624], 95.00th=[ 1672],
     | 99.00th=[ 1832], 99.50th=[ 1992], 99.90th=[10944], 99.95th=[11328],
     | 99.99th=[15808]
   bw (  MiB/s): min= 1938, max= 1962, per=100.00%, avg=1953.03, stdev= 6.13, samples=20
   iops        : min=496352, max=502394, avg=499976.45, stdev=1569.42, samples=20
  lat (nsec)   : 1000=0.01%
  lat (usec)   : 2=99.52%, 4=0.29%, 10=0.04%, 20=0.15%, 50=0.01%
  lat (usec)   : 100=0.01%, 750=0.01%
  cpu          : usr=41.25%, sys=58.73%, ctx=81, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4997766,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17208: Sun Dec  6 21:57:13 2026
  write: IOPS=2059, BW=8240KiB/s (8438kB/s)(80.5MiB/10001msec); 0 zone resets
    slat (nsec): min=981, max=33748, avg=1626.25, stdev=1140.46
    clat (usec): min=314, max=101667, avg=482.96, stdev=1124.06
     lat (usec): min=316, max=101669, avg=484.59, stdev=1124.06
    clat percentiles (usec):
     |  1.00th=[  355],  5.00th=[  375], 10.00th=[  392], 20.00th=[  412],
     | 30.00th=[  433], 40.00th=[  445], 50.00th=[  457], 60.00th=[  474],
     | 70.00th=[  490], 80.00th=[  510], 90.00th=[  545], 95.00th=[  578],
     | 99.00th=[  693], 99.50th=[  791], 99.90th=[ 1598], 99.95th=[ 2278],
     | 99.99th=[73925]
   bw (  KiB/s): min= 5352, max= 8873, per=100.00%, avg=8244.15, stdev=854.92, samples=20
   iops        : min= 1338, max= 2218, avg=2061.00, stdev=213.71, samples=20
  lat (usec)   : 500=75.87%, 750=23.49%, 1000=0.43%
  lat (msec)   : 2=0.14%, 4=0.04%, 10=0.01%, 100=0.01%, 250=0.01%
  cpu          : usr=1.35%, sys=1.44%, ctx=20906, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20602,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1952MiB/s (2047MB/s), 1952MiB/s-1952MiB/s (2047MB/s-2047MB/s), io=19.1GiB (20.5GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8240KiB/s (8438kB/s), 8240KiB/s-8240KiB/s (8438kB/s-8438kB/s), io=80.5MiB (84.4MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/53165, sectors=8/1248120, merge=0/80059, ticks=8/18985, in_queue=18996, util=41.16%
```
