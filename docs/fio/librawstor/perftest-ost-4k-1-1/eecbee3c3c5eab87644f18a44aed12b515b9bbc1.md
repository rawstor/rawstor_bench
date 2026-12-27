[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-27 01:00:33

refs/heads/fix/reconstruct-versions

[eecbee3](https://github.com/rawstor/librawstor/commit/eecbee3c3c5eab87644f18a44aed12b515b9bbc1)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16703: Sun Dec 27 00:42:52 2026
  read: IOPS=20.4k, BW=79.6MiB/s (83.5MB/s)(796MiB/10001msec)
    slat (nsec): min=1903, max=25779, avg=2854.79, stdev=1100.17
    clat (usec): min=35, max=627, avg=45.67, stdev= 8.71
     lat (usec): min=37, max=631, avg=48.52, stdev= 9.42
    clat percentiles (usec):
     |  1.00th=[   37],  5.00th=[   38], 10.00th=[   38], 20.00th=[   39],
     | 30.00th=[   40], 40.00th=[   40], 50.00th=[   42], 60.00th=[   49],
     | 70.00th=[   51], 80.00th=[   53], 90.00th=[   57], 95.00th=[   61],
     | 99.00th=[   73], 99.50th=[   77], 99.90th=[   85], 99.95th=[   90],
     | 99.99th=[  101]
   bw (  KiB/s): min=70984, max=95336, per=100.00%, avg=81544.15, stdev=5479.57, samples=20
   iops        : min=17746, max=23834, avg=20386.00, stdev=1369.92, samples=20
  lat (usec)   : 50=64.03%, 100=35.96%, 250=0.01%, 500=0.01%, 750=0.01%
  cpu          : usr=20.03%, sys=30.53%, ctx=203794, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=203781,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16709: Sun Dec 27 00:42:52 2026
  write: IOPS=2964, BW=11.6MiB/s (12.1MB/s)(116MiB/10001msec); 0 zone resets
    slat (nsec): min=3365, max=59829, avg=5713.23, stdev=1534.42
    clat (usec): min=235, max=27446, avg=330.45, stdev=331.33
     lat (usec): min=240, max=27452, avg=336.16, stdev=331.34
    clat percentiles (usec):
     |  1.00th=[  251],  5.00th=[  260], 10.00th=[  265], 20.00th=[  277],
     | 30.00th=[  293], 40.00th=[  310], 50.00th=[  322], 60.00th=[  330],
     | 70.00th=[  338], 80.00th=[  347], 90.00th=[  363], 95.00th=[  383],
     | 99.00th=[  519], 99.50th=[  668], 99.90th=[ 4178], 99.95th=[ 5538],
     | 99.99th=[21890]
   bw (  KiB/s): min=10240, max=12448, per=100.00%, avg=11863.15, stdev=543.52, samples=20
   iops        : min= 2560, max= 3112, avg=2965.75, stdev=135.87, samples=20
  lat (usec)   : 250=0.97%, 500=97.92%, 750=0.72%, 1000=0.11%
  lat (msec)   : 2=0.11%, 4=0.05%, 10=0.08%, 20=0.01%, 50=0.01%
  cpu          : usr=4.66%, sys=5.66%, ctx=29652, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,29647,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=79.6MiB/s (83.5MB/s), 79.6MiB/s-79.6MiB/s (83.5MB/s-83.5MB/s), io=796MiB (835MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.6MiB/s (12.1MB/s), 11.6MiB/s-11.6MiB/s (12.1MB/s-12.1MB/s), io=116MiB (121MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/75573, sectors=8/1748768, merge=0/113780, ticks=10/32329, in_queue=32341, util=31.93%
```
