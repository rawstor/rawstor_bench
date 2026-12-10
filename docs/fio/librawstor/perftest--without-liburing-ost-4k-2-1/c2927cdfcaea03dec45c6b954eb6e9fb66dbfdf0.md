[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-10 12:33:26

refs/heads/code-coverage-agent/fix-188633334-911583424-134481b2-0f96-4fd1-aefa-790962ba3f62

[c2927cd](https://github.com/rawstor/librawstor/commit/c2927cdfcaea03dec45c6b954eb6e9fb66dbfdf0)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17222: Thu Dec 10 12:32:00 2026
  read: IOPS=19.1k, BW=74.6MiB/s (78.2MB/s)(746MiB/10001msec)
    slat (nsec): min=651, max=68117, avg=4914.11, stdev=2258.40
    clat (usec): min=41, max=2584, avg=98.73, stdev=28.81
     lat (usec): min=45, max=2591, avg=103.65, stdev=29.47
    clat percentiles (usec):
     |  1.00th=[   55],  5.00th=[   64], 10.00th=[   70], 20.00th=[   80],
     | 30.00th=[   86], 40.00th=[   92], 50.00th=[   98], 60.00th=[  103],
     | 70.00th=[  111], 80.00th=[  118], 90.00th=[  128], 95.00th=[  137],
     | 99.00th=[  157], 99.50th=[  165], 99.90th=[  190], 99.95th=[  219],
     | 99.99th=[  947]
   bw (  KiB/s): min=65464, max=87360, per=100.00%, avg=76398.55, stdev=5224.42, samples=20
   iops        : min=16366, max=21840, avg=19099.55, stdev=1306.12, samples=20
  lat (usec)   : 50=0.39%, 100=53.99%, 250=45.59%, 500=0.02%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=34.56%, sys=36.81%, ctx=108771, majf=0, minf=45
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=190911,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17226: Thu Dec 10 12:32:00 2026
  write: IOPS=3432, BW=13.4MiB/s (14.1MB/s)(134MiB/10001msec); 0 zone resets
    slat (nsec): min=892, max=143779, avg=9676.43, stdev=4169.38
    clat (usec): min=330, max=5655, avg=571.20, stdev=221.47
     lat (usec): min=339, max=5668, avg=580.87, stdev=221.14
    clat percentiles (usec):
     |  1.00th=[  371],  5.00th=[  396], 10.00th=[  412], 20.00th=[  437],
     | 30.00th=[  457], 40.00th=[  478], 50.00th=[  502], 60.00th=[  537],
     | 70.00th=[  627], 80.00th=[  717], 90.00th=[  783], 95.00th=[  848],
     | 99.00th=[ 1123], 99.50th=[ 2057], 99.90th=[ 2769], 99.95th=[ 3195],
     | 99.99th=[ 5080]
   bw (  KiB/s): min=13146, max=14244, per=100.00%, avg=13734.95, stdev=323.46, samples=20
   iops        : min= 3286, max= 3561, avg=3433.65, stdev=80.92, samples=20
  lat (usec)   : 500=48.77%, 750=36.71%, 1000=12.90%
  lat (msec)   : 2=1.10%, 4=0.49%, 10=0.03%
  cpu          : usr=9.23%, sys=10.31%, ctx=28736, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,34325,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=74.6MiB/s (78.2MB/s), 74.6MiB/s-74.6MiB/s (78.2MB/s-78.2MB/s), io=746MiB (782MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=13.4MiB/s (14.1MB/s), 13.4MiB/s-13.4MiB/s (14.1MB/s-14.1MB/s), io=134MiB (141MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/83299, sectors=0/1933808, merge=0/134435, ticks=0/11376, in_queue=11376, util=29.47%
```
