[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-09 17:42:22

refs/heads/add/raw-logstore

[eb9c6df](https://github.com/rawstor/librawstor/commit/eb9c6dfcbd1742acc969abe22714dbeb036ebd36)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17413: Wed Dec  9 17:42:00 2026
  read: IOPS=9592, BW=37.5MiB/s (39.3MB/s)(375MiB/10001msec)
    slat (nsec): min=3276, max=65302, avg=4929.64, stdev=1799.26
    clat (usec): min=73, max=998, avg=97.97, stdev=14.41
     lat (usec): min=77, max=1005, avg=102.90, stdev=15.12
    clat percentiles (usec):
     |  1.00th=[   77],  5.00th=[   80], 10.00th=[   81], 20.00th=[   83],
     | 30.00th=[   86], 40.00th=[   93], 50.00th=[  103], 60.00th=[  104],
     | 70.00th=[  105], 80.00th=[  108], 90.00th=[  114], 95.00th=[  124],
     | 99.00th=[  135], 99.50th=[  139], 99.90th=[  147], 99.95th=[  153],
     | 99.99th=[  163]
   bw (  KiB/s): min=34720, max=43952, per=100.00%, avg=38389.60, stdev=2542.70, samples=20
   iops        : min= 8680, max=10988, avg=9597.30, stdev=635.72, samples=20
  lat (usec)   : 100=46.24%, 250=53.76%, 500=0.01%, 750=0.01%, 1000=0.01%
  cpu          : usr=21.18%, sys=24.43%, ctx=95947, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=95937,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17418: Wed Dec  9 17:42:00 2026
  write: IOPS=2270, BW=9083KiB/s (9301kB/s)(88.7MiB/10001msec); 0 zone resets
    slat (nsec): min=6964, max=49132, avg=9296.53, stdev=2448.64
    clat (usec): min=319, max=5008, avg=429.28, stdev=133.53
     lat (usec): min=327, max=5016, avg=438.57, stdev=133.59
    clat percentiles (usec):
     |  1.00th=[  338],  5.00th=[  355], 10.00th=[  363], 20.00th=[  379],
     | 30.00th=[  396], 40.00th=[  404], 50.00th=[  416], 60.00th=[  424],
     | 70.00th=[  437], 80.00th=[  453], 90.00th=[  482], 95.00th=[  519],
     | 99.00th=[  725], 99.50th=[ 1139], 99.90th=[ 2040], 99.95th=[ 3195],
     | 99.99th=[ 4621]
   bw (  KiB/s): min= 8817, max= 9400, per=100.00%, avg=9087.45, stdev=186.25, samples=20
   iops        : min= 2204, max= 2350, avg=2271.80, stdev=46.60, samples=20
  lat (usec)   : 500=93.18%, 750=5.92%, 1000=0.32%
  lat (msec)   : 2=0.47%, 4=0.08%, 10=0.03%
  cpu          : usr=6.33%, sys=6.50%, ctx=22719, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,22711,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=37.5MiB/s (39.3MB/s), 37.5MiB/s-37.5MiB/s (39.3MB/s-39.3MB/s), io=375MiB (393MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9083KiB/s (9301kB/s), 9083KiB/s-9083KiB/s (9301kB/s-9301kB/s), io=88.7MiB (93.0MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/58328, sectors=0/1372336, merge=0/88243, ticks=0/7402, in_queue=7403, util=27.35%
```
