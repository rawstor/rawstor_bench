[&lt; back](..)

# perftest-file-4k-2-1

2026-12-23 12:19:43

refs/heads/fix/resync-across-close

[c7ef82f](https://github.com/rawstor/librawstor/commit/c7ef82ff4fa6ffc79df76c4cb1ce86c6c742f8ce)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17173: Wed Dec 23 12:14:17 2026
  read: IOPS=419k, BW=1635MiB/s (1715MB/s)(16.0GiB/10001msec)
    slat (nsec): min=350, max=204487, avg=449.99, stdev=262.51
    clat (nsec): min=3265, max=208292, avg=4140.64, stdev=834.23
     lat (nsec): min=3735, max=208944, avg=4590.62, stdev=880.10
    clat percentiles (nsec):
     |  1.00th=[ 3760],  5.00th=[ 3824], 10.00th=[ 3888], 20.00th=[ 3920],
     | 30.00th=[ 3984], 40.00th=[ 4016], 50.00th=[ 4080], 60.00th=[ 4128],
     | 70.00th=[ 4128], 80.00th=[ 4256], 90.00th=[ 4320], 95.00th=[ 4448],
     | 99.00th=[ 5472], 99.50th=[ 6432], 99.90th=[13376], 99.95th=[16064],
     | 99.99th=[30336]
   bw (  MiB/s): min= 1555, max= 1651, per=100.00%, avg=1636.41, stdev=20.85, samples=20
   iops        : min=398098, max=422908, avg=418921.00, stdev=5337.89, samples=20
  lat (usec)   : 4=34.67%, 10=64.90%, 20=0.41%, 50=0.02%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=39.22%, sys=60.76%, ctx=61, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4187118,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17183: Wed Dec 23 12:14:17 2026
  write: IOPS=1423, BW=5693KiB/s (5830kB/s)(55.6MiB/10001msec); 0 zone resets
    slat (nsec): min=471, max=18377, avg=1557.89, stdev=985.92
    clat (usec): min=192, max=310819, avg=1410.47, stdev=9288.34
     lat (usec): min=193, max=310820, avg=1412.03, stdev=9288.37
    clat percentiles (usec):
     |  1.00th=[   219],  5.00th=[   243], 10.00th=[   262], 20.00th=[   285],
     | 30.00th=[   302], 40.00th=[   326], 50.00th=[   351], 60.00th=[   375],
     | 70.00th=[   412], 80.00th=[   486], 90.00th=[   644], 95.00th=[  1270],
     | 99.00th=[ 33817], 99.50th=[ 80217], 99.90th=[132645], 99.95th=[154141],
     | 99.99th=[217056]
   bw (  KiB/s): min= 1488, max=11680, per=100.00%, avg=5694.70, stdev=3266.07, samples=20
   iops        : min=  372, max= 2920, avg=1423.60, stdev=816.51, samples=20
  lat (usec)   : 250=6.85%, 500=74.42%, 750=10.89%, 1000=1.78%
  lat (msec)   : 2=2.80%, 4=0.93%, 10=0.71%, 20=0.44%, 50=0.42%
  lat (msec)   : 100=0.51%, 250=0.26%, 500=0.01%
  cpu          : usr=0.78%, sys=1.02%, ctx=14777, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,14233,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1635MiB/s (1715MB/s), 1635MiB/s-1635MiB/s (1715MB/s-1715MB/s), io=16.0GiB (17.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=5693KiB/s (5830kB/s), 5693KiB/s-5693KiB/s (5830kB/s-5830kB/s), io=55.6MiB (58.3MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=32/39116, sectors=496/999928, merge=30/57691, ticks=152/30870, in_queue=31023, util=48.77%
```
