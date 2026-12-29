[&lt; back](..)

# perftest-file-4k-2-1

2026-12-29 17:47:26

refs/heads/mds-pg/03-dbpool-ha

[a1febe4](https://github.com/rawstor/librawstor/commit/a1febe45e5826b7d3e2dfb7b2da4ad61bd80b6d3)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2360: Tue Dec 29 17:43:23 2026
  read: IOPS=493k, BW=1925MiB/s (2019MB/s)(18.8GiB/10001msec)
    slat (nsec): min=330, max=344545, avg=402.67, stdev=815.70
    clat (usec): min=2, max=546, avg= 3.51, stdev= 2.79
     lat (usec): min=3, max=546, avg= 3.91, stdev= 2.93
    clat percentiles (usec):
     |  1.00th=[    3],  5.00th=[    4], 10.00th=[    4], 20.00th=[    4],
     | 30.00th=[    4], 40.00th=[    4], 50.00th=[    4], 60.00th=[    4],
     | 70.00th=[    4], 80.00th=[    4], 90.00th=[    4], 95.00th=[    4],
     | 99.00th=[    5], 99.50th=[   10], 99.90th=[   25], 99.95th=[   48],
     | 99.99th=[  139]
   bw (  MiB/s): min= 1673, max= 1993, per=100.00%, avg=1926.71, stdev=78.35, samples=20
   iops        : min=428408, max=510460, avg=493237.05, stdev=20058.53, samples=20
  lat (usec)   : 4=97.96%, 10=1.54%, 20=0.37%, 50=0.08%, 100=0.02%
  lat (usec)   : 250=0.02%, 500=0.01%, 750=0.01%
  cpu          : usr=40.95%, sys=59.03%, ctx=84, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4929604,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=2364: Tue Dec 29 17:43:23 2026
  write: IOPS=4408, BW=17.2MiB/s (18.1MB/s)(172MiB/10001msec); 0 zone resets
    slat (nsec): min=350, max=26971, avg=736.67, stdev=474.17
    clat (usec): min=212, max=43911, avg=453.02, stdev=1178.16
     lat (usec): min=212, max=43912, avg=453.76, stdev=1178.16
    clat percentiles (usec):
     |  1.00th=[  233],  5.00th=[  249], 10.00th=[  262], 20.00th=[  281],
     | 30.00th=[  297], 40.00th=[  314], 50.00th=[  338], 60.00th=[  363],
     | 70.00th=[  392], 80.00th=[  441], 90.00th=[  537], 95.00th=[  603],
     | 99.00th=[ 1385], 99.50th=[ 3359], 99.90th=[19268], 99.95th=[20055],
     | 99.99th=[25560]
   bw (  KiB/s): min=13258, max=20184, per=100.00%, avg=17640.60, stdev=1896.22, samples=20
   iops        : min= 3314, max= 5046, avg=4410.05, stdev=474.11, samples=20
  lat (usec)   : 250=5.62%, 500=81.29%, 750=11.19%, 1000=0.52%
  lat (msec)   : 2=0.66%, 4=0.25%, 10=0.05%, 20=0.37%, 50=0.06%
  cpu          : usr=0.89%, sys=2.93%, ctx=48752, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,44087,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1925MiB/s (2019MB/s), 1925MiB/s-1925MiB/s (2019MB/s-2019MB/s), io=18.8GiB (20.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=17.2MiB/s (18.1MB/s), 17.2MiB/s-17.2MiB/s (18.1MB/s-18.1MB/s), io=172MiB (181MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=0/104208, sectors=0/3832528, merge=0/158012, ticks=0/64199, in_queue=64233, util=46.35%
```
