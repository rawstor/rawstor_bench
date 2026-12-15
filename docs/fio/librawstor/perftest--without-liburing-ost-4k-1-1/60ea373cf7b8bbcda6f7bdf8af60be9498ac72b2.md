[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-15 14:39:24

refs/heads/rawlogstore/04a-store-core

[60ea373](https://github.com/rawstor/librawstor/commit/60ea373cf7b8bbcda6f7bdf8af60be9498ac72b2)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17248: Tue Dec 15 14:38:31 2026
  read: IOPS=14.2k, BW=55.5MiB/s (58.2MB/s)(555MiB/10001msec)
    slat (nsec): min=2752, max=43205, avg=3729.45, stdev=1215.31
    clat (usec): min=49, max=1375, avg=65.89, stdev=12.93
     lat (usec): min=52, max=1380, avg=69.62, stdev=13.43
    clat percentiles (usec):
     |  1.00th=[   52],  5.00th=[   53], 10.00th=[   55], 20.00th=[   56],
     | 30.00th=[   58], 40.00th=[   60], 50.00th=[   63], 60.00th=[   68],
     | 70.00th=[   72], 80.00th=[   77], 90.00th=[   82], 95.00th=[   87],
     | 99.00th=[  100], 99.50th=[  106], 99.90th=[  122], 99.95th=[  133],
     | 99.99th=[  326]
   bw (  KiB/s): min=52360, max=62464, per=100.00%, avg=56818.95, stdev=2710.17, samples=20
   iops        : min=13090, max=15616, avg=14204.75, stdev=677.47, samples=20
  lat (usec)   : 50=0.01%, 100=98.97%, 250=1.01%, 500=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=21.28%, sys=19.76%, ctx=142008, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=141995,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17252: Tue Dec 15 14:38:31 2026
  write: IOPS=2694, BW=10.5MiB/s (11.0MB/s)(105MiB/10001msec); 0 zone resets
    slat (nsec): min=4394, max=35027, avg=7280.62, stdev=1814.99
    clat (usec): min=245, max=1224, avg=362.38, stdev=61.27
     lat (usec): min=251, max=1245, avg=369.67, stdev=61.50
    clat percentiles (usec):
     |  1.00th=[  269],  5.00th=[  281], 10.00th=[  293], 20.00th=[  314],
     | 30.00th=[  330], 40.00th=[  347], 50.00th=[  359], 60.00th=[  371],
     | 70.00th=[  383], 80.00th=[  400], 90.00th=[  424], 95.00th=[  453],
     | 99.00th=[  578], 99.50th=[  652], 99.90th=[  840], 99.95th=[  881],
     | 99.99th=[  979]
   bw (  KiB/s): min=10248, max=11272, per=100.00%, avg=10783.30, stdev=289.43, samples=20
   iops        : min= 2562, max= 2818, avg=2695.80, stdev=72.36, samples=20
  lat (usec)   : 250=0.01%, 500=97.74%, 750=2.04%, 1000=0.19%
  lat (msec)   : 2=0.01%
  cpu          : usr=6.10%, sys=4.93%, ctx=26953, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,26950,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=55.5MiB/s (58.2MB/s), 55.5MiB/s-55.5MiB/s (58.2MB/s-58.2MB/s), io=555MiB (582MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.5MiB/s (11.0MB/s), 10.5MiB/s-10.5MiB/s (11.0MB/s-11.0MB/s), io=105MiB (110MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/68830, sectors=0/1585552, merge=0/104044, ticks=0/7443, in_queue=7443, util=27.87%
```
