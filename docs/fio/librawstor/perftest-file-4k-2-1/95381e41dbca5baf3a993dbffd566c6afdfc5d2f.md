[&lt; back](..)

# perftest-file-4k-2-1

2026-12-30 11:19:13

refs/heads/add/exclusive-writer

[95381e4](https://github.com/rawstor/librawstor/commit/95381e41dbca5baf3a993dbffd566c6afdfc5d2f)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2365: Wed Dec 30 11:17:46 2026
  read: IOPS=466k, BW=1821MiB/s (1909MB/s)(17.8GiB/10001msec)
    slat (nsec): min=425, max=72143, avg=562.85, stdev=277.08
    clat (nsec): min=2777, max=113440, avg=3504.05, stdev=785.36
     lat (nsec): min=3288, max=114023, avg=4066.90, stdev=875.84
    clat percentiles (nsec):
     |  1.00th=[ 3088],  5.00th=[ 3184], 10.00th=[ 3248], 20.00th=[ 3312],
     | 30.00th=[ 3344], 40.00th=[ 3376], 50.00th=[ 3440], 60.00th=[ 3472],
     | 70.00th=[ 3504], 80.00th=[ 3568], 90.00th=[ 3632], 95.00th=[ 3728],
     | 99.00th=[ 5920], 99.50th=[ 7840], 99.90th=[14016], 99.95th=[16512],
     | 99.99th=[20864]
   bw (  MiB/s): min= 1548, max= 1857, per=100.00%, avg=1821.95, stdev=66.49, samples=20
   iops        : min=396376, max=475476, avg=466418.40, stdev=17020.89, samples=20
  lat (usec)   : 4=98.00%, 10=1.61%, 20=0.37%, 50=0.01%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=54.45%, sys=45.53%, ctx=72, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4662157,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=2369: Wed Dec 30 11:17:46 2026
  write: IOPS=3170, BW=12.4MiB/s (13.0MB/s)(124MiB/10001msec); 0 zone resets
    slat (nsec): min=646, max=133020, avg=2266.51, stdev=2235.58
    clat (usec): min=308, max=22531, avg=627.73, stdev=1056.42
     lat (usec): min=310, max=22533, avg=629.99, stdev=1056.43
    clat percentiles (usec):
     |  1.00th=[  351],  5.00th=[  379], 10.00th=[  400], 20.00th=[  433],
     | 30.00th=[  465], 40.00th=[  502], 50.00th=[  537], 60.00th=[  570],
     | 70.00th=[  611], 80.00th=[  676], 90.00th=[  816], 95.00th=[  906],
     | 99.00th=[ 1139], 99.50th=[ 1860], 99.90th=[21103], 99.95th=[21627],
     | 99.99th=[22414]
   bw (  KiB/s): min=11352, max=13592, per=100.00%, avg=12687.00, stdev=596.00, samples=20
   iops        : min= 2838, max= 3398, avg=3171.70, stdev=148.95, samples=20
  lat (usec)   : 500=39.67%, 750=45.82%, 1000=12.25%
  lat (msec)   : 2=1.79%, 4=0.16%, 10=0.05%, 20=0.06%, 50=0.20%
  cpu          : usr=2.75%, sys=2.34%, ctx=31023, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,31708,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1821MiB/s (1909MB/s), 1821MiB/s-1821MiB/s (1909MB/s-1909MB/s), io=17.8GiB (19.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.4MiB/s (13.0MB/s), 12.4MiB/s-12.4MiB/s (13.0MB/s-13.0MB/s), io=124MiB (130MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=4/76139, sectors=32/2699664, merge=0/109578, ticks=26/97169, in_queue=97197, util=46.37%
```
