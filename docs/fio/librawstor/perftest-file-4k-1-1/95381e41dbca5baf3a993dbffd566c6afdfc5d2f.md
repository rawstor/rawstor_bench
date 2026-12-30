[&lt; back](..)

# perftest-file-4k-1-1

2026-12-30 11:19:13

refs/heads/add/exclusive-writer

[95381e4](https://github.com/rawstor/librawstor/commit/95381e41dbca5baf3a993dbffd566c6afdfc5d2f)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2855: Wed Dec 30 11:18:02 2026
  read: IOPS=320k, BW=1251MiB/s (1312MB/s)(12.2GiB/10001msec)
    slat (nsec): min=420, max=51165, avg=513.01, stdev=238.90
    clat (nsec): min=1772, max=74049, avg=2383.48, stdev=503.23
     lat (nsec): min=2233, max=74540, avg=2896.49, stdev=562.37
    clat percentiles (nsec):
     |  1.00th=[ 2064],  5.00th=[ 2128], 10.00th=[ 2192], 20.00th=[ 2256],
     | 30.00th=[ 2288], 40.00th=[ 2320], 50.00th=[ 2352], 60.00th=[ 2384],
     | 70.00th=[ 2416], 80.00th=[ 2480], 90.00th=[ 2544], 95.00th=[ 2608],
     | 99.00th=[ 2832], 99.50th=[ 3120], 99.90th=[11072], 99.95th=[11968],
     | 99.99th=[16768]
   bw (  MiB/s): min= 1225, max= 1280, per=100.00%, avg=1251.82, stdev=15.31, samples=20
   iops        : min=313704, max=327850, avg=320466.50, stdev=3919.63, samples=20
  lat (usec)   : 2=0.28%, 4=99.45%, 10=0.05%, 20=0.23%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=38.94%, sys=61.04%, ctx=75, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3202923,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2860: Wed Dec 30 11:18:02 2026
  write: IOPS=1674, BW=6699KiB/s (6860kB/s)(65.4MiB/10001msec); 0 zone resets
    slat (nsec): min=571, max=22032, avg=1346.05, stdev=827.41
    clat (usec): min=180, max=486370, avg=595.06, stdev=7122.73
     lat (usec): min=181, max=486376, avg=596.41, stdev=7122.82
    clat percentiles (usec):
     |  1.00th=[   202],  5.00th=[   217], 10.00th=[   231], 20.00th=[   251],
     | 30.00th=[   269], 40.00th=[   281], 50.00th=[   289], 60.00th=[   302],
     | 70.00th=[   314], 80.00th=[   326], 90.00th=[   363], 95.00th=[   586],
     | 99.00th=[  3687], 99.50th=[  8029], 99.90th=[ 33817], 99.95th=[139461],
     | 99.99th=[421528]
   bw (  KiB/s): min=   32, max=12384, per=100.00%, avg=6700.65, stdev=4373.83, samples=20
   iops        : min=    8, max= 3096, avg=1675.10, stdev=1093.46, samples=20
  lat (usec)   : 250=18.96%, 500=75.24%, 750=1.56%, 1000=0.60%
  lat (msec)   : 2=1.83%, 4=0.91%, 10=0.48%, 20=0.28%, 50=0.07%
  lat (msec)   : 100=0.01%, 250=0.03%, 500=0.03%
  cpu          : usr=0.68%, sys=1.13%, ctx=16749, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,16749,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1251MiB/s (1312MB/s), 1251MiB/s-1251MiB/s (1312MB/s-1312MB/s), io=12.2GiB (13.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=6699KiB/s (6860kB/s), 6699KiB/s-6699KiB/s (6860kB/s-6860kB/s), io=65.4MiB (68.6MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=0/40444, sectors=0/1589424, merge=0/58931, ticks=0/108218, in_queue=108269, util=54.48%
```
