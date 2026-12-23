[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-23 12:19:44

refs/heads/fix/resync-across-close

[c7ef82f](https://github.com/rawstor/librawstor/commit/c7ef82ff4fa6ffc79df76c4cb1ce86c6c742f8ce)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17041: Wed Dec 23 12:14:22 2026
  read: IOPS=36.4k, BW=142MiB/s (149MB/s)(1423MiB/10001msec)
    slat (nsec): min=774, max=461215, avg=3329.71, stdev=1739.56
    clat (usec): min=24, max=3803, avg=51.02, stdev=18.08
     lat (usec): min=26, max=3809, avg=54.35, stdev=18.18
    clat percentiles (usec):
     |  1.00th=[   28],  5.00th=[   40], 10.00th=[   43], 20.00th=[   45],
     | 30.00th=[   46], 40.00th=[   46], 50.00th=[   48], 60.00th=[   50],
     | 70.00th=[   54], 80.00th=[   59], 90.00th=[   65], 95.00th=[   71],
     | 99.00th=[   86], 99.50th=[   93], 99.90th=[  139], 99.95th=[  206],
     | 99.99th=[  685]
   bw (  KiB/s): min=133664, max=155128, per=100.00%, avg=145820.05, stdev=6288.61, samples=20
   iops        : min=33416, max=38782, avg=36454.95, stdev=1572.19, samples=20
  lat (usec)   : 50=60.45%, 100=39.23%, 250=0.28%, 500=0.02%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=37.29%, sys=36.22%, ctx=163598, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=364380,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17045: Wed Dec 23 12:14:22 2026
  write: IOPS=4503, BW=17.6MiB/s (18.4MB/s)(176MiB/10001msec); 0 zone resets
    slat (nsec): min=1222, max=67147, avg=8022.50, stdev=3045.96
    clat (usec): min=268, max=5670, avg=434.62, stdev=133.27
     lat (usec): min=275, max=5677, avg=442.64, stdev=132.93
    clat percentiles (usec):
     |  1.00th=[  306],  5.00th=[  326], 10.00th=[  343], 20.00th=[  359],
     | 30.00th=[  375], 40.00th=[  392], 50.00th=[  408], 60.00th=[  424],
     | 70.00th=[  445], 80.00th=[  486], 90.00th=[  562], 95.00th=[  627],
     | 99.00th=[  816], 99.50th=[ 1029], 99.90th=[ 1467], 99.95th=[ 2474],
     | 99.99th=[ 4424]
   bw (  KiB/s): min=17234, max=18468, per=100.00%, avg=18021.05, stdev=361.63, samples=20
   iops        : min= 4308, max= 4617, avg=4505.20, stdev=90.52, samples=20
  lat (usec)   : 500=82.43%, 750=16.07%, 1000=0.96%
  lat (msec)   : 2=0.48%, 4=0.04%, 10=0.02%
  cpu          : usr=9.60%, sys=9.90%, ctx=41925, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,45036,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=142MiB/s (149MB/s), 142MiB/s-142MiB/s (149MB/s-149MB/s), io=1423MiB (1493MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=17.6MiB/s (18.4MB/s), 17.6MiB/s-17.6MiB/s (18.4MB/s-18.4MB/s), io=176MiB (184MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/112359, sectors=0/2599424, merge=0/183497, ticks=0/12350, in_queue=12350, util=29.20%
```
