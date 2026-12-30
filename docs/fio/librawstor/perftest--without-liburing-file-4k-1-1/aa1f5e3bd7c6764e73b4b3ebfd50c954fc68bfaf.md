[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-30 13:19:31

refs/heads/fix/quali-quorum-write-failure

[aa1f5e3](https://github.com/rawstor/librawstor/commit/aa1f5e3bd7c6764e73b4b3ebfd50c954fc68bfaf)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2520: Wed Dec 30 13:18:37 2026
  read: IOPS=250k, BW=976MiB/s (1024MB/s)(9764MiB/10001msec)
    slat (nsec): min=1312, max=132240, avg=1533.00, stdev=395.45
    clat (nsec): min=1623, max=87772, avg=2256.38, stdev=498.39
     lat (nsec): min=3175, max=134774, avg=3789.38, stdev=645.10
    clat percentiles (nsec):
     |  1.00th=[ 1992],  5.00th=[ 2040], 10.00th=[ 2064], 20.00th=[ 2128],
     | 30.00th=[ 2160], 40.00th=[ 2192], 50.00th=[ 2224], 60.00th=[ 2256],
     | 70.00th=[ 2288], 80.00th=[ 2320], 90.00th=[ 2384], 95.00th=[ 2448],
     | 99.00th=[ 2736], 99.50th=[ 3024], 99.90th=[10432], 99.95th=[11584],
     | 99.99th=[16512]
   bw (  KiB/s): min=978936, max=1018573, per=100.00%, avg=1000321.10, stdev=8123.23, samples=20
   iops        : min=244734, max=254643, avg=250080.30, stdev=2030.79, samples=20
  lat (usec)   : 2=1.21%, 4=98.50%, 10=0.13%, 20=0.15%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=42.82%, sys=57.16%, ctx=59, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2499547,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2526: Wed Dec 30 13:18:37 2026
  write: IOPS=3196, BW=12.5MiB/s (13.1MB/s)(125MiB/10001msec); 0 zone resets
    slat (nsec): min=1782, max=22063, avg=2810.64, stdev=915.73
    clat (usec): min=193, max=189667, avg=309.42, stdev=1879.86
     lat (usec): min=195, max=189670, avg=312.23, stdev=1879.88
    clat percentiles (usec):
     |  1.00th=[   206],  5.00th=[   215], 10.00th=[   221], 20.00th=[   231],
     | 30.00th=[   245], 40.00th=[   260], 50.00th=[   269], 60.00th=[   273],
     | 70.00th=[   281], 80.00th=[   293], 90.00th=[   310], 95.00th=[   343],
     | 99.00th=[   519], 99.50th=[   717], 99.90th=[  4359], 99.95th=[ 14877],
     | 99.99th=[100140]
   bw (  KiB/s): min= 1216, max=14992, per=100.00%, avg=12791.90, stdev=3175.62, samples=20
   iops        : min=  304, max= 3748, avg=3197.90, stdev=793.88, samples=20
  lat (usec)   : 250=32.66%, 500=66.22%, 750=0.65%, 1000=0.13%
  lat (msec)   : 2=0.18%, 4=0.04%, 10=0.06%, 20=0.01%, 50=0.03%
  lat (msec)   : 100=0.01%, 250=0.01%
  cpu          : usr=1.94%, sys=2.57%, ctx=31984, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,31970,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=976MiB/s (1024MB/s), 976MiB/s-976MiB/s (1024MB/s-1024MB/s), io=9764MiB (10.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.5MiB/s (13.1MB/s), 12.5MiB/s-12.5MiB/s (13.1MB/s-13.1MB/s), io=125MiB (131MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=0/84367, sectors=0/2550104, merge=0/124909, ticks=0/173133, in_queue=173135, util=44.37%
```
