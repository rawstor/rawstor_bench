[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-12 22:56:56

refs/heads/add/mds-reconfiguration-plans

[1eb3f95](https://github.com/rawstor/librawstor/commit/1eb3f9585c2efde3d63afb499bbaa4e448fa47fc)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17218: Sat Dec 12 22:56:29 2026
  read: IOPS=9960, BW=38.9MiB/s (40.8MB/s)(389MiB/10001msec)
    slat (nsec): min=3917, max=44183, avg=5233.69, stdev=1771.18
    clat (usec): min=73, max=870, avg=93.97, stdev=14.84
     lat (usec): min=77, max=876, avg=99.21, stdev=15.77
    clat percentiles (usec):
     |  1.00th=[   77],  5.00th=[   79], 10.00th=[   80], 20.00th=[   81],
     | 30.00th=[   82], 40.00th=[   84], 50.00th=[   89], 60.00th=[  101],
     | 70.00th=[  105], 80.00th=[  108], 90.00th=[  111], 95.00th=[  120],
     | 99.00th=[  135], 99.50th=[  137], 99.90th=[  147], 99.95th=[  151],
     | 99.99th=[  163]
   bw (  KiB/s): min=35064, max=44800, per=100.00%, avg=39858.70, stdev=3111.12, samples=20
   iops        : min= 8766, max=11200, avg=9964.60, stdev=777.79, samples=20
  lat (usec)   : 100=58.95%, 250=41.05%, 500=0.01%, 1000=0.01%
  cpu          : usr=22.07%, sys=23.08%, ctx=99647, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=99618,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17223: Sat Dec 12 22:56:29 2026
  write: IOPS=2152, BW=8612KiB/s (8818kB/s)(84.1MiB/10001msec); 0 zone resets
    slat (nsec): min=6803, max=43582, avg=9039.28, stdev=2285.41
    clat (usec): min=328, max=19790, avg=453.73, stdev=256.24
     lat (usec): min=335, max=19799, avg=462.77, stdev=256.27
    clat percentiles (usec):
     |  1.00th=[  351],  5.00th=[  367], 10.00th=[  379], 20.00th=[  400],
     | 30.00th=[  416], 40.00th=[  429], 50.00th=[  437], 60.00th=[  449],
     | 70.00th=[  465], 80.00th=[  482], 90.00th=[  515], 95.00th=[  553],
     | 99.00th=[  717], 99.50th=[  857], 99.90th=[ 2278], 99.95th=[ 2704],
     | 99.99th=[18744]
   bw (  KiB/s): min= 7904, max= 9136, per=100.00%, avg=8613.75, stdev=356.83, samples=20
   iops        : min= 1978, max= 2284, avg=2153.40, stdev=89.05, samples=20
  lat (usec)   : 500=86.30%, 750=12.91%, 1000=0.41%
  lat (msec)   : 2=0.21%, 4=0.14%, 20=0.02%
  cpu          : usr=6.42%, sys=5.54%, ctx=21536, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,21531,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=38.9MiB/s (40.8MB/s), 38.9MiB/s-38.9MiB/s (40.8MB/s-40.8MB/s), io=389MiB (408MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8612KiB/s (8818kB/s), 8612KiB/s-8612KiB/s (8818kB/s-8818kB/s), io=84.1MiB (88.2MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/55435, sectors=0/1317920, merge=0/83937, ticks=0/7827, in_queue=7827, util=27.46%
```
