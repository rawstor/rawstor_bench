[&lt; back](..)

# perftest-file-4k-1-1

2026-12-10 12:33:26

refs/heads/code-coverage-agent/fix-188633334-911583424-134481b2-0f96-4fd1-aefa-790962ba3f62

[c2927cd](https://github.com/rawstor/librawstor/commit/c2927cdfcaea03dec45c6b954eb6e9fb66dbfdf0)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16958: Thu Dec 10 12:31:58 2026
  read: IOPS=544k, BW=2124MiB/s (2227MB/s)(20.7GiB/10001msec)
    slat (nsec): min=275, max=137199, avg=363.28, stdev=256.63
    clat (nsec): min=851, max=555101, avg=1286.98, stdev=545.24
     lat (nsec): min=1166, max=556212, avg=1650.26, stdev=622.22
    clat percentiles (nsec):
     |  1.00th=[ 1064],  5.00th=[ 1112], 10.00th=[ 1144], 20.00th=[ 1176],
     | 30.00th=[ 1208], 40.00th=[ 1240], 50.00th=[ 1256], 60.00th=[ 1288],
     | 70.00th=[ 1304], 80.00th=[ 1352], 90.00th=[ 1400], 95.00th=[ 1448],
     | 99.00th=[ 1624], 99.50th=[ 1992], 99.90th=[10176], 99.95th=[11072],
     | 99.99th=[18048]
   bw (  MiB/s): min= 2017, max= 2172, per=100.00%, avg=2125.01, stdev=38.63, samples=20
   iops        : min=516454, max=556128, avg=544002.60, stdev=9889.43, samples=20
  lat (nsec)   : 1000=0.02%
  lat (usec)   : 2=99.48%, 4=0.31%, 10=0.07%, 20=0.12%, 50=0.01%
  lat (usec)   : 100=0.01%, 500=0.01%, 750=0.01%
  cpu          : usr=46.51%, sys=53.47%, ctx=62, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5437838,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16963: Thu Dec 10 12:31:58 2026
  write: IOPS=2518, BW=9.84MiB/s (10.3MB/s)(98.4MiB/10001msec); 0 zone resets
    slat (nsec): min=922, max=20874, avg=1299.72, stdev=877.86
    clat (usec): min=275, max=14091, avg=395.32, stdev=102.87
     lat (usec): min=277, max=14093, avg=396.62, stdev=102.88
    clat percentiles (usec):
     |  1.00th=[  306],  5.00th=[  322], 10.00th=[  334], 20.00th=[  355],
     | 30.00th=[  367], 40.00th=[  379], 50.00th=[  392], 60.00th=[  400],
     | 70.00th=[  412], 80.00th=[  429], 90.00th=[  453], 95.00th=[  478],
     | 99.00th=[  545], 99.50th=[  611], 99.90th=[  799], 99.95th=[  922],
     | 99.99th=[ 1926]
   bw (  KiB/s): min= 9787, max=10368, per=100.00%, avg=10076.15, stdev=177.78, samples=20
   iops        : min= 2446, max= 2592, avg=2519.00, stdev=44.51, samples=20
  lat (usec)   : 500=97.20%, 750=2.66%, 1000=0.09%
  lat (msec)   : 2=0.03%, 4=0.01%, 20=0.01%
  cpu          : usr=1.59%, sys=1.23%, ctx=25335, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,25185,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=2124MiB/s (2227MB/s), 2124MiB/s-2124MiB/s (2227MB/s-2227MB/s), io=20.7GiB (22.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9.84MiB/s (10.3MB/s), 9.84MiB/s-9.84MiB/s (10.3MB/s-10.3MB/s), io=98.4MiB (103MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/64469, sectors=16/1467168, merge=0/97119, ticks=3/31512, in_queue=31517, util=39.39%
```
