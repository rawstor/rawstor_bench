[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-23 09:18:47

refs/heads/add/migrate-versions

[f281d0c](https://github.com/rawstor/librawstor/commit/f281d0c5bbabdb42ab457e606ceab32a4cdac28d)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16967: Wed Dec 23 09:18:18 2026
  read: IOPS=28.8k, BW=112MiB/s (118MB/s)(1124MiB/10001msec)
    slat (nsec): min=875, max=45182, avg=4494.47, stdev=1740.48
    clat (usec): min=27, max=3020, avg=64.28, stdev=22.30
     lat (usec): min=30, max=3027, avg=68.78, stdev=22.45
    clat percentiles (usec):
     |  1.00th=[   31],  5.00th=[   45], 10.00th=[   49], 20.00th=[   53],
     | 30.00th=[   57], 40.00th=[   60], 50.00th=[   63], 60.00th=[   67],
     | 70.00th=[   70], 80.00th=[   75], 90.00th=[   83], 95.00th=[   91],
     | 99.00th=[  109], 99.50th=[  116], 99.90th=[  137], 99.95th=[  153],
     | 99.99th=[  783]
   bw (  KiB/s): min=102760, max=126272, per=100.00%, avg=115137.95, stdev=6059.32, samples=20
   iops        : min=25692, max=31568, avg=28784.50, stdev=1514.53, samples=20
  lat (usec)   : 50=13.31%, 100=84.74%, 250=1.92%, 500=0.02%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=41.34%, sys=32.49%, ctx=127703, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=287722,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16979: Wed Dec 23 09:18:18 2026
  write: IOPS=4571, BW=17.9MiB/s (18.7MB/s)(179MiB/10001msec); 0 zone resets
    slat (nsec): min=1193, max=47412, avg=9374.62, stdev=3569.41
    clat (usec): min=275, max=5467, avg=426.57, stdev=158.82
     lat (usec): min=282, max=5482, avg=435.95, stdev=158.92
    clat percentiles (usec):
     |  1.00th=[  318],  5.00th=[  334], 10.00th=[  351], 20.00th=[  367],
     | 30.00th=[  383], 40.00th=[  396], 50.00th=[  412], 60.00th=[  424],
     | 70.00th=[  437], 80.00th=[  453], 90.00th=[  486], 95.00th=[  523],
     | 99.00th=[  758], 99.50th=[ 1369], 99.90th=[ 2704], 99.95th=[ 3195],
     | 99.99th=[ 4686]
   bw (  KiB/s): min=17899, max=18637, per=100.00%, avg=18294.85, stdev=218.18, samples=20
   iops        : min= 4474, max= 4659, avg=4573.65, stdev=54.58, samples=20
  lat (usec)   : 500=92.74%, 750=6.23%, 1000=0.35%
  lat (msec)   : 2=0.38%, 4=0.26%, 10=0.03%
  cpu          : usr=12.05%, sys=9.65%, ctx=41233, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,45720,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=112MiB/s (118MB/s), 112MiB/s-112MiB/s (118MB/s-118MB/s), io=1124MiB (1179MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=17.9MiB/s (18.7MB/s), 17.9MiB/s-17.9MiB/s (18.7MB/s-18.7MB/s), io=179MiB (187MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=18/113590, sectors=1072/2599768, merge=0/182436, ticks=6/12751, in_queue=12759, util=27.69%
```
