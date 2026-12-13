[&lt; back](..)

# perftest-file-4k-2-1

2026-12-13 22:57:02

refs/heads/add/mds-resize-operation

[8c6b611](https://github.com/rawstor/librawstor/commit/8c6b611dc52148b21dabd8e1fb7feefee2af575f)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16956: Sun Dec 13 22:54:59 2026
  read: IOPS=444k, BW=1734MiB/s (1818MB/s)(16.9GiB/10001msec)
    slat (nsec): min=270, max=160984, avg=370.87, stdev=313.86
    clat (usec): min=3, max=165, avg= 3.95, stdev= 1.02
     lat (usec): min=3, max=165, avg= 4.32, stdev= 1.08
    clat percentiles (nsec):
     |  1.00th=[ 3568],  5.00th=[ 3632], 10.00th=[ 3664], 20.00th=[ 3728],
     | 30.00th=[ 3792], 40.00th=[ 3824], 50.00th=[ 3856], 60.00th=[ 3920],
     | 70.00th=[ 3952], 80.00th=[ 4016], 90.00th=[ 4128], 95.00th=[ 4256],
     | 99.00th=[ 5280], 99.50th=[ 6816], 99.90th=[13632], 99.95th=[16768],
     | 99.99th=[42240]
   bw (  MiB/s): min= 1605, max= 1761, per=100.00%, avg=1734.88, stdev=35.30, samples=20
   iops        : min=411016, max=450870, avg=444128.30, stdev=9035.88, samples=20
  lat (usec)   : 4=75.98%, 10=23.60%, 20=0.39%, 50=0.02%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=36.58%, sys=63.40%, ctx=83, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4439060,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16960: Sun Dec 13 22:54:59 2026
  write: IOPS=4402, BW=17.2MiB/s (18.0MB/s)(173MiB/10065msec); 0 zone resets
    slat (nsec): min=390, max=20762, avg=1414.35, stdev=780.47
    clat (usec): min=189, max=101738, avg=452.01, stdev=1778.39
     lat (usec): min=191, max=101740, avg=453.42, stdev=1778.42
    clat percentiles (usec):
     |  1.00th=[  208],  5.00th=[  223], 10.00th=[  233], 20.00th=[  258],
     | 30.00th=[  273], 40.00th=[  285], 50.00th=[  302], 60.00th=[  326],
     | 70.00th=[  359], 80.00th=[  412], 90.00th=[  506], 95.00th=[  611],
     | 99.00th=[ 1811], 99.50th=[ 6587], 99.90th=[19530], 99.95th=[48497],
     | 99.99th=[79168]
   bw (  KiB/s): min= 8136, max=21720, per=100.00%, avg=17732.05, stdev=3601.79, samples=20
   iops        : min= 2034, max= 5430, avg=4432.95, stdev=900.47, samples=20
  lat (usec)   : 250=16.98%, 500=72.37%, 750=7.32%, 1000=0.76%
  lat (msec)   : 2=1.63%, 4=0.25%, 10=0.40%, 20=0.18%, 50=0.06%
  lat (msec)   : 100=0.03%, 250=0.01%
  cpu          : usr=2.13%, sys=3.14%, ctx=46585, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,44316,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1734MiB/s (1818MB/s), 1734MiB/s-1734MiB/s (1818MB/s-1818MB/s), io=16.9GiB (18.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=17.2MiB/s (18.0MB/s), 17.2MiB/s-17.2MiB/s (18.0MB/s-18.0MB/s), io=173MiB (182MB), run=10065-10065msec

Disk stats (read/write):
  nvme0n1: ios=2/104418, sectors=16/2366672, merge=0/166006, ticks=1/29188, in_queue=29190, util=40.69%
```
