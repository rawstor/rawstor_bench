[&lt; back](..)

# perftest-file-4k-1-1

2026-12-28 08:50:00

refs/heads/worktree-test-port-isolation

[3cb0bff](https://github.com/rawstor/librawstor/commit/3cb0bffe5280dca128fc1fea65cdf8c1d57ed883)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=19139: Mon Dec 28 08:45:11 2026
  read: IOPS=445k, BW=1739MiB/s (1823MB/s)(17.0GiB/10001msec)
    slat (nsec): min=420, max=53701, avg=516.70, stdev=332.56
    clat (nsec): min=1095, max=69184, avg=1507.33, stdev=562.11
     lat (nsec): min=1541, max=74435, avg=2024.03, stdev=683.44
    clat percentiles (nsec):
     |  1.00th=[ 1272],  5.00th=[ 1320], 10.00th=[ 1352], 20.00th=[ 1384],
     | 30.00th=[ 1416], 40.00th=[ 1448], 50.00th=[ 1464], 60.00th=[ 1496],
     | 70.00th=[ 1528], 80.00th=[ 1560], 90.00th=[ 1624], 95.00th=[ 1688],
     | 99.00th=[ 1880], 99.50th=[ 2256], 99.90th=[11072], 99.95th=[14272],
     | 99.99th=[21632]
   bw (  MiB/s): min= 1653, max= 1768, per=100.00%, avg=1740.03, stdev=23.82, samples=20
   iops        : min=423354, max=452738, avg=445447.35, stdev=6096.96, samples=20
  lat (usec)   : 2=99.29%, 4=0.46%, 10=0.07%, 20=0.17%, 50=0.02%
  lat (usec)   : 100=0.01%
  cpu          : usr=49.86%, sys=50.12%, ctx=80, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4452271,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=19143: Mon Dec 28 08:45:11 2026
  write: IOPS=2189, BW=8758KiB/s (8968kB/s)(85.5MiB/10001msec); 0 zone resets
    slat (nsec): min=1501, max=37078, avg=2064.88, stdev=1085.59
    clat (usec): min=324, max=2945, avg=454.06, stdev=61.11
     lat (usec): min=327, max=2947, avg=456.13, stdev=61.17
    clat percentiles (usec):
     |  1.00th=[  363],  5.00th=[  379], 10.00th=[  388], 20.00th=[  408],
     | 30.00th=[  424], 40.00th=[  437], 50.00th=[  449], 60.00th=[  461],
     | 70.00th=[  474], 80.00th=[  494], 90.00th=[  519], 95.00th=[  545],
     | 99.00th=[  619], 99.50th=[  701], 99.90th=[  898], 99.95th=[  996],
     | 99.99th=[ 1188]
   bw (  KiB/s): min= 8240, max= 9032, per=100.00%, avg=8761.35, stdev=238.39, samples=20
   iops        : min= 2060, max= 2258, avg=2190.30, stdev=59.58, samples=20
  lat (usec)   : 500=83.96%, 750=15.71%, 1000=0.29%
  lat (msec)   : 2=0.04%, 4=0.01%
  cpu          : usr=2.02%, sys=1.20%, ctx=22021, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,21896,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1739MiB/s (1823MB/s), 1739MiB/s-1739MiB/s (1823MB/s-1823MB/s), io=17.0GiB (18.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8758KiB/s (8968kB/s), 8758KiB/s-8758KiB/s (8968kB/s-8968kB/s), io=85.5MiB (89.7MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/56197, sectors=8/1163376, merge=0/85042, ticks=1/11648, in_queue=11652, util=39.12%
```
