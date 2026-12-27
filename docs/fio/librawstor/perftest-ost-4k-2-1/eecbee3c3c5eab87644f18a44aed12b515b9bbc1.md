[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-27 01:00:33

refs/heads/fix/reconstruct-versions

[eecbee3](https://github.com/rawstor/librawstor/commit/eecbee3c3c5eab87644f18a44aed12b515b9bbc1)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16853: Sun Dec 27 00:48:21 2026
  read: IOPS=52.1k, BW=203MiB/s (213MB/s)(2035MiB/10001msec)
    slat (nsec): min=454, max=86847, avg=1643.32, stdev=858.87
    clat (usec): min=14, max=2044, avg=36.50, stdev=16.89
     lat (usec): min=16, max=2045, avg=38.14, stdev=16.59
    clat percentiles (usec):
     |  1.00th=[   18],  5.00th=[   18], 10.00th=[   19], 20.00th=[   19],
     | 30.00th=[   22], 40.00th=[   24], 50.00th=[   46], 60.00th=[   49],
     | 70.00th=[   50], 80.00th=[   51], 90.00th=[   53], 95.00th=[   58],
     | 99.00th=[   67], 99.50th=[   73], 99.90th=[   87], 99.95th=[  100],
     | 99.99th=[  269]
   bw (  KiB/s): min=151511, max=353008, per=100.00%, avg=208449.30, stdev=51393.67, samples=20
   iops        : min=37877, max=88252, avg=52112.25, stdev=12848.42, samples=20
  lat (usec)   : 20=26.00%, 50=47.20%, 100=26.75%, 250=0.04%, 500=0.01%
  lat (usec)   : 750=0.01%, 1000=0.01%
  lat (msec)   : 4=0.01%
  cpu          : usr=30.82%, sys=34.82%, ctx=188892, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=520896,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16857: Sun Dec 27 00:48:21 2026
  write: IOPS=7817, BW=30.5MiB/s (32.0MB/s)(305MiB/10001msec); 0 zone resets
    slat (nsec): min=786, max=37577, avg=5363.21, stdev=3563.06
    clat (usec): min=123, max=1817, avg=249.85, stdev=54.14
     lat (usec): min=128, max=1821, avg=255.22, stdev=53.88
    clat percentiles (usec):
     |  1.00th=[  176],  5.00th=[  188], 10.00th=[  198], 20.00th=[  210],
     | 30.00th=[  219], 40.00th=[  229], 50.00th=[  239], 60.00th=[  249],
     | 70.00th=[  265], 80.00th=[  285], 90.00th=[  326], 95.00th=[  355],
     | 99.00th=[  416], 99.50th=[  445], 99.90th=[  510], 99.95th=[  570],
     | 99.99th=[ 1303]
   bw (  KiB/s): min=29744, max=32176, per=100.00%, avg=31287.85, stdev=690.32, samples=20
   iops        : min= 7436, max= 8044, avg=7821.80, stdev=172.60, samples=20
  lat (usec)   : 250=61.34%, 500=38.53%, 750=0.10%, 1000=0.01%
  lat (msec)   : 2=0.02%
  cpu          : usr=10.52%, sys=8.41%, ctx=63710, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,78184,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=203MiB/s (213MB/s), 203MiB/s-203MiB/s (213MB/s-213MB/s), io=2035MiB (2134MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=30.5MiB/s (32.0MB/s), 30.5MiB/s-30.5MiB/s (32.0MB/s-32.0MB/s), io=305MiB (320MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/513416, sectors=0/4107328, merge=0/0, ticks=0/73305, in_queue=73305, util=32.18%, aggrios=0/150895, aggsectors=0/2406052, aggrmerge=0/149861, aggrticks=0/4605, aggrin_queue=4606, aggrutil=27.79%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/301790, sectors=0/4812104, merge=0/299723, ticks=0/9211, in_queue=9212, util=27.79%
```
