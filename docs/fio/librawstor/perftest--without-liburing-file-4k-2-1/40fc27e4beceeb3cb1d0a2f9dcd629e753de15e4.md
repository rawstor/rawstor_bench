[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-27 22:31:40

refs/heads/worktree-test-port-isolation

[40fc27e](https://github.com/rawstor/librawstor/commit/40fc27e4beceeb3cb1d0a2f9dcd629e753de15e4)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18306: Sun Dec 27 22:04:33 2026
  read: IOPS=339k, BW=1323MiB/s (1387MB/s)(12.9GiB/10001msec)
    slat (nsec): min=1027, max=93515, avg=1159.27, stdev=324.67
    clat (nsec): min=3373, max=96604, avg=4526.67, stdev=723.52
     lat (nsec): min=4490, max=101401, avg=5685.94, stdev=821.71
    clat percentiles (nsec):
     |  1.00th=[ 4080],  5.00th=[ 4192], 10.00th=[ 4192], 20.00th=[ 4256],
     | 30.00th=[ 4320], 40.00th=[ 4384], 50.00th=[ 4448], 60.00th=[ 4512],
     | 70.00th=[ 4576], 80.00th=[ 4640], 90.00th=[ 4768], 95.00th=[ 4896],
     | 99.00th=[ 6496], 99.50th=[ 9664], 99.90th=[13120], 99.95th=[16512],
     | 99.99th=[21888]
   bw (  MiB/s): min= 1304, max= 1334, per=100.00%, avg=1324.05, stdev= 6.63, samples=20
   iops        : min=333988, max=341636, avg=338958.10, stdev=1698.13, samples=20
  lat (usec)   : 4=0.29%, 10=99.21%, 20=0.48%, 50=0.02%, 100=0.01%
  cpu          : usr=58.05%, sys=41.93%, ctx=57, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3386884,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18318: Sun Dec 27 22:04:33 2026
  write: IOPS=5248, BW=20.5MiB/s (21.5MB/s)(205MiB/10001msec); 0 zone resets
    slat (nsec): min=1195, max=730082, avg=3710.12, stdev=5627.73
    clat (usec): min=197, max=16273, avg=376.17, stdev=464.51
     lat (usec): min=200, max=16277, avg=379.88, stdev=464.60
    clat percentiles (usec):
     |  1.00th=[  233],  5.00th=[  251], 10.00th=[  265], 20.00th=[  285],
     | 30.00th=[  302], 40.00th=[  318], 50.00th=[  334], 60.00th=[  351],
     | 70.00th=[  367], 80.00th=[  392], 90.00th=[  433], 95.00th=[  502],
     | 99.00th=[ 1139], 99.50th=[ 1811], 99.90th=[ 9896], 99.95th=[12649],
     | 99.99th=[14484]
   bw (  KiB/s): min=19064, max=21952, per=100.00%, avg=21006.75, stdev=875.55, samples=20
   iops        : min= 4766, max= 5488, avg=5251.50, stdev=218.93, samples=20
  lat (usec)   : 250=4.64%, 500=90.32%, 750=3.21%, 1000=0.66%
  lat (msec)   : 2=0.75%, 4=0.22%, 10=0.10%, 20=0.10%
  cpu          : usr=6.29%, sys=3.67%, ctx=46898, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,52495,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1323MiB/s (1387MB/s), 1323MiB/s-1323MiB/s (1387MB/s-1387MB/s), io=12.9GiB (13.9GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=20.5MiB/s (21.5MB/s), 20.5MiB/s-20.5MiB/s (21.5MB/s-21.5MB/s), io=205MiB (215MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/123464, sectors=0/2478080, merge=0/181668, ticks=0/14414, in_queue=14414, util=31.39%
```
