[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-30 13:19:31

refs/heads/fix/quali-quorum-write-failure

[aa1f5e3](https://github.com/rawstor/librawstor/commit/aa1f5e3bd7c6764e73b4b3ebfd50c954fc68bfaf)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2553: Wed Dec 30 13:19:03 2026
  read: IOPS=46.8k, BW=183MiB/s (192MB/s)(1830MiB/10001msec)
    slat (nsec): min=451, max=66557, avg=1667.88, stdev=927.46
    clat (usec): min=15, max=6821, avg=40.78, stdev=22.02
     lat (usec): min=16, max=6834, avg=42.44, stdev=21.80
    clat percentiles (usec):
     |  1.00th=[   18],  5.00th=[   19], 10.00th=[   19], 20.00th=[   20],
     | 30.00th=[   24], 40.00th=[   45], 50.00th=[   51], 60.00th=[   51],
     | 70.00th=[   52], 80.00th=[   53], 90.00th=[   56], 95.00th=[   61],
     | 99.00th=[   71], 99.50th=[   77], 99.90th=[   94], 99.95th=[  128],
     | 99.99th=[  273]
   bw (  KiB/s): min=152384, max=220536, per=100.00%, avg=187445.45, stdev=23678.18, samples=20
   iops        : min=38096, max=55132, avg=46861.20, stdev=5919.32, samples=20
  lat (usec)   : 20=20.37%, 50=26.90%, 100=52.64%, 250=0.07%, 500=0.01%
  lat (usec)   : 750=0.01%
  lat (msec)   : 2=0.01%, 10=0.01%
  cpu          : usr=27.68%, sys=34.98%, ctx=182340, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=468351,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=2558: Wed Dec 30 13:19:03 2026
  write: IOPS=7353, BW=28.7MiB/s (30.1MB/s)(287MiB/10001msec); 0 zone resets
    slat (nsec): min=794, max=40205, avg=5721.64, stdev=3719.54
    clat (usec): min=150, max=6341, avg=265.52, stdev=74.79
     lat (usec): min=153, max=6346, avg=271.24, stdev=74.61
    clat percentiles (usec):
     |  1.00th=[  186],  5.00th=[  200], 10.00th=[  208], 20.00th=[  221],
     | 30.00th=[  231], 40.00th=[  241], 50.00th=[  251], 60.00th=[  262],
     | 70.00th=[  277], 80.00th=[  302], 90.00th=[  347], 95.00th=[  379],
     | 99.00th=[  457], 99.50th=[  506], 99.90th=[  717], 99.95th=[  824],
     | 99.99th=[ 2933]
   bw (  KiB/s): min=27600, max=30880, per=100.00%, avg=29430.55, stdev=679.26, samples=20
   iops        : min= 6900, max= 7720, avg=7357.50, stdev=169.89, samples=20
  lat (usec)   : 250=49.67%, 500=49.80%, 750=0.44%, 1000=0.05%
  lat (msec)   : 2=0.01%, 4=0.01%, 10=0.01%
  cpu          : usr=11.53%, sys=7.82%, ctx=60559, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,73541,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=183MiB/s (192MB/s), 183MiB/s-183MiB/s (192MB/s-192MB/s), io=1830MiB (1918MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=28.7MiB/s (30.1MB/s), 28.7MiB/s-28.7MiB/s (30.1MB/s-30.1MB/s), io=287MiB (301MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/456534, sectors=0/3652272, merge=0/0, ticks=0/71227, in_queue=71227, util=32.08%, aggrios=0/142260, aggsectors=0/2159972, aggrmerge=0/127736, aggrticks=0/4630, aggrin_queue=4629, aggrutil=27.58%
  nvme0n1: ios=0/1, sectors=0/16, merge=0/1, ticks=0/1, in_queue=0, util=0.00%
  nvme1n1: ios=0/284520, sectors=0/4319928, merge=0/255471, ticks=0/9259, in_queue=9259, util=27.58%
```
