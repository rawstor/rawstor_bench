[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-06 21:57:51

refs/heads/docs/migration-membership

[d360fcf](https://github.com/rawstor/librawstor/commit/d360fcfd17bb22012f1bcca4bcdfaaabe4b29852)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17211: Sun Dec  6 21:57:30 2026
  read: IOPS=19.7k, BW=77.0MiB/s (80.8MB/s)(770MiB/10001msec)
    slat (nsec): min=1926, max=34282, avg=2299.99, stdev=744.14
    clat (usec): min=35, max=1101, avg=48.01, stdev= 8.80
     lat (usec): min=38, max=1105, avg=50.31, stdev= 8.99
    clat percentiles (usec):
     |  1.00th=[   38],  5.00th=[   42], 10.00th=[   43], 20.00th=[   43],
     | 30.00th=[   44], 40.00th=[   45], 50.00th=[   46], 60.00th=[   47],
     | 70.00th=[   49], 80.00th=[   52], 90.00th=[   58], 95.00th=[   64],
     | 99.00th=[   77], 99.50th=[   83], 99.90th=[  100], 99.95th=[  115],
     | 99.99th=[  302]
   bw (  KiB/s): min=67848, max=87150, per=100.00%, avg=78912.05, stdev=4495.30, samples=20
   iops        : min=16962, max=21787, avg=19727.95, stdev=1123.78, samples=20
  lat (usec)   : 50=75.73%, 100=24.17%, 250=0.09%, 500=0.01%, 750=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=22.42%, sys=21.04%, ctx=197183, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=197181,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17215: Sun Dec  6 21:57:30 2026
  write: IOPS=1842, BW=7370KiB/s (7547kB/s)(72.0MiB/10001msec); 0 zone resets
    slat (nsec): min=3146, max=48505, avg=5279.54, stdev=2336.01
    clat (usec): min=378, max=2402, avg=536.68, stdev=70.21
     lat (usec): min=383, max=2416, avg=541.96, stdev=70.61
    clat percentiles (usec):
     |  1.00th=[  424],  5.00th=[  445], 10.00th=[  461], 20.00th=[  482],
     | 30.00th=[  502], 40.00th=[  515], 50.00th=[  529], 60.00th=[  545],
     | 70.00th=[  562], 80.00th=[  586], 90.00th=[  619], 95.00th=[  652],
     | 99.00th=[  734], 99.50th=[  783], 99.90th=[ 1029], 99.95th=[ 1205],
     | 99.99th=[ 2114]
   bw (  KiB/s): min= 7056, max= 7640, per=100.00%, avg=7373.15, stdev=172.42, samples=20
   iops        : min= 1764, max= 1910, avg=1843.15, stdev=43.06, samples=20
  lat (usec)   : 500=29.76%, 750=69.48%, 1000=0.65%
  lat (msec)   : 2=0.10%, 4=0.02%
  cpu          : usr=3.24%, sys=2.64%, ctx=18438, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,18427,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=77.0MiB/s (80.8MB/s), 77.0MiB/s-77.0MiB/s (80.8MB/s-80.8MB/s), io=770MiB (808MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=7370KiB/s (7547kB/s), 7370KiB/s-7370KiB/s (7547kB/s-7547kB/s), io=72.0MiB (75.5MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=2/47395, sectors=16/1135760, merge=0/71242, ticks=21/17764, in_queue=17787, util=37.27%
```
