[&lt; back](..)

# perftest-file-4k-2-1

2026-12-22 20:49:01

refs/heads/main

[fc0b0f7](https://github.com/rawstor/librawstor/commit/fc0b0f722bdbff04d59630ff973e5ea265daacab)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16695: Tue Dec 22 20:47:25 2026
  read: IOPS=496k, BW=1938MiB/s (2032MB/s)(18.9GiB/10001msec)
    slat (nsec): min=280, max=177344, avg=356.33, stdev=381.13
    clat (usec): min=2, max=577, avg= 3.53, stdev= 1.94
     lat (usec): min=2, max=578, avg= 3.89, stdev= 2.00
    clat percentiles (nsec):
     |  1.00th=[ 2992],  5.00th=[ 3120], 10.00th=[ 3184], 20.00th=[ 3280],
     | 30.00th=[ 3344], 40.00th=[ 3376], 50.00th=[ 3440], 60.00th=[ 3472],
     | 70.00th=[ 3536], 80.00th=[ 3600], 90.00th=[ 3696], 95.00th=[ 3792],
     | 99.00th=[ 4448], 99.50th=[10176], 99.90th=[21888], 99.95th=[44288],
     | 99.99th=[91648]
   bw (  MiB/s): min= 1818, max= 2006, per=100.00%, avg=1939.21, stdev=56.56, samples=20
   iops        : min=465623, max=513610, avg=496437.05, stdev=14480.18, samples=20
  lat (usec)   : 4=98.17%, 10=1.33%, 20=0.39%, 50=0.07%, 100=0.03%
  lat (usec)   : 250=0.01%, 500=0.01%, 750=0.01%
  cpu          : usr=36.81%, sys=63.17%, ctx=59, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4961169,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16699: Tue Dec 22 20:47:25 2026
  write: IOPS=5374, BW=21.0MiB/s (22.0MB/s)(210MiB/10001msec); 0 zone resets
    slat (nsec): min=340, max=111956, avg=747.54, stdev=857.45
    clat (usec): min=215, max=9690, avg=371.03, stdev=148.68
     lat (usec): min=215, max=9691, avg=371.77, stdev=148.70
    clat percentiles (usec):
     |  1.00th=[  237],  5.00th=[  253], 10.00th=[  265], 20.00th=[  285],
     | 30.00th=[  302], 40.00th=[  314], 50.00th=[  334], 60.00th=[  359],
     | 70.00th=[  392], 80.00th=[  437], 90.00th=[  529], 95.00th=[  594],
     | 99.00th=[  750], 99.50th=[  971], 99.90th=[ 1680], 99.95th=[ 2040],
     | 99.99th=[ 4228]
   bw (  KiB/s): min=19208, max=22488, per=100.00%, avg=21506.85, stdev=1000.92, samples=20
   iops        : min= 4802, max= 5622, avg=5376.60, stdev=250.27, samples=20
  lat (usec)   : 250=4.17%, 500=83.26%, 750=11.58%, 1000=0.52%
  lat (msec)   : 2=0.41%, 4=0.04%, 10=0.01%
  cpu          : usr=1.45%, sys=3.31%, ctx=59875, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,53746,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1938MiB/s (2032MB/s), 1938MiB/s-1938MiB/s (2032MB/s-2032MB/s), io=18.9GiB (20.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=21.0MiB/s (22.0MB/s), 21.0MiB/s-21.0MiB/s (22.0MB/s-22.0MB/s), io=210MiB (220MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/124366, sectors=8/2808808, merge=0/197916, ticks=1/31357, in_queue=31358, util=39.65%
```
