[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-26 20:57:23

refs/heads/add/register-user-data

[9fa94a3](https://github.com/rawstor/librawstor/commit/9fa94a3a3b7eaa0937caaaf575afdc82e0e8ad91)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17184: Sat Dec 26 20:55:30 2026
  read: IOPS=36.7k, BW=143MiB/s (150MB/s)(1434MiB/10001msec)
    slat (nsec): min=581, max=50954, avg=2886.44, stdev=1389.24
    clat (usec): min=20, max=2805, avg=51.26, stdev=22.72
     lat (usec): min=22, max=2808, avg=54.14, stdev=22.68
    clat percentiles (usec):
     |  1.00th=[   27],  5.00th=[   34], 10.00th=[   38], 20.00th=[   44],
     | 30.00th=[   46], 40.00th=[   48], 50.00th=[   50], 60.00th=[   53],
     | 70.00th=[   56], 80.00th=[   59], 90.00th=[   65], 95.00th=[   71],
     | 99.00th=[   84], 99.50th=[   91], 99.90th=[  111], 99.95th=[  131],
     | 99.99th=[  799]
   bw (  KiB/s): min=136440, max=155240, per=100.00%, avg=146907.30, stdev=4381.81, samples=20
   iops        : min=34110, max=38810, avg=36726.90, stdev=1095.61, samples=20
  lat (usec)   : 50=50.22%, 100=49.60%, 250=0.17%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=39.88%, sys=30.36%, ctx=166034, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=367133,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17222: Sat Dec 26 20:55:30 2026
  write: IOPS=3635, BW=14.2MiB/s (14.9MB/s)(142MiB/10001msec); 0 zone resets
    slat (nsec): min=843, max=52334, avg=5510.18, stdev=3121.40
    clat (usec): min=343, max=3116, avg=543.85, stdev=91.94
     lat (usec): min=348, max=3120, avg=549.36, stdev=92.17
    clat percentiles (usec):
     |  1.00th=[  396],  5.00th=[  429], 10.00th=[  449], 20.00th=[  474],
     | 30.00th=[  494], 40.00th=[  515], 50.00th=[  529], 60.00th=[  553],
     | 70.00th=[  578], 80.00th=[  603], 90.00th=[  652], 95.00th=[  693],
     | 99.00th=[  824], 99.50th=[  881], 99.90th=[ 1156], 99.95th=[ 1450],
     | 99.99th=[ 2474]
   bw (  KiB/s): min=13584, max=15096, per=100.00%, avg=14550.15, stdev=386.06, samples=20
   iops        : min= 3396, max= 3774, avg=3637.50, stdev=96.47, samples=20
  lat (usec)   : 500=32.93%, 750=64.77%, 1000=2.13%
  lat (msec)   : 2=0.16%, 4=0.02%
  cpu          : usr=6.78%, sys=5.35%, ctx=34155, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,36363,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=143MiB/s (150MB/s), 143MiB/s-143MiB/s (150MB/s-150MB/s), io=1434MiB (1504MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.2MiB/s (14.9MB/s), 14.2MiB/s-14.2MiB/s (14.9MB/s-14.9MB/s), io=142MiB (149MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=20/89954, sectors=1096/2118768, merge=0/142434, ticks=6/24036, in_queue=24047, util=34.32%
```
