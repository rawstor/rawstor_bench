[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-28 08:50:00

refs/heads/worktree-test-port-isolation

[3cb0bff](https://github.com/rawstor/librawstor/commit/3cb0bffe5280dca128fc1fea65cdf8c1d57ed883)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18315: Mon Dec 28 08:44:40 2026
  read: IOPS=72.3k, BW=283MiB/s (296MB/s)(2826MiB/10001msec)
    slat (nsec): min=420, max=66781, avg=1275.65, stdev=334.93
    clat (usec): min=18, max=142, avg=26.20, stdev= 4.60
     lat (usec): min=19, max=144, avg=27.48, stdev= 4.63
    clat percentiles (nsec):
     |  1.00th=[18816],  5.00th=[19328], 10.00th=[19840], 20.00th=[21120],
     | 30.00th=[23680], 40.00th=[25472], 50.00th=[26496], 60.00th=[27520],
     | 70.00th=[28800], 80.00th=[29568], 90.00th=[31360], 95.00th=[33024],
     | 99.00th=[39168], 99.50th=[41216], 99.90th=[46336], 99.95th=[49920],
     | 99.99th=[66048]
   bw (  KiB/s): min=266380, max=304216, per=100.00%, avg=289487.65, stdev=11810.87, samples=20
   iops        : min=66595, max=76054, avg=72371.80, stdev=2952.69, samples=20
  lat (usec)   : 20=11.22%, 50=88.72%, 100=0.05%, 250=0.01%
  cpu          : usr=28.89%, sys=59.15%, ctx=260741, majf=0, minf=40
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=723381,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18320: Mon Dec 28 08:44:40 2026
  write: IOPS=5065, BW=19.8MiB/s (20.8MB/s)(198MiB/10001msec); 0 zone resets
    slat (nsec): min=490, max=178049, avg=2455.53, stdev=1571.07
    clat (usec): min=236, max=5870, avg=391.93, stdev=122.04
     lat (usec): min=237, max=5873, avg=394.39, stdev=122.03
    clat percentiles (usec):
     |  1.00th=[  260],  5.00th=[  277], 10.00th=[  293], 20.00th=[  314],
     | 30.00th=[  330], 40.00th=[  343], 50.00th=[  363], 60.00th=[  383],
     | 70.00th=[  412], 80.00th=[  482], 90.00th=[  529], 95.00th=[  562],
     | 99.00th=[  676], 99.50th=[  799], 99.90th=[ 1418], 99.95th=[ 2073],
     | 99.99th=[ 3621]
   bw (  KiB/s): min=18192, max=20904, per=100.00%, avg=20272.40, stdev=608.19, samples=20
   iops        : min= 4548, max= 5226, avg=5068.00, stdev=152.07, samples=20
  lat (usec)   : 250=0.13%, 500=83.74%, 750=15.50%, 1000=0.40%
  lat (msec)   : 2=0.16%, 4=0.05%, 10=0.01%
  cpu          : usr=3.18%, sys=7.24%, ctx=46514, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,50665,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=283MiB/s (296MB/s), 283MiB/s-283MiB/s (296MB/s-296MB/s), io=2826MiB (2963MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=19.8MiB/s (20.8MB/s), 19.8MiB/s-19.8MiB/s (20.8MB/s-20.8MB/s), io=198MiB (208MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/117046, sectors=16/2377592, merge=0/173861, ticks=0/14062, in_queue=14064, util=35.91%
```
