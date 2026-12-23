[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-23 21:28:50

refs/heads/add/s3-gateway-design

[6b78cab](https://github.com/rawstor/librawstor/commit/6b78cab6ef1e5ffc88993552dbdafae4c56c2bff)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17745: Wed Dec 23 21:18:04 2026
  read: IOPS=11.1k, BW=43.3MiB/s (45.4MB/s)(433MiB/10001msec)
    slat (nsec): min=4679, max=37049, avg=5736.78, stdev=1658.19
    clat (usec): min=67, max=1534, avg=83.26, stdev=14.34
     lat (usec): min=72, max=1540, avg=88.99, stdev=15.10
    clat percentiles (usec):
     |  1.00th=[   70],  5.00th=[   71], 10.00th=[   73], 20.00th=[   74],
     | 30.00th=[   74], 40.00th=[   76], 50.00th=[   77], 60.00th=[   81],
     | 70.00th=[   92], 80.00th=[   97], 90.00th=[  101], 95.00th=[  108],
     | 99.00th=[  124], 99.50th=[  129], 99.90th=[  143], 99.95th=[  153],
     | 99.99th=[  188]
   bw (  KiB/s): min=39086, max=48400, per=100.00%, avg=44348.60, stdev=2496.21, samples=20
   iops        : min= 9771, max=12100, avg=11087.05, stdev=624.19, samples=20
  lat (usec)   : 100=88.62%, 250=11.38%, 500=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=22.65%, sys=27.66%, ctx=110828, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=110820,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17749: Wed Dec 23 21:18:04 2026
  write: IOPS=2116, BW=8465KiB/s (8668kB/s)(82.7MiB/10001msec); 0 zone resets
    slat (nsec): min=7334, max=53870, avg=9703.31, stdev=2471.52
    clat (usec): min=333, max=5316, avg=461.03, stdev=165.76
     lat (usec): min=342, max=5326, avg=470.74, stdev=165.81
    clat percentiles (usec):
     |  1.00th=[  355],  5.00th=[  371], 10.00th=[  379], 20.00th=[  400],
     | 30.00th=[  420], 40.00th=[  433], 50.00th=[  445], 60.00th=[  457],
     | 70.00th=[  469], 80.00th=[  490], 90.00th=[  523], 95.00th=[  562],
     | 99.00th=[  758], 99.50th=[ 1090], 99.90th=[ 2966], 99.95th=[ 3294],
     | 99.99th=[ 4948]
   bw (  KiB/s): min= 8024, max= 8776, per=100.00%, avg=8468.95, stdev=201.88, samples=20
   iops        : min= 2006, max= 2194, avg=2117.20, stdev=50.45, samples=20
  lat (usec)   : 500=84.42%, 750=14.51%, 1000=0.55%
  lat (msec)   : 2=0.19%, 4=0.31%, 10=0.03%
  cpu          : usr=5.90%, sys=6.28%, ctx=21167, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,21165,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=43.3MiB/s (45.4MB/s), 43.3MiB/s-43.3MiB/s (45.4MB/s-45.4MB/s), io=433MiB (454MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8465KiB/s (8668kB/s), 8465KiB/s-8465KiB/s (8668kB/s-8668kB/s), io=82.7MiB (86.7MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/54196, sectors=0/1328024, merge=0/82012, ticks=0/7458, in_queue=7458, util=27.07%
```
