[&lt; back](..)

# perftest-file-4k-2-1

2026-12-27 01:00:33

refs/heads/fix/reconstruct-versions

[eecbee3](https://github.com/rawstor/librawstor/commit/eecbee3c3c5eab87644f18a44aed12b515b9bbc1)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16821: Sun Dec 27 00:42:48 2026
  read: IOPS=412k, BW=1610MiB/s (1688MB/s)(15.7GiB/10001msec)
    slat (nsec): min=341, max=47350, avg=441.06, stdev=218.37
    clat (nsec): min=3275, max=116602, avg=4219.29, stdev=702.46
     lat (nsec): min=3706, max=117023, avg=4660.35, stdev=742.01
    clat percentiles (nsec):
     |  1.00th=[ 3760],  5.00th=[ 3888], 10.00th=[ 3952], 20.00th=[ 4016],
     | 30.00th=[ 4080], 40.00th=[ 4128], 50.00th=[ 4192], 60.00th=[ 4192],
     | 70.00th=[ 4256], 80.00th=[ 4320], 90.00th=[ 4448], 95.00th=[ 4512],
     | 99.00th=[ 5216], 99.50th=[ 7136], 99.90th=[13888], 99.95th=[16320],
     | 99.99th=[20864]
   bw (  MiB/s): min= 1586, max= 1634, per=100.00%, avg=1611.27, stdev=13.23, samples=20
   iops        : min=406168, max=418352, avg=412484.20, stdev=3385.36, samples=20
  lat (usec)   : 4=17.88%, 10=81.67%, 20=0.44%, 50=0.01%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=38.26%, sys=61.72%, ctx=60, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4122650,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16825: Sun Dec 27 00:42:48 2026
  write: IOPS=5335, BW=20.8MiB/s (21.9MB/s)(208MiB/10001msec); 0 zone resets
    slat (nsec): min=460, max=17706, avg=1438.08, stdev=817.29
    clat (usec): min=201, max=40859, avg=372.67, stdev=659.83
     lat (usec): min=202, max=40860, avg=374.11, stdev=659.81
    clat percentiles (usec):
     |  1.00th=[  223],  5.00th=[  235], 10.00th=[  243], 20.00th=[  265],
     | 30.00th=[  281], 40.00th=[  297], 50.00th=[  310], 60.00th=[  330],
     | 70.00th=[  359], 80.00th=[  404], 90.00th=[  490], 95.00th=[  553],
     | 99.00th=[  873], 99.50th=[ 1827], 99.90th=[ 9372], 99.95th=[15533],
     | 99.99th=[29754]
   bw (  KiB/s): min=16896, max=23334, per=100.00%, avg=21351.20, stdev=1974.26, samples=20
   iops        : min= 4224, max= 5833, avg=5337.70, stdev=493.54, samples=20
  lat (usec)   : 250=13.64%, 500=77.35%, 750=7.75%, 1000=0.41%
  lat (msec)   : 2=0.41%, 4=0.23%, 10=0.11%, 20=0.07%, 50=0.03%
  cpu          : usr=2.45%, sys=3.91%, ctx=56321, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,53357,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1610MiB/s (1688MB/s), 1610MiB/s-1610MiB/s (1688MB/s-1688MB/s), io=15.7GiB (16.9GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=20.8MiB/s (21.9MB/s), 20.8MiB/s-20.8MiB/s (21.9MB/s-21.9MB/s), io=208MiB (219MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/123479, sectors=8/2795064, merge=0/195703, ticks=1/37102, in_queue=37122, util=38.95%
```
