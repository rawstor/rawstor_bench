[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-15 15:25:45

refs/heads/add/reconstruct-membership

[6ee68d2](https://github.com/rawstor/librawstor/commit/6ee68d2c3fcae99bbb0ccf69813bac2a2defad5d)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17157: Tue Dec 15 15:25:14 2026
  read: IOPS=17.3k, BW=67.5MiB/s (70.8MB/s)(675MiB/10001msec)
    slat (nsec): min=672, max=140133, avg=5517.03, stdev=2397.59
    clat (usec): min=44, max=3707, avg=108.96, stdev=30.33
     lat (usec): min=48, max=3714, avg=114.48, stdev=30.51
    clat percentiles (usec):
     |  1.00th=[   72],  5.00th=[   84], 10.00th=[   88], 20.00th=[   94],
     | 30.00th=[   99], 40.00th=[  103], 50.00th=[  108], 60.00th=[  113],
     | 70.00th=[  117], 80.00th=[  123], 90.00th=[  131], 95.00th=[  139],
     | 99.00th=[  159], 99.50th=[  169], 99.90th=[  223], 99.95th=[  265],
     | 99.99th=[ 1352]
   bw (  KiB/s): min=61144, max=72416, per=100.00%, avg=69161.20, stdev=3096.26, samples=20
   iops        : min=15286, max=18104, avg=17290.25, stdev=774.07, samples=20
  lat (usec)   : 50=0.03%, 100=32.53%, 250=67.38%, 500=0.03%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=36.04%, sys=37.78%, ctx=89799, majf=0, minf=45
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=172826,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17164: Tue Dec 15 15:25:14 2026
  write: IOPS=3015, BW=11.8MiB/s (12.4MB/s)(118MiB/10001msec); 0 zone resets
    slat (nsec): min=962, max=135495, avg=10023.83, stdev=3898.38
    clat (usec): min=331, max=5828, avg=651.25, stdev=246.62
     lat (usec): min=341, max=5841, avg=661.28, stdev=246.43
    clat percentiles (usec):
     |  1.00th=[  375],  5.00th=[  404], 10.00th=[  429], 20.00th=[  461],
     | 30.00th=[  502], 40.00th=[  562], 50.00th=[  668], 60.00th=[  709],
     | 70.00th=[  742], 80.00th=[  783], 90.00th=[  840], 95.00th=[  914],
     | 99.00th=[ 1287], 99.50th=[ 2311], 99.90th=[ 3032], 99.95th=[ 4015],
     | 99.99th=[ 4817]
   bw (  KiB/s): min=11440, max=12641, per=100.00%, avg=12068.35, stdev=355.10, samples=20
   iops        : min= 2860, max= 3160, avg=3017.00, stdev=88.84, samples=20
  lat (usec)   : 500=30.10%, 750=42.52%, 1000=24.59%
  lat (msec)   : 2=2.18%, 4=0.55%, 10=0.05%
  cpu          : usr=8.45%, sys=8.98%, ctx=26536, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,30162,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=67.5MiB/s (70.8MB/s), 67.5MiB/s-67.5MiB/s (70.8MB/s-70.8MB/s), io=675MiB (708MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.8MiB/s (12.4MB/s), 11.8MiB/s-11.8MiB/s (12.4MB/s-12.4MB/s), io=118MiB (124MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/74422, sectors=8/1742008, merge=0/116337, ticks=3/9859, in_queue=9861, util=30.36%
```
