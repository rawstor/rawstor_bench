[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-10 19:12:26

refs/heads/add/raw-logstore

[f5c4eb2](https://github.com/rawstor/librawstor/commit/f5c4eb2d6bf00d8ccfac70edb7dadee1ab106ea6)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17181: Thu Dec 10 19:11:09 2026
  read: IOPS=25.7k, BW=100MiB/s (105MB/s)(1002MiB/10001msec)
    slat (nsec): min=1061, max=183017, avg=1253.59, stdev=730.96
    clat (usec): min=29, max=962, avg=37.49, stdev=10.50
     lat (usec): min=31, max=963, avg=38.75, stdev=10.62
    clat percentiles (usec):
     |  1.00th=[   33],  5.00th=[   33], 10.00th=[   34], 20.00th=[   34],
     | 30.00th=[   35], 40.00th=[   36], 50.00th=[   37], 60.00th=[   38],
     | 70.00th=[   39], 80.00th=[   40], 90.00th=[   43], 95.00th=[   46],
     | 99.00th=[   55], 99.50th=[   60], 99.90th=[  196], 99.95th=[  262],
     | 99.99th=[  400]
   bw (  KiB/s): min=83296, max=113306, per=100.00%, avg=102697.55, stdev=6936.23, samples=20
   iops        : min=20824, max=28326, avg=25674.35, stdev=1734.08, samples=20
  lat (usec)   : 50=97.68%, 100=2.09%, 250=0.17%, 500=0.05%, 750=0.01%
  lat (usec)   : 1000=0.01%
  cpu          : usr=13.48%, sys=31.49%, ctx=256609, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=256606,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17186: Thu Dec 10 19:11:09 2026
  write: IOPS=3159, BW=12.3MiB/s (12.9MB/s)(123MiB/10001msec); 0 zone resets
    slat (nsec): min=1602, max=20972, avg=2262.20, stdev=707.63
    clat (usec): min=223, max=15142, avg=313.93, stdev=110.29
     lat (usec): min=225, max=15144, avg=316.19, stdev=110.32
    clat percentiles (usec):
     |  1.00th=[  243],  5.00th=[  255], 10.00th=[  265], 20.00th=[  277],
     | 30.00th=[  289], 40.00th=[  302], 50.00th=[  310], 60.00th=[  318],
     | 70.00th=[  326], 80.00th=[  334], 90.00th=[  355], 95.00th=[  371],
     | 99.00th=[  510], 99.50th=[  586], 99.90th=[ 1369], 99.95th=[ 1663],
     | 99.99th=[ 3523]
   bw (  KiB/s): min=12024, max=13322, per=100.00%, avg=12642.55, stdev=349.93, samples=20
   iops        : min= 3006, max= 3330, avg=3160.60, stdev=87.43, samples=20
  lat (usec)   : 250=2.53%, 500=96.42%, 750=0.81%, 1000=0.12%
  lat (msec)   : 2=0.10%, 4=0.02%, 20=0.01%
  cpu          : usr=1.92%, sys=4.34%, ctx=31597, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,31595,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=100MiB/s (105MB/s), 100MiB/s-100MiB/s (105MB/s-105MB/s), io=1002MiB (1051MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.3MiB/s (12.9MB/s), 12.3MiB/s-12.3MiB/s (12.9MB/s-12.9MB/s), io=123MiB (129MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/81256, sectors=16/1832224, merge=0/122251, ticks=0/20209, in_queue=20210, util=36.43%
```
