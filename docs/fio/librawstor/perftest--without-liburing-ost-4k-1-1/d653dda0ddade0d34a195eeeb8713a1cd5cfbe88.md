[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-10 21:57:15

refs/heads/ref/nil-account-owner

[d653dda](https://github.com/rawstor/librawstor/commit/d653dda0ddade0d34a195eeeb8713a1cd5cfbe88)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17365: Thu Dec 10 21:55:49 2026
  read: IOPS=10.0k, BW=39.2MiB/s (41.1MB/s)(392MiB/10001msec)
    slat (nsec): min=3697, max=42560, avg=5106.49, stdev=1821.77
    clat (usec): min=72, max=2493, avg=93.36, stdev=18.91
     lat (usec): min=77, max=2499, avg=98.46, stdev=19.50
    clat percentiles (usec):
     |  1.00th=[   76],  5.00th=[   78], 10.00th=[   79], 20.00th=[   80],
     | 30.00th=[   81], 40.00th=[   83], 50.00th=[   89], 60.00th=[  101],
     | 70.00th=[  103], 80.00th=[  105], 90.00th=[  112], 95.00th=[  120],
     | 99.00th=[  135], 99.50th=[  137], 99.90th=[  151], 99.95th=[  159],
     | 99.99th=[  231]
   bw (  KiB/s): min=36136, max=42861, per=100.00%, avg=40132.45, stdev=2228.28, samples=20
   iops        : min= 9034, max=10715, avg=10033.10, stdev=557.05, samples=20
  lat (usec)   : 100=58.95%, 250=41.04%, 500=0.01%, 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=20.86%, sys=24.81%, ctx=100302, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=100292,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17390: Thu Dec 10 21:55:49 2026
  write: IOPS=2348, BW=9393KiB/s (9618kB/s)(91.7MiB/10001msec); 0 zone resets
    slat (nsec): min=7184, max=35316, avg=9002.12, stdev=2186.48
    clat (usec): min=317, max=4278, avg=415.21, stdev=98.62
     lat (usec): min=325, max=4289, avg=424.21, stdev=98.69
    clat percentiles (usec):
     |  1.00th=[  334],  5.00th=[  347], 10.00th=[  355], 20.00th=[  371],
     | 30.00th=[  383], 40.00th=[  396], 50.00th=[  404], 60.00th=[  416],
     | 70.00th=[  424], 80.00th=[  441], 90.00th=[  465], 95.00th=[  498],
     | 99.00th=[  660], 99.50th=[  750], 99.90th=[ 1565], 99.95th=[ 2606],
     | 99.99th=[ 3982]
   bw (  KiB/s): min= 9002, max= 9648, per=100.00%, avg=9397.25, stdev=148.37, samples=20
   iops        : min= 2250, max= 2412, avg=2349.20, stdev=37.13, samples=20
  lat (usec)   : 500=95.05%, 750=4.46%, 1000=0.29%
  lat (msec)   : 2=0.13%, 4=0.06%, 10=0.01%
  cpu          : usr=6.28%, sys=6.49%, ctx=23488, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,23485,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=39.2MiB/s (41.1MB/s), 39.2MiB/s-39.2MiB/s (41.1MB/s-41.1MB/s), io=392MiB (411MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9393KiB/s (9618kB/s), 9393KiB/s-9393KiB/s (9618kB/s-9618kB/s), io=91.7MiB (96.2MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=23/60077, sectors=1120/1406784, merge=0/91000, ticks=8/7280, in_queue=7288, util=27.38%
```
