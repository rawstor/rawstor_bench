[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-27 18:41:48

refs/heads/add/rawrdma-plugin

[0bd6e3b](https://github.com/rawstor/librawstor/commit/0bd6e3bd5fd9c7b52f4b0995c6fdf8dc3a7a7f9e)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18300: Sun Dec 27 18:40:25 2026
  read: IOPS=45.3k, BW=177MiB/s (186MB/s)(1772MiB/10001msec)
    slat (nsec): min=452, max=82149, avg=1548.71, stdev=876.20
    clat (usec): min=15, max=3466, avg=42.32, stdev=17.91
     lat (usec): min=16, max=3468, avg=43.87, stdev=17.67
    clat percentiles (usec):
     |  1.00th=[   18],  5.00th=[   18], 10.00th=[   19], 20.00th=[   22],
     | 30.00th=[   30], 40.00th=[   49], 50.00th=[   50], 60.00th=[   51],
     | 70.00th=[   51], 80.00th=[   52], 90.00th=[   56], 95.00th=[   61],
     | 99.00th=[   70], 99.50th=[   76], 99.90th=[   91], 99.95th=[  112],
     | 99.99th=[  265]
   bw (  KiB/s): min=151480, max=223664, per=100.00%, avg=181498.10, stdev=20985.46, samples=20
   iops        : min=37870, max=55916, avg=45374.45, stdev=5246.42, samples=20
  lat (usec)   : 20=16.73%, 50=34.56%, 100=48.64%, 250=0.06%, 500=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=25.43%, sys=34.75%, ctx=189476, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=453528,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18311: Sun Dec 27 18:40:25 2026
  write: IOPS=7390, BW=28.9MiB/s (30.3MB/s)(289MiB/10001msec); 0 zone resets
    slat (nsec): min=776, max=46354, avg=5701.41, stdev=3827.70
    clat (usec): min=131, max=1697, avg=264.21, stdev=60.13
     lat (usec): min=134, max=1700, avg=269.91, stdev=59.82
    clat percentiles (usec):
     |  1.00th=[  182],  5.00th=[  196], 10.00th=[  206], 20.00th=[  219],
     | 30.00th=[  229], 40.00th=[  239], 50.00th=[  249], 60.00th=[  265],
     | 70.00th=[  281], 80.00th=[  306], 90.00th=[  347], 95.00th=[  375],
     | 99.00th=[  449], 99.50th=[  494], 99.90th=[  619], 99.95th=[  668],
     | 99.99th=[ 1188]
   bw (  KiB/s): min=28416, max=30616, per=100.00%, avg=29580.25, stdev=690.18, samples=20
   iops        : min= 7104, max= 7654, avg=7395.00, stdev=172.55, samples=20
  lat (usec)   : 250=50.63%, 500=48.91%, 750=0.44%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=11.14%, sys=8.52%, ctx=65653, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,73916,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=177MiB/s (186MB/s), 177MiB/s-177MiB/s (186MB/s-186MB/s), io=1772MiB (1858MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=28.9MiB/s (30.3MB/s), 28.9MiB/s-28.9MiB/s (30.3MB/s-30.3MB/s), io=289MiB (303MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=108/463187, sectors=864/3705496, merge=0/0, ticks=33/22627, in_queue=22660, util=32.29%, aggrios=15/149802, aggsectors=432/2211628, aggrmerge=39/126651, aggrticks=7/4463, aggrin_queue=4471, aggrutil=27.32%
  nvme0n1: ios=30/0, sectors=864/0, merge=78/0, ticks=15/0, in_queue=16, util=0.06%
  nvme1n1: ios=0/299605, sectors=0/4423256, merge=0/253302, ticks=0/8926, in_queue=8926, util=27.32%
```
