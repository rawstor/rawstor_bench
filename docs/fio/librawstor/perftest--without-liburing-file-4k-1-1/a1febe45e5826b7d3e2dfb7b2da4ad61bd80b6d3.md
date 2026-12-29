[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-29 17:47:26

refs/heads/mds-pg/03-dbpool-ha

[a1febe4](https://github.com/rawstor/librawstor/commit/a1febe45e5826b7d3e2dfb7b2da4ad61bd80b6d3)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2585: Tue Dec 29 17:46:25 2026
  read: IOPS=237k, BW=926MiB/s (971MB/s)(9265MiB/10001msec)
    slat (nsec): min=1653, max=107601, avg=1746.57, stdev=517.73
    clat (nsec): min=1723, max=102501, avg=2193.77, stdev=605.30
     lat (nsec): min=3446, max=109835, avg=3940.34, stdev=830.75
    clat percentiles (nsec):
     |  1.00th=[ 1960],  5.00th=[ 2008], 10.00th=[ 2040], 20.00th=[ 2064],
     | 30.00th=[ 2096], 40.00th=[ 2128], 50.00th=[ 2128], 60.00th=[ 2160],
     | 70.00th=[ 2192], 80.00th=[ 2224], 90.00th=[ 2320], 95.00th=[ 2416],
     | 99.00th=[ 2960], 99.50th=[ 3760], 99.90th=[11584], 99.95th=[15680],
     | 99.99th=[20608]
   bw (  KiB/s): min=925656, max=958280, per=100.00%, avg=949214.45, stdev=8612.39, samples=20
   iops        : min=231414, max=239570, avg=237303.75, stdev=2153.16, samples=20
  lat (usec)   : 2=4.29%, 4=95.32%, 10=0.16%, 20=0.21%, 50=0.01%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=52.29%, sys=47.69%, ctx=262, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2371870,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2593: Tue Dec 29 17:46:25 2026
  write: IOPS=2604, BW=10.2MiB/s (10.7MB/s)(102MiB/10001msec); 0 zone resets
    slat (nsec): min=3146, max=41758, avg=4663.16, stdev=1334.34
    clat (usec): min=241, max=144490, avg=377.92, stdev=1159.20
     lat (usec): min=245, max=144506, avg=382.58, stdev=1159.34
    clat percentiles (usec):
     |  1.00th=[  262],  5.00th=[  273], 10.00th=[  285], 20.00th=[  302],
     | 30.00th=[  322], 40.00th=[  334], 50.00th=[  343], 60.00th=[  355],
     | 70.00th=[  367], 80.00th=[  383], 90.00th=[  416], 95.00th=[  474],
     | 99.00th=[  799], 99.50th=[ 1762], 99.90th=[ 2573], 99.95th=[ 3425],
     | 99.99th=[62653]
   bw (  KiB/s): min= 5795, max=11240, per=100.00%, avg=10422.15, stdev=1373.47, samples=20
   iops        : min= 1448, max= 2810, avg=2605.45, stdev=343.48, samples=20
  lat (usec)   : 250=0.13%, 500=95.85%, 750=2.93%, 1000=0.31%
  lat (msec)   : 2=0.40%, 4=0.35%, 10=0.01%, 20=0.01%, 50=0.01%
  lat (msec)   : 100=0.01%, 250=0.01%
  cpu          : usr=3.55%, sys=2.55%, ctx=26059, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,26048,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=926MiB/s (971MB/s), 926MiB/s-926MiB/s (971MB/s-971MB/s), io=9265MiB (9715MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.2MiB/s (10.7MB/s), 10.2MiB/s-10.2MiB/s (10.7MB/s-10.7MB/s), io=102MiB (107MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=2/67164, sectors=16/1935776, merge=0/101772, ticks=146/14276, in_queue=14426, util=35.17%
```
