[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-10 19:12:26

refs/heads/add/raw-logstore

[f5c4eb2](https://github.com/rawstor/librawstor/commit/f5c4eb2d6bf00d8ccfac70edb7dadee1ab106ea6)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17203: Thu Dec 10 19:11:58 2026
  read: IOPS=296k, BW=1155MiB/s (1211MB/s)(11.3GiB/10001msec)
    slat (nsec): min=310, max=42254, avg=433.73, stdev=218.79
    clat (nsec): min=1873, max=57526, avg=2729.14, stdev=562.34
     lat (nsec): min=2233, max=57977, avg=3162.87, stdev=611.84
    clat percentiles (nsec):
     |  1.00th=[ 2224],  5.00th=[ 2320], 10.00th=[ 2416], 20.00th=[ 2512],
     | 30.00th=[ 2640], 40.00th=[ 2672], 50.00th=[ 2736], 60.00th=[ 2768],
     | 70.00th=[ 2800], 80.00th=[ 2864], 90.00th=[ 2928], 95.00th=[ 2992],
     | 99.00th=[ 3376], 99.50th=[ 3632], 99.90th=[11584], 99.95th=[12608],
     | 99.99th=[17792]
   bw (  MiB/s): min= 1144, max= 1171, per=100.00%, avg=1156.07, stdev= 8.85, samples=20
   iops        : min=292961, max=299789, avg=295952.75, stdev=2265.73, samples=20
  lat (usec)   : 2=0.04%, 4=99.62%, 10=0.07%, 20=0.27%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=43.60%, sys=56.38%, ctx=69, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2957825,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17205: Thu Dec 10 19:11:58 2026
  write: IOPS=1895, BW=7584KiB/s (7766kB/s)(74.1MiB/10001msec); 0 zone resets
    slat (nsec): min=550, max=28924, avg=1478.48, stdev=948.04
    clat (usec): min=170, max=137432, avg=525.14, stdev=4173.85
     lat (usec): min=172, max=137432, avg=526.62, stdev=4173.90
    clat percentiles (usec):
     |  1.00th=[   190],  5.00th=[   200], 10.00th=[   210], 20.00th=[   235],
     | 30.00th=[   247], 40.00th=[   258], 50.00th=[   265], 60.00th=[   273],
     | 70.00th=[   289], 80.00th=[   310], 90.00th=[   367], 95.00th=[   461],
     | 99.00th=[  1352], 99.50th=[  5604], 99.90th=[ 84411], 99.95th=[ 99091],
     | 99.99th=[109577]
   bw (  KiB/s): min= 1248, max=14520, per=100.00%, avg=7586.70, stdev=4773.80, samples=20
   iops        : min=  312, max= 3630, avg=1896.60, stdev=1193.40, samples=20
  lat (usec)   : 250=32.75%, 500=62.96%, 750=1.85%, 1000=0.88%
  lat (msec)   : 2=0.75%, 4=0.22%, 10=0.20%, 20=0.14%, 50=0.02%
  lat (msec)   : 100=0.18%, 250=0.04%
  cpu          : usr=0.97%, sys=4.30%, ctx=38002, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,18961,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1155MiB/s (1211MB/s), 1155MiB/s-1155MiB/s (1211MB/s-1211MB/s), io=11.3GiB (12.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=7584KiB/s (7766kB/s), 7584KiB/s-7584KiB/s (7766kB/s-7766kB/s), io=74.1MiB (77.7MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/42161, sectors=16/1046800, merge=0/63337, ticks=3/32222, in_queue=32246, util=46.73%
```
