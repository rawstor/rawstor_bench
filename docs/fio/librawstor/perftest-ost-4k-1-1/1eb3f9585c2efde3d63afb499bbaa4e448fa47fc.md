[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-12 22:56:56

refs/heads/add/mds-reconfiguration-plans

[1eb3f95](https://github.com/rawstor/librawstor/commit/1eb3f9585c2efde3d63afb499bbaa4e448fa47fc)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16944: Sat Dec 12 22:56:26 2026
  read: IOPS=19.8k, BW=77.4MiB/s (81.1MB/s)(774MiB/10001msec)
    slat (nsec): min=1882, max=82836, avg=2581.18, stdev=910.24
    clat (usec): min=31, max=1683, avg=47.50, stdev=11.03
     lat (usec): min=33, max=1685, avg=50.08, stdev=11.27
    clat percentiles (usec):
     |  1.00th=[   39],  5.00th=[   40], 10.00th=[   41], 20.00th=[   41],
     | 30.00th=[   42], 40.00th=[   43], 50.00th=[   45], 60.00th=[   47],
     | 70.00th=[   51], 80.00th=[   55], 90.00th=[   59], 95.00th=[   65],
     | 99.00th=[   77], 99.50th=[   84], 99.90th=[  100], 99.95th=[  116],
     | 99.99th=[  330]
   bw (  KiB/s): min=71663, max=85995, per=100.00%, avg=79251.35, stdev=4482.34, samples=20
   iops        : min=17915, max=21498, avg=19812.70, stdev=1120.61, samples=20
  lat (usec)   : 50=69.23%, 100=30.67%, 250=0.09%, 500=0.02%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=25.70%, sys=19.16%, ctx=198066, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=198066,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16980: Sat Dec 12 22:56:26 2026
  write: IOPS=2183, BW=8735KiB/s (8945kB/s)(85.3MiB/10001msec); 0 zone resets
    slat (nsec): min=2806, max=33793, avg=4176.38, stdev=1800.19
    clat (usec): min=307, max=2019, avg=453.17, stdev=53.84
     lat (usec): min=311, max=2025, avg=457.35, stdev=54.06
    clat percentiles (usec):
     |  1.00th=[  359],  5.00th=[  379], 10.00th=[  392], 20.00th=[  412],
     | 30.00th=[  429], 40.00th=[  441], 50.00th=[  449], 60.00th=[  461],
     | 70.00th=[  474], 80.00th=[  490], 90.00th=[  515], 95.00th=[  537],
     | 99.00th=[  586], 99.50th=[  635], 99.90th=[  816], 99.95th=[  889],
     | 99.99th=[ 1647]
   bw (  KiB/s): min= 8152, max= 9152, per=100.00%, avg=8737.80, stdev=224.93, samples=20
   iops        : min= 2038, max= 2288, avg=2184.40, stdev=56.21, samples=20
  lat (usec)   : 500=84.98%, 750=14.81%, 1000=0.19%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=3.43%, sys=2.57%, ctx=21845, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,21840,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=77.4MiB/s (81.1MB/s), 77.4MiB/s-77.4MiB/s (81.1MB/s-81.1MB/s), io=774MiB (811MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8735KiB/s (8945kB/s), 8735KiB/s-8735KiB/s (8945kB/s-8945kB/s), io=85.3MiB (89.5MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=9/56016, sectors=592/1311040, merge=0/84367, ticks=3/16826, in_queue=16829, util=35.82%
```
