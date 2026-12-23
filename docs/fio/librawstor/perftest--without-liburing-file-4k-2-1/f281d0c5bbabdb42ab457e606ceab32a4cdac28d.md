[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-23 09:18:47

refs/heads/add/migrate-versions

[f281d0c](https://github.com/rawstor/librawstor/commit/f281d0c5bbabdb42ab457e606ceab32a4cdac28d)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16960: Wed Dec 23 09:18:16 2026
  read: IOPS=261k, BW=1020MiB/s (1070MB/s)(9.97GiB/10001msec)
    slat (nsec): min=1552, max=55304, avg=1684.45, stdev=458.16
    clat (nsec): min=4889, max=87974, avg=5723.97, stdev=931.14
     lat (nsec): min=6562, max=89658, avg=7408.42, stdev=1070.91
    clat percentiles (nsec):
     |  1.00th=[ 5280],  5.00th=[ 5344], 10.00th=[ 5408], 20.00th=[ 5472],
     | 30.00th=[ 5536], 40.00th=[ 5536], 50.00th=[ 5600], 60.00th=[ 5664],
     | 70.00th=[ 5728], 80.00th=[ 5792], 90.00th=[ 5920], 95.00th=[ 5984],
     | 99.00th=[ 8512], 99.50th=[14784], 99.90th=[16768], 99.95th=[21120],
     | 99.99th=[27776]
   bw (  KiB/s): min=1023080, max=1053824, per=100.00%, avg=1045550.15, stdev=7204.90, samples=20
   iops        : min=255770, max=263456, avg=261387.55, stdev=1801.41, samples=20
  lat (usec)   : 10=99.35%, 20=0.60%, 50=0.06%, 100=0.01%
  cpu          : usr=50.81%, sys=49.17%, ctx=65, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2612600,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16967: Wed Dec 23 09:18:16 2026
  write: IOPS=4753, BW=18.6MiB/s (19.5MB/s)(186MiB/10001msec); 0 zone resets
    slat (nsec): min=1753, max=53109, avg=4353.25, stdev=1681.35
    clat (usec): min=249, max=8847, avg=415.02, stdev=267.83
     lat (usec): min=253, max=8851, avg=419.37, stdev=267.85
    clat percentiles (usec):
     |  1.00th=[  285],  5.00th=[  302], 10.00th=[  314], 20.00th=[  334],
     | 30.00th=[  355], 40.00th=[  371], 50.00th=[  383], 60.00th=[  400],
     | 70.00th=[  420], 80.00th=[  441], 90.00th=[  482], 95.00th=[  545],
     | 99.00th=[  906], 99.50th=[ 2311], 99.90th=[ 4424], 99.95th=[ 5407],
     | 99.99th=[ 8717]
   bw (  KiB/s): min=17026, max=19528, per=100.00%, avg=19022.95, stdev=576.44, samples=20
   iops        : min= 4256, max= 4882, avg=4755.65, stdev=144.20, samples=20
  lat (usec)   : 250=0.01%, 500=92.40%, 750=6.07%, 1000=0.69%
  lat (msec)   : 2=0.27%, 4=0.44%, 10=0.12%
  cpu          : usr=5.65%, sys=5.20%, ctx=41840, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,47541,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1020MiB/s (1070MB/s), 1020MiB/s-1020MiB/s (1070MB/s-1070MB/s), io=9.97GiB (10.7GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=18.6MiB/s (19.5MB/s), 18.6MiB/s-18.6MiB/s (19.5MB/s-19.5MB/s), io=186MiB (195MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/113749, sectors=8/2593896, merge=0/179460, ticks=4/16028, in_queue=16032, util=33.96%
```
