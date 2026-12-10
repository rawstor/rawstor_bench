[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-10 12:33:25

refs/heads/code-coverage-agent/fix-188633334-911583424-134481b2-0f96-4fd1-aefa-790962ba3f62

[c2927cd](https://github.com/rawstor/librawstor/commit/c2927cdfcaea03dec45c6b954eb6e9fb66dbfdf0)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17214: Thu Dec 10 12:31:56 2026
  read: IOPS=304k, BW=1189MiB/s (1247MB/s)(11.6GiB/10001msec)
    slat (nsec): min=441, max=44102, avg=558.18, stdev=253.68
    clat (nsec): min=1803, max=51156, avg=2474.21, stdev=567.50
     lat (nsec): min=2274, max=51717, avg=3032.39, stdev=637.02
    clat percentiles (nsec):
     |  1.00th=[ 1976],  5.00th=[ 2064], 10.00th=[ 2096], 20.00th=[ 2192],
     | 30.00th=[ 2416], 40.00th=[ 2480], 50.00th=[ 2512], 60.00th=[ 2512],
     | 70.00th=[ 2544], 80.00th=[ 2576], 90.00th=[ 2640], 95.00th=[ 2736],
     | 99.00th=[ 2992], 99.50th=[ 3888], 99.90th=[11456], 99.95th=[11968],
     | 99.99th=[18048]
   bw (  MiB/s): min= 1170, max= 1206, per=100.00%, avg=1190.17, stdev= 9.67, samples=20
   iops        : min=299775, max=308882, avg=304682.40, stdev=2475.74, samples=20
  lat (usec)   : 2=1.61%, 4=97.92%, 10=0.21%, 20=0.25%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=55.49%, sys=44.50%, ctx=66, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3045181,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17218: Thu Dec 10 12:31:56 2026
  write: IOPS=3187, BW=12.5MiB/s (13.1MB/s)(125MiB/10001msec); 0 zone resets
    slat (nsec): min=1453, max=22382, avg=2622.22, stdev=974.78
    clat (usec): min=184, max=7079, avg=309.73, stdev=145.71
     lat (usec): min=186, max=7096, avg=312.35, stdev=145.75
    clat percentiles (usec):
     |  1.00th=[  200],  5.00th=[  229], 10.00th=[  241], 20.00th=[  255],
     | 30.00th=[  273], 40.00th=[  285], 50.00th=[  293], 60.00th=[  302],
     | 70.00th=[  314], 80.00th=[  334], 90.00th=[  367], 95.00th=[  420],
     | 99.00th=[  701], 99.50th=[ 1074], 99.90th=[ 2114], 99.95th=[ 2933],
     | 99.99th=[ 4686]
   bw (  KiB/s): min=12216, max=13488, per=100.00%, avg=12755.65, stdev=419.63, samples=20
   iops        : min= 3054, max= 3372, avg=3188.90, stdev=104.90, samples=20
  lat (usec)   : 250=17.34%, 500=80.17%, 750=1.64%, 1000=0.32%
  lat (msec)   : 2=0.42%, 4=0.09%, 10=0.03%
  cpu          : usr=3.01%, sys=11.36%, ctx=64119, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,31882,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1189MiB/s (1247MB/s), 1189MiB/s-1189MiB/s (1247MB/s-1247MB/s), io=11.6GiB (12.5GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.5MiB/s (13.1MB/s), 12.5MiB/s-12.5MiB/s (13.1MB/s-13.1MB/s), io=125MiB (131MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/80719, sectors=8/1820008, merge=0/121815, ticks=1/9883, in_queue=9886, util=36.99%
```
