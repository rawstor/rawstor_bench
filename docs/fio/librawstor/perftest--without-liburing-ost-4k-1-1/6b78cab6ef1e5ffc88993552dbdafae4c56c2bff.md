[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-23 21:28:49

refs/heads/add/s3-gateway-design

[6b78cab](https://github.com/rawstor/librawstor/commit/6b78cab6ef1e5ffc88993552dbdafae4c56c2bff)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17285: Wed Dec 23 21:21:33 2026
  read: IOPS=15.0k, BW=58.6MiB/s (61.5MB/s)(586MiB/10001msec)
    slat (usec): min=3, max=182, avg= 4.63, stdev= 1.46
    clat (usec): min=42, max=2323, avg=61.18, stdev=16.61
     lat (usec): min=45, max=2328, avg=65.81, stdev=17.09
    clat percentiles (usec):
     |  1.00th=[   48],  5.00th=[   49], 10.00th=[   49], 20.00th=[   51],
     | 30.00th=[   52], 40.00th=[   55], 50.00th=[   58], 60.00th=[   63],
     | 70.00th=[   68], 80.00th=[   72], 90.00th=[   78], 95.00th=[   83],
     | 99.00th=[   97], 99.50th=[  103], 99.90th=[  139], 99.95th=[  178],
     | 99.99th=[  490]
   bw (  KiB/s): min=51096, max=68544, per=100.00%, avg=60061.00, stdev=4935.70, samples=20
   iops        : min=12774, max=17136, avg=15015.15, stdev=1233.97, samples=20
  lat (usec)   : 50=16.72%, 100=82.59%, 250=0.65%, 500=0.02%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=25.97%, sys=20.92%, ctx=150095, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=150096,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17292: Wed Dec 23 21:21:33 2026
  write: IOPS=2512, BW=9.81MiB/s (10.3MB/s)(98.1MiB/10001msec); 0 zone resets
    slat (usec): min=5, max=628, avg= 8.31, stdev= 5.63
    clat (usec): min=269, max=14423, avg=388.22, stdev=152.58
     lat (usec): min=276, max=14432, avg=396.53, stdev=152.85
    clat percentiles (usec):
     |  1.00th=[  285],  5.00th=[  297], 10.00th=[  310], 20.00th=[  330],
     | 30.00th=[  351], 40.00th=[  363], 50.00th=[  375], 60.00th=[  388],
     | 70.00th=[  400], 80.00th=[  420], 90.00th=[  453], 95.00th=[  494],
     | 99.00th=[  709], 99.50th=[  873], 99.90th=[ 1696], 99.95th=[ 2376],
     | 99.99th=[ 6521]
   bw (  KiB/s): min= 9498, max=10460, per=100.00%, avg=10052.65, stdev=274.43, samples=20
   iops        : min= 2374, max= 2615, avg=2513.10, stdev=68.72, samples=20
  lat (usec)   : 500=95.29%, 750=3.92%, 1000=0.47%
  lat (msec)   : 2=0.25%, 4=0.05%, 10=0.02%, 20=0.01%
  cpu          : usr=6.27%, sys=4.73%, ctx=25125, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,25124,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=58.6MiB/s (61.5MB/s), 58.6MiB/s-58.6MiB/s (61.5MB/s-61.5MB/s), io=586MiB (615MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9.81MiB/s (10.3MB/s), 9.81MiB/s-9.81MiB/s (10.3MB/s-10.3MB/s), io=98.1MiB (103MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/64339, sectors=8/1539296, merge=0/97256, ticks=0/6972, in_queue=6973, util=25.67%
```
