[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-12 22:56:56

refs/heads/add/mds-reconfiguration-plans

[1eb3f95](https://github.com/rawstor/librawstor/commit/1eb3f9585c2efde3d63afb499bbaa4e448fa47fc)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17280: Sat Dec 12 22:56:33 2026
  read: IOPS=351k, BW=1372MiB/s (1439MB/s)(13.4GiB/10001msec)
    slat (nsec): min=390, max=33052, avg=532.25, stdev=247.38
    clat (nsec): min=2916, max=97834, avg=4922.65, stdev=1417.93
     lat (nsec): min=3416, max=98395, avg=5454.90, stdev=1426.93
    clat percentiles (nsec):
     |  1.00th=[ 3184],  5.00th=[ 3376], 10.00th=[ 3536], 20.00th=[ 4128],
     | 30.00th=[ 4448], 40.00th=[ 4640], 50.00th=[ 4704], 60.00th=[ 4832],
     | 70.00th=[ 4960], 80.00th=[ 5152], 90.00th=[ 6688], 95.00th=[ 8032],
     | 99.00th=[ 8512], 99.50th=[12480], 99.90th=[17024], 99.95th=[18304],
     | 99.99th=[25216]
   bw (  MiB/s): min= 1345, max= 1391, per=100.00%, avg=1373.09, stdev=12.37, samples=20
   iops        : min=344434, max=356274, avg=351511.10, stdev=3165.69, samples=20
  lat (usec)   : 4=19.01%, 10=80.41%, 20=0.54%, 50=0.03%, 100=0.01%
  cpu          : usr=54.67%, sys=45.31%, ctx=57, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3513371,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17282: Sat Dec 12 22:56:33 2026
  write: IOPS=3057, BW=11.9MiB/s (12.5MB/s)(119MiB/10001msec); 0 zone resets
    slat (nsec): min=601, max=63469, avg=2066.63, stdev=1444.52
    clat (usec): min=192, max=13012, avg=651.04, stdev=345.21
     lat (usec): min=195, max=13013, avg=653.10, stdev=345.05
    clat percentiles (usec):
     |  1.00th=[  253],  5.00th=[  302], 10.00th=[  424], 20.00th=[  529],
     | 30.00th=[  562], 40.00th=[  578], 50.00th=[  603], 60.00th=[  635],
     | 70.00th=[  676], 80.00th=[  742], 90.00th=[  889], 95.00th=[  988],
     | 99.00th=[ 1434], 99.50th=[ 2868], 99.90th=[ 4555], 99.95th=[ 5866],
     | 99.99th=[10683]
   bw (  KiB/s): min=11462, max=12736, per=100.00%, avg=12235.00, stdev=323.51, samples=20
   iops        : min= 2865, max= 3184, avg=3058.65, stdev=81.01, samples=20
  lat (usec)   : 250=0.88%, 500=12.89%, 750=66.67%, 1000=14.94%
  lat (msec)   : 2=4.02%, 4=0.46%, 10=0.13%, 20=0.02%
  cpu          : usr=2.78%, sys=10.55%, ctx=61620, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,30577,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1372MiB/s (1439MB/s), 1372MiB/s-1372MiB/s (1439MB/s-1439MB/s), io=13.4GiB (14.4GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.9MiB/s (12.5MB/s), 11.9MiB/s-11.9MiB/s (12.5MB/s-12.5MB/s), io=119MiB (125MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=127/78108, sectors=1016/1770216, merge=0/118305, ticks=32/9923, in_queue=9962, util=36.91%
```
