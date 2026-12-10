[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-10 19:12:27

refs/heads/add/raw-logstore

[f5c4eb2](https://github.com/rawstor/librawstor/commit/f5c4eb2d6bf00d8ccfac70edb7dadee1ab106ea6)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17011: Thu Dec 10 19:11:46 2026
  read: IOPS=41.5k, BW=162MiB/s (170MB/s)(1621MiB/10001msec)
    slat (nsec): min=358, max=83149, avg=1527.44, stdev=954.29
    clat (usec): min=20, max=1471, avg=46.44, stdev=16.60
     lat (usec): min=21, max=1473, avg=47.97, stdev=16.51
    clat percentiles (usec):
     |  1.00th=[   23],  5.00th=[   26], 10.00th=[   28], 20.00th=[   31],
     | 30.00th=[   36], 40.00th=[   42], 50.00th=[   50], 60.00th=[   53],
     | 70.00th=[   57], 80.00th=[   59], 90.00th=[   61], 95.00th=[   65],
     | 99.00th=[   80], 99.50th=[   87], 99.90th=[  219], 99.95th=[  265],
     | 99.99th=[  371]
   bw (  KiB/s): min=147968, max=193912, per=100.00%, avg=166027.10, stdev=12009.83, samples=20
   iops        : min=36992, max=48478, avg=41506.65, stdev=3002.49, samples=20
  lat (usec)   : 50=51.42%, 100=48.33%, 250=0.18%, 500=0.06%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=27.74%, sys=28.56%, ctx=242224, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=414847,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17013: Thu Dec 10 19:11:46 2026
  write: IOPS=6773, BW=26.5MiB/s (27.7MB/s)(265MiB/10001msec); 0 zone resets
    slat (nsec): min=644, max=39878, avg=3971.08, stdev=2825.57
    clat (usec): min=143, max=1570, avg=290.73, stdev=86.71
     lat (usec): min=146, max=1572, avg=294.70, stdev=86.43
    clat percentiles (usec):
     |  1.00th=[  186],  5.00th=[  198], 10.00th=[  206], 20.00th=[  221],
     | 30.00th=[  233], 40.00th=[  243], 50.00th=[  253], 60.00th=[  273],
     | 70.00th=[  343], 80.00th=[  388], 90.00th=[  424], 95.00th=[  445],
     | 99.00th=[  494], 99.50th=[  519], 99.90th=[  635], 99.95th=[  857],
     | 99.99th=[  988]
   bw (  KiB/s): min=24888, max=28848, per=100.00%, avg=27110.70, stdev=1062.22, samples=20
   iops        : min= 6222, max= 7212, avg=6777.60, stdev=265.54, samples=20
  lat (usec)   : 250=47.13%, 500=52.11%, 750=0.68%, 1000=0.06%
  lat (msec)   : 2=0.01%
  cpu          : usr=7.60%, sys=6.49%, ctx=43629, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,67746,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=162MiB/s (170MB/s), 162MiB/s-162MiB/s (170MB/s-170MB/s), io=1621MiB (1699MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=26.5MiB/s (27.7MB/s), 26.5MiB/s-26.5MiB/s (27.7MB/s-27.7MB/s), io=265MiB (277MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/402774, sectors=0/3222192, merge=0/0, ticks=0/61566, in_queue=61566, util=28.70%, aggrios=0/127559, aggsectors=0/1889240, aggrmerge=0/108595, aggrticks=0/4095, aggrin_queue=4095, aggrutil=24.79%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/255119, sectors=0/3778480, merge=0/217191, ticks=0/8191, in_queue=8191, util=24.79%
```
