[&lt; back](..)

# perftest-file-4k-2-1

2026-12-09 17:42:22

refs/heads/add/raw-logstore

[eb9c6df](https://github.com/rawstor/librawstor/commit/eb9c6dfcbd1742acc969abe22714dbeb036ebd36)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17515: Wed Dec  9 17:41:56 2026
  read: IOPS=420k, BW=1641MiB/s (1721MB/s)(16.0GiB/10001msec)
    slat (nsec): min=280, max=45936, avg=336.62, stdev=210.42
    clat (nsec): min=3336, max=113121, avg=4194.41, stdev=808.13
     lat (nsec): min=3667, max=113422, avg=4531.04, stdev=845.55
    clat percentiles (nsec):
     |  1.00th=[ 3728],  5.00th=[ 3824], 10.00th=[ 3888], 20.00th=[ 3952],
     | 30.00th=[ 4016], 40.00th=[ 4080], 50.00th=[ 4128], 60.00th=[ 4128],
     | 70.00th=[ 4192], 80.00th=[ 4320], 90.00th=[ 4384], 95.00th=[ 4512],
     | 99.00th=[ 6176], 99.50th=[ 7712], 99.90th=[14528], 99.95th=[19584],
     | 99.99th=[24192]
   bw (  MiB/s): min= 1601, max= 1693, per=100.00%, avg=1642.41, stdev=27.11, samples=20
   iops        : min=410102, max=433610, avg=420457.00, stdev=6940.97, samples=20
  lat (usec)   : 4=27.29%, 10=72.28%, 20=0.39%, 50=0.04%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=38.40%, sys=61.58%, ctx=69, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4202232,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17524: Wed Dec  9 17:41:56 2026
  write: IOPS=4504, BW=17.6MiB/s (18.4MB/s)(176MiB/10001msec); 0 zone resets
    slat (nsec): min=561, max=38131, avg=2393.00, stdev=1228.15
    clat (usec): min=237, max=8918, avg=440.22, stdev=254.63
     lat (usec): min=238, max=8920, avg=442.61, stdev=254.57
    clat percentiles (usec):
     |  1.00th=[  273],  5.00th=[  293], 10.00th=[  306], 20.00th=[  330],
     | 30.00th=[  351], 40.00th=[  371], 50.00th=[  396], 60.00th=[  420],
     | 70.00th=[  453], 80.00th=[  510], 90.00th=[  611], 95.00th=[  685],
     | 99.00th=[  955], 99.50th=[ 1500], 99.90th=[ 4178], 99.95th=[ 5735],
     | 99.99th=[ 8029]
   bw (  KiB/s): min=15382, max=18704, per=100.00%, avg=18024.90, stdev=820.38, samples=20
   iops        : min= 3845, max= 4676, avg=4506.15, stdev=205.18, samples=20
  lat (usec)   : 250=0.01%, 500=78.81%, 750=18.18%, 1000=2.12%
  lat (msec)   : 2=0.54%, 4=0.23%, 10=0.11%
  cpu          : usr=3.53%, sys=4.74%, ctx=47289, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,45045,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1641MiB/s (1721MB/s), 1641MiB/s-1641MiB/s (1721MB/s-1721MB/s), io=16.0GiB (17.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=17.6MiB/s (18.4MB/s), 17.6MiB/s-17.6MiB/s (18.4MB/s-18.4MB/s), io=176MiB (185MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=2/107955, sectors=16/2462024, merge=0/172904, ticks=4/14892, in_queue=14897, util=34.74%
```
