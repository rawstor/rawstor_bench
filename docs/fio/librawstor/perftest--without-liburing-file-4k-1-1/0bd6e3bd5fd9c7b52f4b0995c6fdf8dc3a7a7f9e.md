[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-27 18:41:47

refs/heads/add/rawrdma-plugin

[0bd6e3b](https://github.com/rawstor/librawstor/commit/0bd6e3bd5fd9c7b52f4b0995c6fdf8dc3a7a7f9e)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18404: Sun Dec 27 18:40:48 2026
  read: IOPS=249k, BW=972MiB/s (1019MB/s)(9719MiB/10001msec)
    slat (nsec): min=1553, max=77195, avg=1657.95, stdev=435.82
    clat (nsec): min=1693, max=52889, avg=2103.25, stdev=514.60
     lat (nsec): min=3296, max=83186, avg=3761.20, stdev=694.72
    clat percentiles (nsec):
     |  1.00th=[ 1816],  5.00th=[ 1912], 10.00th=[ 1944], 20.00th=[ 1992],
     | 30.00th=[ 2008], 40.00th=[ 2040], 50.00th=[ 2064], 60.00th=[ 2096],
     | 70.00th=[ 2128], 80.00th=[ 2160], 90.00th=[ 2192], 95.00th=[ 2288],
     | 99.00th=[ 2896], 99.50th=[ 3504], 99.90th=[11200], 99.95th=[11584],
     | 99.99th=[18560]
   bw (  KiB/s): min=979904, max=1005888, per=100.00%, avg=995778.50, stdev=8603.44, samples=20
   iops        : min=244978, max=251472, avg=248944.65, stdev=2150.81, samples=20
  lat (usec)   : 2=24.42%, 4=75.25%, 10=0.12%, 20=0.21%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=51.42%, sys=48.56%, ctx=54, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2488116,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18417: Sun Dec 27 18:40:48 2026
  write: IOPS=2772, BW=10.8MiB/s (11.4MB/s)(108MiB/10001msec); 0 zone resets
    slat (nsec): min=2986, max=28013, avg=4556.58, stdev=1341.41
    clat (usec): min=247, max=7181, avg=354.72, stdev=136.34
     lat (usec): min=251, max=7186, avg=359.27, stdev=136.37
    clat percentiles (usec):
     |  1.00th=[  262],  5.00th=[  273], 10.00th=[  277], 20.00th=[  293],
     | 30.00th=[  318], 40.00th=[  330], 50.00th=[  343], 60.00th=[  355],
     | 70.00th=[  367], 80.00th=[  388], 90.00th=[  420], 95.00th=[  457],
     | 99.00th=[  652], 99.50th=[  824], 99.90th=[ 1811], 99.95th=[ 2835],
     | 99.99th=[ 6456]
   bw (  KiB/s): min=10464, max=11616, per=100.00%, avg=11094.75, stdev=345.04, samples=20
   iops        : min= 2616, max= 2904, avg=2773.60, stdev=86.25, samples=20
  lat (usec)   : 250=0.02%, 500=96.95%, 750=2.41%, 1000=0.23%
  lat (msec)   : 2=0.32%, 4=0.05%, 10=0.03%
  cpu          : usr=3.65%, sys=2.80%, ctx=27734, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,27728,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=972MiB/s (1019MB/s), 972MiB/s-972MiB/s (1019MB/s-1019MB/s), io=9719MiB (10.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.8MiB/s (11.4MB/s), 10.8MiB/s-10.8MiB/s (11.4MB/s-11.4MB/s), io=108MiB (114MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/70871, sectors=0/1464296, merge=0/107169, ticks=0/9107, in_queue=9108, util=34.68%
```
