[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-20 10:44:37

refs/heads/add/object-migrate

[bec7f9a](https://github.com/rawstor/librawstor/commit/bec7f9af39af1a1d1c0d5d182ba30eadfbc58aba)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16876: Sun Dec 20 10:43:54 2026
  read: IOPS=9677, BW=37.8MiB/s (39.6MB/s)(378MiB/10001msec)
    slat (nsec): min=4509, max=41077, avg=5887.52, stdev=1860.92
    clat (usec): min=74, max=713, avg=96.08, stdev=15.14
     lat (usec): min=79, max=720, avg=101.97, stdev=15.79
    clat percentiles (usec):
     |  1.00th=[   78],  5.00th=[   80], 10.00th=[   81], 20.00th=[   82],
     | 30.00th=[   84], 40.00th=[   87], 50.00th=[   92], 60.00th=[  103],
     | 70.00th=[  108], 80.00th=[  110], 90.00th=[  115], 95.00th=[  123],
     | 99.00th=[  137], 99.50th=[  141], 99.90th=[  151], 99.95th=[  155],
     | 99.99th=[  172]
   bw (  KiB/s): min=36296, max=41736, per=100.00%, avg=38730.90, stdev=1384.39, samples=20
   iops        : min= 9074, max=10434, avg=9682.60, stdev=346.11, samples=20
  lat (usec)   : 100=57.46%, 250=42.54%, 500=0.01%, 750=0.01%
  cpu          : usr=21.20%, sys=25.11%, ctx=96794, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=96783,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16880: Sun Dec 20 10:43:54 2026
  write: IOPS=2021, BW=8086KiB/s (8280kB/s)(79.0MiB/10001msec); 0 zone resets
    slat (nsec): min=7133, max=49413, avg=9189.94, stdev=2243.55
    clat (usec): min=329, max=9463, avg=483.74, stdev=309.12
     lat (usec): min=338, max=9474, avg=492.93, stdev=309.16
    clat percentiles (usec):
     |  1.00th=[  351],  5.00th=[  367], 10.00th=[  379], 20.00th=[  400],
     | 30.00th=[  420], 40.00th=[  433], 50.00th=[  449], 60.00th=[  461],
     | 70.00th=[  482], 80.00th=[  502], 90.00th=[  545], 95.00th=[  619],
     | 99.00th=[ 1037], 99.50th=[ 2540], 99.90th=[ 5669], 99.95th=[ 6259],
     | 99.99th=[ 8029]
   bw (  KiB/s): min= 7334, max= 8569, per=100.00%, avg=8089.15, stdev=336.70, samples=20
   iops        : min= 1833, max= 2142, avg=2022.25, stdev=84.22, samples=20
  lat (usec)   : 500=79.05%, 750=18.62%, 1000=1.22%
  lat (msec)   : 2=0.56%, 4=0.36%, 10=0.19%
  cpu          : usr=5.58%, sys=5.88%, ctx=20219, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20216,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=37.8MiB/s (39.6MB/s), 37.8MiB/s-37.8MiB/s (39.6MB/s-39.6MB/s), io=378MiB (396MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8086KiB/s (8280kB/s), 8086KiB/s-8086KiB/s (8280kB/s-8280kB/s), io=79.0MiB (82.8MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/51284, sectors=0/1267272, merge=0/77632, ticks=0/7983, in_queue=7983, util=28.95%
```
