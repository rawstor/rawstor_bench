[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-28 08:50:00

refs/heads/worktree-test-port-isolation

[3cb0bff](https://github.com/rawstor/librawstor/commit/3cb0bffe5280dca128fc1fea65cdf8c1d57ed883)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18357: Mon Dec 28 08:47:04 2026
  read: IOPS=24.0k, BW=93.6MiB/s (98.2MB/s)(936MiB/10001msec)
    slat (nsec): min=1912, max=171705, avg=2172.30, stdev=833.86
    clat (usec): min=30, max=549, avg=39.30, stdev= 7.66
     lat (usec): min=32, max=556, avg=41.47, stdev= 7.82
    clat percentiles (usec):
     |  1.00th=[   35],  5.00th=[   36], 10.00th=[   36], 20.00th=[   37],
     | 30.00th=[   37], 40.00th=[   38], 50.00th=[   38], 60.00th=[   40],
     | 70.00th=[   40], 80.00th=[   42], 90.00th=[   44], 95.00th=[   48],
     | 99.00th=[   58], 99.50th=[   62], 99.90th=[  141], 99.95th=[  202],
     | 99.99th=[  330]
   bw (  KiB/s): min=87631, max=100976, per=100.00%, avg=95903.95, stdev=3180.89, samples=20
   iops        : min=21907, max=25244, avg=23975.85, stdev=795.31, samples=20
  lat (usec)   : 50=96.82%, 100=3.06%, 250=0.09%, 500=0.03%, 750=0.01%
  cpu          : usr=14.92%, sys=31.94%, ctx=239657, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=239655,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18363: Mon Dec 28 08:47:04 2026
  write: IOPS=2797, BW=10.9MiB/s (11.5MB/s)(109MiB/10001msec); 0 zone resets
    slat (usec): min=2, max=156, avg= 3.42, stdev= 1.81
    clat (usec): min=253, max=20752, avg=353.58, stdev=154.48
     lat (usec): min=256, max=20756, avg=357.00, stdev=154.77
    clat percentiles (usec):
     |  1.00th=[  273],  5.00th=[  285], 10.00th=[  297], 20.00th=[  314],
     | 30.00th=[  326], 40.00th=[  334], 50.00th=[  343], 60.00th=[  355],
     | 70.00th=[  363], 80.00th=[  375], 90.00th=[  396], 95.00th=[  420],
     | 99.00th=[  676], 99.50th=[  857], 99.90th=[ 1729], 99.95th=[ 1958],
     | 99.99th=[ 3097]
   bw (  KiB/s): min= 9571, max=12120, per=100.00%, avg=11195.90, stdev=542.64, samples=20
   iops        : min= 2392, max= 3030, avg=2798.85, stdev=135.74, samples=20
  lat (usec)   : 500=97.72%, 750=1.51%, 1000=0.44%
  lat (msec)   : 2=0.29%, 4=0.03%, 10=0.01%, 50=0.01%
  cpu          : usr=2.23%, sys=4.30%, ctx=27983, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,27981,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=93.6MiB/s (98.2MB/s), 93.6MiB/s-93.6MiB/s (98.2MB/s-98.2MB/s), io=936MiB (982MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.9MiB/s (11.5MB/s), 10.9MiB/s-10.9MiB/s (11.5MB/s-11.5MB/s), io=109MiB (115MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/71932, sectors=8/1481080, merge=0/108726, ticks=1/9248, in_queue=9249, util=33.32%
```
