[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-30 18:21:12

refs/heads/rawlogstore/06-space-accounting

[bb0cfee](https://github.com/rawstor/librawstor/commit/bb0cfeef7edf39b269c13ff52af53ccd017d694a)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2590: Wed Dec 30 18:19:53 2026
  read: IOPS=24.3k, BW=95.0MiB/s (99.6MB/s)(950MiB/10001msec)
    slat (nsec): min=832, max=79458, avg=4791.32, stdev=1709.34
    clat (usec): min=36, max=2120, avg=76.51, stdev=15.29
     lat (usec): min=40, max=2126, avg=81.30, stdev=15.58
    clat percentiles (usec):
     |  1.00th=[   41],  5.00th=[   60], 10.00th=[   69], 20.00th=[   71],
     | 30.00th=[   72], 40.00th=[   73], 50.00th=[   74], 60.00th=[   76],
     | 70.00th=[   78], 80.00th=[   85], 90.00th=[   93], 95.00th=[  100],
     | 99.00th=[  121], 99.50th=[  131], 99.90th=[  153], 99.95th=[  163],
     | 99.99th=[  192]
   bw (  KiB/s): min=81466, max=101466, per=100.00%, avg=97335.05, stdev=5374.92, samples=20
   iops        : min=20366, max=25366, avg=24333.65, stdev=1343.76, samples=20
  lat (usec)   : 50=3.54%, 100=91.33%, 250=5.13%, 500=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=38.77%, sys=42.26%, ctx=109309, majf=0, minf=49
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=243209,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=2596: Wed Dec 30 18:19:53 2026
  write: IOPS=3572, BW=14.0MiB/s (14.6MB/s)(140MiB/10001msec); 0 zone resets
    slat (nsec): min=1133, max=68618, avg=11382.45, stdev=4395.06
    clat (usec): min=353, max=10651, avg=546.52, stdev=297.66
     lat (usec): min=364, max=10664, avg=557.91, stdev=297.47
    clat percentiles (usec):
     |  1.00th=[  392],  5.00th=[  412], 10.00th=[  429], 20.00th=[  449],
     | 30.00th=[  461], 40.00th=[  478], 50.00th=[  494], 60.00th=[  515],
     | 70.00th=[  545], 80.00th=[  594], 90.00th=[  685], 95.00th=[  766],
     | 99.00th=[ 1074], 99.50th=[ 2900], 99.90th=[ 4178], 99.95th=[ 5800],
     | 99.99th=[ 9634]
   bw (  KiB/s): min=12576, max=14845, per=100.00%, avg=14296.65, stdev=545.92, samples=20
   iops        : min= 3144, max= 3711, avg=3574.10, stdev=136.50, samples=20
  lat (usec)   : 500=52.42%, 750=41.96%, 1000=4.37%
  lat (msec)   : 2=0.71%, 4=0.44%, 10=0.11%, 20=0.01%
  cpu          : usr=11.18%, sys=12.10%, ctx=33713, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,35726,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=95.0MiB/s (99.6MB/s), 95.0MiB/s-95.0MiB/s (99.6MB/s-99.6MB/s), io=950MiB (996MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.0MiB/s (14.6MB/s), 14.0MiB/s-14.0MiB/s (14.6MB/s-14.6MB/s), io=140MiB (146MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/89140, sectors=0/1950792, merge=0/141519, ticks=0/12218, in_queue=12222, util=31.02%
```
