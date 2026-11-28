[&lt; back](..)

# perftest-ost-4k-2-1

2026-11-28 15:17:39

refs/heads/ref/mds-database

[c42dca2](https://github.com/rawstor/librawstor/commit/c42dca22311ccdacf33ffbb8cdd12f5e770efb61)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17455: Sat Nov 28 15:17:12 2026
  read: IOPS=26.0k, BW=101MiB/s (106MB/s)(1015MiB/10001msec)
    slat (nsec): min=531, max=85300, avg=3780.81, stdev=1643.63
    clat (usec): min=32, max=1642, avg=72.38, stdev=16.28
     lat (usec): min=35, max=1649, avg=76.16, stdev=16.72
    clat percentiles (usec):
     |  1.00th=[   36],  5.00th=[   53], 10.00th=[   62], 20.00th=[   67],
     | 30.00th=[   68], 40.00th=[   68], 50.00th=[   70], 60.00th=[   71],
     | 70.00th=[   77], 80.00th=[   82], 90.00th=[   90], 95.00th=[   98],
     | 99.00th=[  123], 99.50th=[  131], 99.90th=[  151], 99.95th=[  159],
     | 99.99th=[  215]
   bw (  KiB/s): min=86565, max=111808, per=100.00%, avg=103944.65, stdev=8562.60, samples=20
   iops        : min=21641, max=27952, avg=25986.05, stdev=2140.66, samples=20
  lat (usec)   : 50=4.30%, 100=91.38%, 250=4.31%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=36.16%, sys=43.64%, ctx=115239, majf=0, minf=45
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=259744,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17459: Sat Nov 28 15:17:12 2026
  write: IOPS=3685, BW=14.4MiB/s (15.1MB/s)(144MiB/10001msec); 0 zone resets
    slat (nsec): min=922, max=167212, avg=9706.38, stdev=3798.04
    clat (usec): min=335, max=7374, avg=531.14, stdev=189.17
     lat (usec): min=342, max=7384, avg=540.84, stdev=188.93
    clat percentiles (usec):
     |  1.00th=[  375],  5.00th=[  396], 10.00th=[  412], 20.00th=[  437],
     | 30.00th=[  453], 40.00th=[  469], 50.00th=[  490], 60.00th=[  510],
     | 70.00th=[  545], 80.00th=[  603], 90.00th=[  685], 95.00th=[  766],
     | 99.00th=[ 1037], 99.50th=[ 1549], 99.90th=[ 2606], 99.95th=[ 3294],
     | 99.99th=[ 6456]
   bw (  KiB/s): min=14292, max=15128, per=100.00%, avg=14749.35, stdev=218.84, samples=20
   iops        : min= 3573, max= 3782, avg=3687.30, stdev=54.72, samples=20
  lat (usec)   : 500=55.42%, 750=38.91%, 1000=4.56%
  lat (msec)   : 2=0.90%, 4=0.17%, 10=0.04%
  cpu          : usr=9.37%, sys=12.22%, ctx=34755, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,36860,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=101MiB/s (106MB/s), 101MiB/s-101MiB/s (106MB/s-106MB/s), io=1015MiB (1064MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.4MiB/s (15.1MB/s), 14.4MiB/s-14.4MiB/s (15.1MB/s-15.1MB/s), io=144MiB (151MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=9/92373, sectors=120/2096472, merge=0/146633, ticks=4/13001, in_queue=13003, util=30.79%
```
