[&lt; back](..)

# perftest-file-4k-1-1

2026-12-30 13:19:31

refs/heads/fix/quali-quorum-write-failure

[aa1f5e3](https://github.com/rawstor/librawstor/commit/aa1f5e3bd7c6764e73b4b3ebfd50c954fc68bfaf)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2636: Wed Dec 30 13:18:55 2026
  read: IOPS=617k, BW=2410MiB/s (2527MB/s)(23.5GiB/10001msec)
    slat (nsec): min=311, max=106011, avg=388.08, stdev=358.46
    clat (nsec): min=588, max=107598, avg=1093.83, stdev=606.32
     lat (nsec): min=944, max=109634, avg=1481.91, stdev=731.59
    clat percentiles (nsec):
     |  1.00th=[  860],  5.00th=[  908], 10.00th=[  940], 20.00th=[  980],
     | 30.00th=[ 1012], 40.00th=[ 1032], 50.00th=[ 1064], 60.00th=[ 1096],
     | 70.00th=[ 1128], 80.00th=[ 1160], 90.00th=[ 1208], 95.00th=[ 1256],
     | 99.00th=[ 1384], 99.50th=[ 1480], 99.90th=[16768], 99.95th=[18560],
     | 99.99th=[19584]
   bw (  MiB/s): min= 2326, max= 2511, per=100.00%, avg=2411.25, stdev=57.91, samples=20
   iops        : min=595482, max=643000, avg=617280.30, stdev=14824.81, samples=20
  lat (nsec)   : 750=0.01%, 1000=26.14%
  lat (usec)   : 2=73.57%, 4=0.15%, 10=0.03%, 20=0.10%, 50=0.01%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=50.11%, sys=49.87%, ctx=55, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=6169125,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2641: Wed Dec 30 13:18:55 2026
  write: IOPS=5430, BW=21.2MiB/s (22.2MB/s)(212MiB/10001msec); 0 zone resets
    slat (nsec): min=574, max=32959, avg=1846.30, stdev=1570.82
    clat (usec): min=107, max=1039, avg=181.55, stdev=31.36
     lat (usec): min=108, max=1041, avg=183.39, stdev=31.60
    clat percentiles (usec):
     |  1.00th=[  145],  5.00th=[  153], 10.00th=[  157], 20.00th=[  167],
     | 30.00th=[  172], 40.00th=[  174], 50.00th=[  178], 60.00th=[  180],
     | 70.00th=[  186], 80.00th=[  192], 90.00th=[  202], 95.00th=[  212],
     | 99.00th=[  351], 99.50th=[  392], 99.90th=[  441], 99.95th=[  498],
     | 99.99th=[  734]
   bw (  KiB/s): min=21048, max=22568, per=100.00%, avg=21732.70, stdev=442.56, samples=20
   iops        : min= 5262, max= 5642, avg=5433.05, stdev=110.66, samples=20
  lat (usec)   : 250=97.60%, 500=2.36%, 750=0.04%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=5.17%, sys=2.69%, ctx=54308, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,54307,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=2410MiB/s (2527MB/s), 2410MiB/s-2410MiB/s (2527MB/s-2527MB/s), io=23.5GiB (25.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=21.2MiB/s (22.2MB/s), 21.2MiB/s-21.2MiB/s (22.2MB/s-22.2MB/s), io=212MiB (222MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/376963, sectors=0/3015704, merge=0/0, ticks=0/62733, in_queue=62733, util=27.66%, aggrios=0/120592, aggsectors=0/1800264, aggrmerge=0/104441, aggrticks=0/3765, aggrin_queue=3765, aggrutil=24.56%
  nvme0n1: ios=0/1, sectors=0/16, merge=0/1, ticks=0/1, in_queue=1, util=0.00%
  nvme1n1: ios=0/241183, sectors=0/3600512, merge=0/208881, ticks=0/7530, in_queue=7530, util=24.56%
```
