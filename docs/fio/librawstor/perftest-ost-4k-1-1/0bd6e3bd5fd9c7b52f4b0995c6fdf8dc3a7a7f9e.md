[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-27 18:41:48

refs/heads/add/rawrdma-plugin

[0bd6e3b](https://github.com/rawstor/librawstor/commit/0bd6e3bd5fd9c7b52f4b0995c6fdf8dc3a7a7f9e)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18180: Sun Dec 27 18:40:37 2026
  read: IOPS=18.4k, BW=71.9MiB/s (75.4MB/s)(719MiB/10001msec)
    slat (nsec): min=2660, max=74231, avg=3516.46, stdev=1118.92
    clat (usec): min=29, max=879, avg=50.37, stdev=10.16
     lat (usec): min=32, max=883, avg=53.88, stdev=10.46
    clat percentiles (usec):
     |  1.00th=[   40],  5.00th=[   42], 10.00th=[   44], 20.00th=[   45],
     | 30.00th=[   46], 40.00th=[   47], 50.00th=[   48], 60.00th=[   49],
     | 70.00th=[   51], 80.00th=[   56], 90.00th=[   62], 95.00th=[   68],
     | 99.00th=[   82], 99.50th=[   89], 99.90th=[  119], 99.95th=[  145],
     | 99.99th=[  351]
   bw (  KiB/s): min=69643, max=77744, per=100.00%, avg=73666.70, stdev=2535.50, samples=20
   iops        : min=17410, max=19436, avg=18416.55, stdev=633.90, samples=20
  lat (usec)   : 50=64.92%, 100=34.87%, 250=0.20%, 500=0.02%, 750=0.01%
  lat (usec)   : 1000=0.01%
  cpu          : usr=26.88%, sys=19.13%, ctx=184090, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=184079,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18188: Sun Dec 27 18:40:37 2026
  write: IOPS=1919, BW=7680KiB/s (7864kB/s)(75.0MiB/10001msec); 0 zone resets
    slat (nsec): min=3908, max=40464, avg=5750.12, stdev=2350.68
    clat (usec): min=348, max=2864, avg=514.43, stdev=84.39
     lat (usec): min=353, max=2870, avg=520.19, stdev=84.76
    clat percentiles (usec):
     |  1.00th=[  388],  5.00th=[  416], 10.00th=[  433], 20.00th=[  457],
     | 30.00th=[  474], 40.00th=[  490], 50.00th=[  502], 60.00th=[  519],
     | 70.00th=[  537], 80.00th=[  562], 90.00th=[  594], 95.00th=[  635],
     | 99.00th=[  832], 99.50th=[  898], 99.90th=[ 1123], 99.95th=[ 1221],
     | 99.99th=[ 2606]
   bw (  KiB/s): min= 6992, max= 8064, per=100.00%, avg=7683.00, stdev=318.15, samples=20
   iops        : min= 1748, max= 2016, avg=1920.60, stdev=79.47, samples=20
  lat (usec)   : 500=47.98%, 750=50.01%, 1000=1.83%
  lat (msec)   : 2=0.17%, 4=0.01%
  cpu          : usr=3.71%, sys=2.78%, ctx=19203, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,19201,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=71.9MiB/s (75.4MB/s), 71.9MiB/s-71.9MiB/s (75.4MB/s-75.4MB/s), io=719MiB (754MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=7680KiB/s (7864kB/s), 7680KiB/s-7680KiB/s (7864kB/s-7864kB/s), io=75.0MiB (78.6MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/49421, sectors=8/1040360, merge=0/74761, ticks=1/9500, in_queue=9502, util=34.23%
```
