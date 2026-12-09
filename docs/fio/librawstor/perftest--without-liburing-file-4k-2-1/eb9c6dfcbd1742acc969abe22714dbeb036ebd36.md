[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-09 17:42:22

refs/heads/add/raw-logstore

[eb9c6df](https://github.com/rawstor/librawstor/commit/eb9c6dfcbd1742acc969abe22714dbeb036ebd36)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17404: Wed Dec  9 17:41:34 2026
  read: IOPS=369k, BW=1442MiB/s (1512MB/s)(14.1GiB/10001msec)
    slat (nsec): min=290, max=160470, avg=412.24, stdev=320.16
    clat (usec): min=2, max=166, avg= 4.77, stdev= 1.61
     lat (usec): min=3, max=167, avg= 5.18, stdev= 1.64
    clat percentiles (nsec):
     |  1.00th=[ 3056],  5.00th=[ 3248], 10.00th=[ 3472], 20.00th=[ 3952],
     | 30.00th=[ 4320], 40.00th=[ 4448], 50.00th=[ 4576], 60.00th=[ 4640],
     | 70.00th=[ 4768], 80.00th=[ 5024], 90.00th=[ 6496], 95.00th=[ 7648],
     | 99.00th=[ 8256], 99.50th=[12352], 99.90th=[17024], 99.95th=[19328],
     | 99.99th=[69120]
   bw (  MiB/s): min= 1378, max= 1454, per=100.00%, avg=1442.90, stdev=16.02, samples=20
   iops        : min=352952, max=372432, avg=369383.60, stdev=4100.25, samples=20
  lat (usec)   : 4=20.81%, 10=78.59%, 20=0.55%, 50=0.03%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=51.81%, sys=48.17%, ctx=50, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3691821,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17411: Wed Dec  9 17:41:34 2026
  write: IOPS=3022, BW=11.8MiB/s (12.4MB/s)(118MiB/10001msec); 0 zone resets
    slat (nsec): min=551, max=23334, avg=2030.82, stdev=1341.89
    clat (usec): min=224, max=7144, avg=658.60, stdev=322.11
     lat (usec): min=226, max=7147, avg=660.63, stdev=321.91
    clat percentiles (usec):
     |  1.00th=[  253],  5.00th=[  306], 10.00th=[  416], 20.00th=[  537],
     | 30.00th=[  570], 40.00th=[  594], 50.00th=[  619], 60.00th=[  644],
     | 70.00th=[  676], 80.00th=[  742], 90.00th=[  898], 95.00th=[  996],
     | 99.00th=[ 1516], 99.50th=[ 3294], 99.90th=[ 4228], 99.95th=[ 4817],
     | 99.99th=[ 6128]
   bw (  KiB/s): min=11432, max=12880, per=100.00%, avg=12094.65, stdev=394.38, samples=20
   iops        : min= 2858, max= 3220, avg=3023.55, stdev=98.68, samples=20
  lat (usec)   : 250=0.83%, 500=11.90%, 750=68.36%, 1000=14.01%
  lat (msec)   : 2=4.22%, 4=0.51%, 10=0.18%
  cpu          : usr=2.29%, sys=10.78%, ctx=60737, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,30226,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1442MiB/s (1512MB/s), 1442MiB/s-1442MiB/s (1512MB/s-1512MB/s), io=14.1GiB (15.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.8MiB/s (12.4MB/s), 11.8MiB/s-11.8MiB/s (12.4MB/s-12.4MB/s), io=118MiB (124MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/76157, sectors=8/1720360, merge=0/115139, ticks=2/10085, in_queue=10088, util=37.53%
```
