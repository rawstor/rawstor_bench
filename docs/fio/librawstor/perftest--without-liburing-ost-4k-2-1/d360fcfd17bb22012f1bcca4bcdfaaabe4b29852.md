[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-06 21:57:51

refs/heads/docs/migration-membership

[d360fcf](https://github.com/rawstor/librawstor/commit/d360fcfd17bb22012f1bcca4bcdfaaabe4b29852)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17205: Sun Dec  6 21:57:22 2026
  read: IOPS=17.2k, BW=67.4MiB/s (70.7MB/s)(674MiB/10001msec)
    slat (nsec): min=501, max=1042.1k, avg=4898.42, stdev=3344.73
    clat (usec): min=42, max=3387, avg=109.74, stdev=28.63
     lat (usec): min=46, max=3393, avg=114.64, stdev=28.86
    clat percentiles (usec):
     |  1.00th=[   73],  5.00th=[   85], 10.00th=[   89], 20.00th=[   95],
     | 30.00th=[  100], 40.00th=[  104], 50.00th=[  109], 60.00th=[  114],
     | 70.00th=[  118], 80.00th=[  123], 90.00th=[  133], 95.00th=[  141],
     | 99.00th=[  159], 99.50th=[  169], 99.90th=[  204], 99.95th=[  239],
     | 99.99th=[ 1057]
   bw (  KiB/s): min=63959, max=72216, per=100.00%, avg=69040.25, stdev=2474.90, samples=20
   iops        : min=15989, max=18054, avg=17259.95, stdev=618.80, samples=20
  lat (usec)   : 50=0.02%, 100=30.66%, 250=69.28%, 500=0.02%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=34.15%, sys=38.71%, ctx=89798, majf=0, minf=45
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=172521,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17210: Sun Dec  6 21:57:22 2026
  write: IOPS=3253, BW=12.7MiB/s (13.3MB/s)(127MiB/10001msec); 0 zone resets
    slat (nsec): min=842, max=52068, avg=9400.14, stdev=4017.18
    clat (usec): min=350, max=5897, avg=603.51, stdev=287.08
     lat (usec): min=357, max=5910, avg=612.91, stdev=286.82
    clat percentiles (usec):
     |  1.00th=[  383],  5.00th=[  408], 10.00th=[  424], 20.00th=[  449],
     | 30.00th=[  474], 40.00th=[  494], 50.00th=[  519], 60.00th=[  553],
     | 70.00th=[  652], 80.00th=[  742], 90.00th=[  816], 95.00th=[  898],
     | 99.00th=[ 1860], 99.50th=[ 2737], 99.90th=[ 3458], 99.95th=[ 4080],
     | 99.99th=[ 5669]
   bw (  KiB/s): min=12312, max=13616, per=100.00%, avg=13020.60, stdev=368.45, samples=20
   iops        : min= 3078, max= 3404, avg=3255.10, stdev=92.12, samples=20
  lat (usec)   : 500=42.88%, 750=38.19%, 1000=15.99%
  lat (msec)   : 2=2.04%, 4=0.85%, 10=0.06%
  cpu          : usr=8.88%, sys=9.78%, ctx=27799, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,32540,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=67.4MiB/s (70.7MB/s), 67.4MiB/s-67.4MiB/s (70.7MB/s-70.7MB/s), io=674MiB (707MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.7MiB/s (13.3MB/s), 12.7MiB/s-12.7MiB/s (13.3MB/s-13.3MB/s), io=127MiB (133MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/79474, sectors=8/1820456, merge=0/123478, ticks=2/11383, in_queue=11385, util=30.17%
```
