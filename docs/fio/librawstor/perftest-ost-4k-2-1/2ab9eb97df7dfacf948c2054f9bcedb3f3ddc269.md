[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-16 14:06:03

refs/heads/rawlogstore/02-primitives

[2ab9eb9](https://github.com/rawstor/librawstor/commit/2ab9eb97df7dfacf948c2054f9bcedb3f3ddc269)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17473: Wed Dec 16 14:03:34 2026
  read: IOPS=25.5k, BW=99.8MiB/s (105MB/s)(998MiB/10001msec)
    slat (nsec): min=731, max=116069, avg=4294.97, stdev=1777.10
    clat (usec): min=35, max=1258, avg=73.12, stdev=14.00
     lat (usec): min=37, max=1263, avg=77.41, stdev=14.50
    clat percentiles (usec):
     |  1.00th=[   38],  5.00th=[   57], 10.00th=[   65], 20.00th=[   68],
     | 30.00th=[   69], 40.00th=[   70], 50.00th=[   71], 60.00th=[   72],
     | 70.00th=[   74], 80.00th=[   82], 90.00th=[   89], 95.00th=[   97],
     | 99.00th=[  122], 99.50th=[  133], 99.90th=[  153], 99.95th=[  161],
     | 99.99th=[  198]
   bw (  KiB/s): min=84664, max=107655, per=100.00%, avg=102231.65, stdev=7091.15, samples=20
   iops        : min=21166, max=26913, avg=25557.80, stdev=1772.74, samples=20
  lat (usec)   : 50=4.00%, 100=92.18%, 250=3.83%, 500=0.01%, 750=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=37.24%, sys=43.32%, ctx=114881, majf=0, minf=45
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=255457,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17477: Wed Dec 16 14:03:34 2026
  write: IOPS=3761, BW=14.7MiB/s (15.4MB/s)(147MiB/10001msec); 0 zone resets
    slat (nsec): min=982, max=53841, avg=9822.30, stdev=3761.57
    clat (usec): min=346, max=17972, avg=520.18, stdev=260.75
     lat (usec): min=357, max=17984, avg=530.00, stdev=260.58
    clat percentiles (usec):
     |  1.00th=[  379],  5.00th=[  404], 10.00th=[  416], 20.00th=[  437],
     | 30.00th=[  453], 40.00th=[  465], 50.00th=[  482], 60.00th=[  502],
     | 70.00th=[  529], 80.00th=[  578], 90.00th=[  660], 95.00th=[  734],
     | 99.00th=[  922], 99.50th=[ 1156], 99.90th=[ 2343], 99.95th=[ 2900],
     | 99.99th=[14353]
   bw (  KiB/s): min=14480, max=15552, per=100.00%, avg=15050.30, stdev=336.04, samples=20
   iops        : min= 3620, max= 3888, avg=3762.50, stdev=84.01, samples=20
  lat (usec)   : 500=59.52%, 750=36.47%, 1000=3.29%
  lat (msec)   : 2=0.56%, 4=0.13%, 10=0.02%, 20=0.02%
  cpu          : usr=9.79%, sys=12.62%, ctx=35780, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,37614,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=99.8MiB/s (105MB/s), 99.8MiB/s-99.8MiB/s (105MB/s-105MB/s), io=998MiB (1046MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.7MiB/s (15.4MB/s), 14.7MiB/s-14.7MiB/s (15.4MB/s-15.4MB/s), io=147MiB (154MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/94359, sectors=0/2208768, merge=0/155144, ticks=0/12645, in_queue=12646, util=31.04%
```
