[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-13 22:57:02

refs/heads/add/mds-resize-operation

[8c6b611](https://github.com/rawstor/librawstor/commit/8c6b611dc52148b21dabd8e1fb7feefee2af575f)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17206: Sun Dec 13 22:55:38 2026
  read: IOPS=19.2k, BW=75.1MiB/s (78.7MB/s)(751MiB/10001msec)
    slat (nsec): min=2146, max=58542, avg=2661.27, stdev=1003.66
    clat (usec): min=36, max=1246, avg=48.96, stdev= 8.59
     lat (usec): min=39, max=1252, avg=51.62, stdev= 8.75
    clat percentiles (usec):
     |  1.00th=[   39],  5.00th=[   41], 10.00th=[   44], 20.00th=[   45],
     | 30.00th=[   46], 40.00th=[   46], 50.00th=[   47], 60.00th=[   49],
     | 70.00th=[   50], 80.00th=[   53], 90.00th=[   58], 95.00th=[   63],
     | 99.00th=[   75], 99.50th=[   81], 99.90th=[  108], 99.95th=[  129],
     | 99.99th=[  297]
   bw (  KiB/s): min=73488, max=80984, per=100.00%, avg=76945.35, stdev=1897.87, samples=20
   iops        : min=18372, max=20246, avg=19236.25, stdev=474.45, samples=20
  lat (usec)   : 50=69.22%, 100=30.65%, 250=0.12%, 500=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=23.60%, sys=20.76%, ctx=192265, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=192268,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17214: Sun Dec 13 22:55:38 2026
  write: IOPS=1868, BW=7475KiB/s (7655kB/s)(73.0MiB/10001msec); 0 zone resets
    slat (nsec): min=3500, max=49904, avg=5528.93, stdev=2044.05
    clat (usec): min=360, max=3053, avg=528.81, stdev=72.97
     lat (usec): min=364, max=3059, avg=534.34, stdev=73.09
    clat percentiles (usec):
     |  1.00th=[  416],  5.00th=[  441], 10.00th=[  453], 20.00th=[  474],
     | 30.00th=[  494], 40.00th=[  506], 50.00th=[  519], 60.00th=[  537],
     | 70.00th=[  553], 80.00th=[  570], 90.00th=[  611], 95.00th=[  644],
     | 99.00th=[  766], 99.50th=[  832], 99.90th=[ 1020], 99.95th=[ 1106],
     | 99.99th=[ 2540]
   bw (  KiB/s): min= 7120, max= 7816, per=100.00%, avg=7478.80, stdev=197.21, samples=20
   iops        : min= 1780, max= 1954, avg=1869.55, stdev=49.25, samples=20
  lat (usec)   : 500=34.94%, 750=63.86%, 1000=1.09%
  lat (msec)   : 2=0.10%, 4=0.01%
  cpu          : usr=3.30%, sys=3.17%, ctx=18691, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,18690,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=75.1MiB/s (78.7MB/s), 75.1MiB/s-75.1MiB/s (78.7MB/s-78.7MB/s), io=751MiB (788MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=7475KiB/s (7655kB/s), 7475KiB/s-7475KiB/s (7655kB/s-7655kB/s), io=73.0MiB (76.6MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/47954, sectors=0/1158928, merge=0/72082, ticks=0/36424, in_queue=36426, util=37.06%
```
