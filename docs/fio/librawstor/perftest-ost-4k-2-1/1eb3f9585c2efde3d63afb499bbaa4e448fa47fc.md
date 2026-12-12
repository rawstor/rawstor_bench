[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-12 22:56:57

refs/heads/add/mds-reconfiguration-plans

[1eb3f95](https://github.com/rawstor/librawstor/commit/1eb3f9585c2efde3d63afb499bbaa4e448fa47fc)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16956: Sat Dec 12 22:56:26 2026
  read: IOPS=55.5k, BW=217MiB/s (227MB/s)(2168MiB/10001msec)
    slat (nsec): min=480, max=78659, avg=1797.66, stdev=623.61
    clat (usec): min=22, max=1129, avg=33.95, stdev= 7.84
     lat (usec): min=23, max=1132, avg=35.75, stdev= 7.99
    clat percentiles (nsec):
     |  1.00th=[22912],  5.00th=[23424], 10.00th=[23936], 20.00th=[28800],
     | 30.00th=[30848], 40.00th=[32640], 50.00th=[34048], 60.00th=[35072],
     | 70.00th=[36096], 80.00th=[38144], 90.00th=[41728], 95.00th=[46848],
     | 99.00th=[57088], 99.50th=[61184], 99.90th=[74240], 99.95th=[80384],
     | 99.99th=[99840]
   bw (  KiB/s): min=190000, max=234024, per=100.00%, avg=222153.25, stdev=13901.09, samples=20
   iops        : min=47500, max=58506, avg=55538.20, stdev=3475.27, samples=20
  lat (usec)   : 50=96.87%, 100=3.12%, 250=0.01%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=33.97%, sys=52.02%, ctx=208955, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=555103,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16962: Sat Dec 12 22:56:26 2026
  write: IOPS=1277, BW=5110KiB/s (5232kB/s)(52.9MiB/10606msec); 0 zone resets
    slat (nsec): min=691, max=45438, avg=5974.52, stdev=2101.13
    clat (usec): min=245, max=1352.6k, avg=1558.36, stdev=27244.71
     lat (usec): min=252, max=1352.6k, avg=1564.34, stdev=27244.81
    clat percentiles (usec):
     |  1.00th=[    277],  5.00th=[    293], 10.00th=[    310],
     | 20.00th=[    334], 30.00th=[    351], 40.00th=[    363],
     | 50.00th=[    379], 60.00th=[    400], 70.00th=[    445],
     | 80.00th=[    537], 90.00th=[    873], 95.00th=[   1975],
     | 99.00th=[  13960], 99.50th=[  25822], 99.90th=[  52167],
     | 99.95th=[ 843056], 99.99th=[1350566]
   bw (  KiB/s): min=   24, max=17755, per=100.00%, avg=6778.19, stdev=6478.57, samples=16
   iops        : min=    6, max= 4438, avg=1694.44, stdev=1619.48, samples=16
  lat (usec)   : 250=0.01%, 500=76.18%, 750=12.00%, 1000=3.36%
  lat (msec)   : 2=3.78%, 4=1.72%, 10=1.62%, 20=0.70%, 50=0.52%
  lat (msec)   : 100=0.04%, 500=0.01%, 1000=0.03%, 2000=0.03%
  cpu          : usr=2.11%, sys=2.82%, ctx=12642, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,13547,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=217MiB/s (227MB/s), 217MiB/s-217MiB/s (227MB/s-227MB/s), io=2168MiB (2274MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=5110KiB/s (5232kB/s), 5110KiB/s-5110KiB/s (5232kB/s-5232kB/s), io=52.9MiB (55.5MB), run=10606-10606msec

Disk stats (read/write):
  nvme0n1: ios=1/35078, sectors=8/889576, merge=0/52182, ticks=1/60177, in_queue=60179, util=44.41%
```
