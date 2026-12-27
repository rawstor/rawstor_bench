[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-27 22:31:40

refs/heads/worktree-test-port-isolation

[40fc27e](https://github.com/rawstor/librawstor/commit/40fc27e4beceeb3cb1d0a2f9dcd629e753de15e4)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18810: Sun Dec 27 22:05:08 2026
  read: IOPS=242k, BW=943MiB/s (989MB/s)(9435MiB/10001msec)
    slat (nsec): min=1632, max=65681, avg=1724.77, stdev=460.23
    clat (nsec): min=1783, max=60752, avg=2150.74, stdev=527.19
     lat (nsec): min=3446, max=71181, avg=3875.50, stdev=723.17
    clat percentiles (nsec):
     |  1.00th=[ 1928],  5.00th=[ 1976], 10.00th=[ 2008], 20.00th=[ 2040],
     | 30.00th=[ 2064], 40.00th=[ 2096], 50.00th=[ 2096], 60.00th=[ 2128],
     | 70.00th=[ 2160], 80.00th=[ 2192], 90.00th=[ 2256], 95.00th=[ 2352],
     | 99.00th=[ 2640], 99.50th=[ 3440], 99.90th=[11328], 99.95th=[11712],
     | 99.99th=[19328]
   bw (  KiB/s): min=956896, max=972896, per=100.00%, avg=966688.10, stdev=3953.08, samples=20
   iops        : min=239224, max=243224, avg=241671.90, stdev=988.29, samples=20
  lat (usec)   : 2=8.55%, 4=91.12%, 10=0.11%, 20=0.21%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=52.09%, sys=47.90%, ctx=76, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2415419,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18819: Sun Dec 27 22:05:08 2026
  write: IOPS=2773, BW=10.8MiB/s (11.4MB/s)(108MiB/10001msec); 0 zone resets
    slat (nsec): min=2826, max=52156, avg=4535.49, stdev=1082.39
    clat (usec): min=245, max=3790, avg=354.77, stdev=95.06
     lat (usec): min=250, max=3794, avg=359.30, stdev=95.06
    clat percentiles (usec):
     |  1.00th=[  260],  5.00th=[  269], 10.00th=[  277], 20.00th=[  302],
     | 30.00th=[  318], 40.00th=[  330], 50.00th=[  343], 60.00th=[  359],
     | 70.00th=[  375], 80.00th=[  400], 90.00th=[  429], 95.00th=[  461],
     | 99.00th=[  586], 99.50th=[  668], 99.90th=[ 1287], 99.95th=[ 1680],
     | 99.99th=[ 3752]
   bw (  KiB/s): min=10693, max=11503, per=100.00%, avg=11096.80, stdev=271.17, samples=20
   iops        : min= 2673, max= 2875, avg=2774.10, stdev=67.73, samples=20
  lat (usec)   : 250=0.12%, 500=97.27%, 750=2.32%, 1000=0.14%
  lat (msec)   : 2=0.11%, 4=0.04%
  cpu          : usr=1.05%, sys=5.37%, ctx=27786, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,27734,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=943MiB/s (989MB/s), 943MiB/s-943MiB/s (989MB/s-989MB/s), io=9435MiB (9894MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.8MiB/s (11.4MB/s), 10.8MiB/s-10.8MiB/s (11.4MB/s-11.4MB/s), io=108MiB (114MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/70871, sectors=0/1464424, merge=0/107219, ticks=0/8717, in_queue=8718, util=28.49%
```
