[&lt; back](..)

# perftest-file-4k-1-1

2026-12-27 01:00:33

refs/heads/fix/reconstruct-versions

[eecbee3](https://github.com/rawstor/librawstor/commit/eecbee3c3c5eab87644f18a44aed12b515b9bbc1)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16840: Sun Dec 27 00:49:31 2026
  read: IOPS=372k, BW=1452MiB/s (1523MB/s)(14.2GiB/10001msec)
    slat (nsec): min=380, max=52709, avg=467.69, stdev=250.32
    clat (nsec): min=1622, max=56835, avg=2040.65, stdev=530.47
     lat (nsec): min=2053, max=57296, avg=2508.34, stdev=589.90
    clat percentiles (nsec):
     |  1.00th=[ 1800],  5.00th=[ 1848], 10.00th=[ 1880], 20.00th=[ 1912],
     | 30.00th=[ 1944], 40.00th=[ 1976], 50.00th=[ 2008], 60.00th=[ 2040],
     | 70.00th=[ 2064], 80.00th=[ 2096], 90.00th=[ 2160], 95.00th=[ 2224],
     | 99.00th=[ 2480], 99.50th=[ 2672], 99.90th=[10816], 99.95th=[11968],
     | 99.99th=[19584]
   bw (  MiB/s): min= 1406, max= 1479, per=100.00%, avg=1453.04, stdev=18.88, samples=20
   iops        : min=360124, max=378832, avg=371977.90, stdev=4834.82, samples=20
  lat (usec)   : 2=48.73%, 4=51.01%, 10=0.04%, 20=0.21%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=39.38%, sys=60.61%, ctx=70, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3717916,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16846: Sun Dec 27 00:49:31 2026
  write: IOPS=2961, BW=11.6MiB/s (12.1MB/s)(116MiB/10001msec); 0 zone resets
    slat (nsec): min=441, max=509553, avg=702.52, stdev=2992.73
    clat (usec): min=245, max=14213, avg=336.71, stdev=110.93
     lat (usec): min=245, max=14214, avg=337.41, stdev=110.99
    clat percentiles (usec):
     |  1.00th=[  260],  5.00th=[  269], 10.00th=[  277], 20.00th=[  297],
     | 30.00th=[  310], 40.00th=[  322], 50.00th=[  330], 60.00th=[  338],
     | 70.00th=[  351], 80.00th=[  363], 90.00th=[  388], 95.00th=[  412],
     | 99.00th=[  519], 99.50th=[  603], 99.90th=[ 1237], 99.95th=[ 1598],
     | 99.99th=[ 3130]
   bw (  KiB/s): min=11080, max=12568, per=100.00%, avg=11850.35, stdev=410.71, samples=20
   iops        : min= 2770, max= 3142, avg=2962.50, stdev=102.66, samples=20
  lat (usec)   : 250=0.11%, 500=98.69%, 750=0.93%, 1000=0.08%
  lat (msec)   : 2=0.15%, 4=0.04%, 20=0.01%
  cpu          : usr=0.88%, sys=1.75%, ctx=29614, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,29614,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1452MiB/s (1523MB/s), 1452MiB/s-1452MiB/s (1523MB/s-1523MB/s), io=14.2GiB (15.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.6MiB/s (12.1MB/s), 11.6MiB/s-11.6MiB/s (12.1MB/s-12.1MB/s), io=116MiB (121MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/76756, sectors=16/1768760, merge=0/115406, ticks=2/29164, in_queue=29168, util=39.32%
```
