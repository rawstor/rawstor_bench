[&lt; back](..)

# perftest-file-4k-1-1

2026-12-09 16:48:59

refs/heads/add/mds-membership-records

[fa4741a](https://github.com/rawstor/librawstor/commit/fa4741aca3e3204a1f4509de0dbaaf66b82beaaf)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16944: Wed Dec  9 16:47:33 2026
  read: IOPS=461k, BW=1800MiB/s (1887MB/s)(17.6GiB/10001msec)
    slat (nsec): min=180, max=184799, avg=236.23, stdev=370.41
    clat (nsec): min=1292, max=308798, avg=1783.37, stdev=1085.74
     lat (nsec): min=1513, max=309028, avg=2019.60, stdev=1166.78
    clat percentiles (nsec):
     |  1.00th=[ 1480],  5.00th=[ 1544], 10.00th=[ 1576], 20.00th=[ 1640],
     | 30.00th=[ 1688], 40.00th=[ 1720], 50.00th=[ 1736], 60.00th=[ 1768],
     | 70.00th=[ 1816], 80.00th=[ 1864], 90.00th=[ 1928], 95.00th=[ 2008],
     | 99.00th=[ 2192], 99.50th=[ 2352], 99.90th=[ 9280], 99.95th=[13248],
     | 99.99th=[40704]
   bw (  MiB/s): min= 1635, max= 1869, per=100.00%, avg=1800.86, stdev=44.59, samples=20
   iops        : min=418702, max=478625, avg=461021.05, stdev=11416.01, samples=20
  lat (usec)   : 2=94.86%, 4=4.90%, 10=0.17%, 20=0.04%, 50=0.02%
  lat (usec)   : 100=0.01%, 250=0.01%, 500=0.01%
  cpu          : usr=31.44%, sys=68.54%, ctx=73, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4607622,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16951: Wed Dec  9 16:47:33 2026
  write: IOPS=3137, BW=12.3MiB/s (12.9MB/s)(123MiB/10001msec); 0 zone resets
    slat (nsec): min=350, max=22704, avg=649.01, stdev=365.03
    clat (usec): min=216, max=21309, avg=317.72, stdev=358.65
     lat (usec): min=216, max=21310, avg=318.37, stdev=358.66
    clat percentiles (usec):
     |  1.00th=[  233],  5.00th=[  245], 10.00th=[  253], 20.00th=[  265],
     | 30.00th=[  281], 40.00th=[  293], 50.00th=[  302], 60.00th=[  310],
     | 70.00th=[  318], 80.00th=[  330], 90.00th=[  359], 95.00th=[  412],
     | 99.00th=[  603], 99.50th=[  775], 99.90th=[ 1713], 99.95th=[ 4293],
     | 99.99th=[19530]
   bw (  KiB/s): min= 7503, max=13448, per=100.00%, avg=12557.45, stdev=1299.25, samples=20
   iops        : min= 1875, max= 3362, avg=3139.25, stdev=324.93, samples=20
  lat (usec)   : 250=8.42%, 500=89.69%, 750=1.36%, 1000=0.24%
  lat (msec)   : 2=0.23%, 4=0.01%, 10=0.01%, 20=0.03%, 50=0.01%
  cpu          : usr=0.57%, sys=1.75%, ctx=31384, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,31383,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1800MiB/s (1887MB/s), 1800MiB/s-1800MiB/s (1887MB/s-1887MB/s), io=17.6GiB (18.9GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.3MiB/s (12.9MB/s), 12.3MiB/s-12.3MiB/s (12.9MB/s-12.9MB/s), io=123MiB (129MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/81196, sectors=16/1821064, merge=0/122118, ticks=2/19393, in_queue=19396, util=40.53%
```
