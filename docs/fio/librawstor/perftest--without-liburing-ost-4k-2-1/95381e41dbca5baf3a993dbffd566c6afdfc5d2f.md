[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-30 11:19:13

refs/heads/add/exclusive-writer

[95381e4](https://github.com/rawstor/librawstor/commit/95381e41dbca5baf3a993dbffd566c6afdfc5d2f)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2381: Wed Dec 30 11:17:54 2026
  read: IOPS=39.3k, BW=154MiB/s (161MB/s)(1537MiB/10001msec)
    slat (nsec): min=611, max=190273, avg=3177.06, stdev=970.78
    clat (usec): min=29, max=2314, avg=47.25, stdev=13.72
     lat (usec): min=31, max=2317, avg=50.43, stdev=13.96
    clat percentiles (usec):
     |  1.00th=[   31],  5.00th=[   32], 10.00th=[   33], 20.00th=[   39],
     | 30.00th=[   41], 40.00th=[   42], 50.00th=[   45], 60.00th=[   48],
     | 70.00th=[   51], 80.00th=[   58], 90.00th=[   63], 95.00th=[   69],
     | 99.00th=[   83], 99.50th=[   93], 99.90th=[  151], 99.95th=[  182],
     | 99.99th=[  262]
   bw (  KiB/s): min=126084, max=175576, per=100.00%, avg=157480.05, stdev=17845.68, samples=20
   iops        : min=31521, max=43894, avg=39369.95, stdev=4461.41, samples=20
  lat (usec)   : 50=68.17%, 100=31.49%, 250=0.33%, 500=0.01%, 750=0.01%
  lat (msec)   : 4=0.01%
  cpu          : usr=33.01%, sys=46.23%, ctx=177629, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=393509,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=2389: Wed Dec 30 11:17:54 2026
  write: IOPS=2574, BW=10.1MiB/s (10.5MB/s)(101MiB/10015msec); 0 zone resets
    slat (nsec): min=901, max=47090, avg=8332.53, stdev=2569.07
    clat (usec): min=279, max=291213, avg=770.47, stdev=5981.31
     lat (usec): min=287, max=291228, avg=778.81, stdev=5981.39
    clat percentiles (usec):
     |  1.00th=[   314],  5.00th=[   334], 10.00th=[   347], 20.00th=[   367],
     | 30.00th=[   383], 40.00th=[   396], 50.00th=[   408], 60.00th=[   420],
     | 70.00th=[   437], 80.00th=[   461], 90.00th=[   537], 95.00th=[   775],
     | 99.00th=[  3392], 99.50th=[ 18220], 99.90th=[112722], 99.95th=[154141],
     | 99.99th=[214959]
   bw (  KiB/s): min= 1448, max=16648, per=100.00%, avg=10320.20, stdev=3689.07, samples=20
   iops        : min=  362, max= 4162, avg=2579.95, stdev=922.24, samples=20
  lat (usec)   : 500=87.45%, 750=7.18%, 1000=2.61%
  lat (msec)   : 2=1.49%, 4=0.35%, 10=0.31%, 20=0.28%, 50=0.19%
  lat (msec)   : 100=0.05%, 250=0.10%, 500=0.01%
  cpu          : usr=6.03%, sys=6.26%, ctx=24015, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,25788,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=154MiB/s (161MB/s), 154MiB/s-154MiB/s (161MB/s-161MB/s), io=1537MiB (1612MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.1MiB/s (10.5MB/s), 10.1MiB/s-10.1MiB/s (10.5MB/s-10.5MB/s), io=101MiB (106MB), run=10015-10015msec

Disk stats (read/write):
  nvme0n1: ios=1/59103, sectors=8/2716768, merge=0/83820, ticks=0/175668, in_queue=175720, util=45.00%
```
