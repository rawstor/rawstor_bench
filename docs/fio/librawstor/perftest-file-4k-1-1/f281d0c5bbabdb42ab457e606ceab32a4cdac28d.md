[&lt; back](..)

# perftest-file-4k-1-1

2026-12-23 09:18:47

refs/heads/add/migrate-versions

[f281d0c](https://github.com/rawstor/librawstor/commit/f281d0c5bbabdb42ab457e606ceab32a4cdac28d)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16714: Wed Dec 23 09:17:42 2026
  read: IOPS=336k, BW=1314MiB/s (1378MB/s)(12.8GiB/10001msec)
    slat (nsec): min=390, max=101112, avg=487.72, stdev=245.76
    clat (nsec): min=1752, max=101752, avg=2278.01, stdev=562.06
     lat (nsec): min=2213, max=109624, avg=2765.73, stdev=618.96
    clat percentiles (nsec):
     |  1.00th=[ 1960],  5.00th=[ 2064], 10.00th=[ 2096], 20.00th=[ 2160],
     | 30.00th=[ 2192], 40.00th=[ 2224], 50.00th=[ 2256], 60.00th=[ 2288],
     | 70.00th=[ 2320], 80.00th=[ 2352], 90.00th=[ 2416], 95.00th=[ 2480],
     | 99.00th=[ 2704], 99.50th=[ 2960], 99.90th=[10432], 99.95th=[11456],
     | 99.99th=[17536]
   bw (  MiB/s): min= 1264, max= 1325, per=100.00%, avg=1314.91, stdev=13.32, samples=20
   iops        : min=323788, max=339270, avg=336616.95, stdev=3410.43, samples=20
  lat (usec)   : 2=1.65%, 4=98.07%, 10=0.11%, 20=0.17%, 50=0.01%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=38.27%, sys=61.71%, ctx=66, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3364381,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16718: Wed Dec 23 09:17:42 2026
  write: IOPS=1492, BW=5969KiB/s (6113kB/s)(58.4MiB/10017msec); 0 zone resets
    slat (nsec): min=520, max=31097, avg=1197.32, stdev=843.85
    clat (usec): min=186, max=336240, avg=668.22, stdev=6112.43
     lat (usec): min=187, max=336241, avg=669.42, stdev=6112.50
    clat percentiles (usec):
     |  1.00th=[   204],  5.00th=[   217], 10.00th=[   229], 20.00th=[   253],
     | 30.00th=[   265], 40.00th=[   273], 50.00th=[   281], 60.00th=[   293],
     | 70.00th=[   306], 80.00th=[   326], 90.00th=[   367], 95.00th=[   449],
     | 99.00th=[  3195], 99.50th=[ 13304], 99.90th=[ 93848], 99.95th=[137364],
     | 99.99th=[227541]
   bw (  KiB/s): min=  984, max=14364, per=100.00%, avg=5982.20, stdev=4157.39, samples=20
   iops        : min=  246, max= 3591, avg=1495.50, stdev=1039.38, samples=20
  lat (usec)   : 250=18.48%, 500=77.46%, 750=1.57%, 1000=0.51%
  lat (msec)   : 2=0.84%, 4=0.22%, 10=0.37%, 20=0.16%, 50=0.15%
  lat (msec)   : 100=0.15%, 250=0.09%, 500=0.01%
  cpu          : usr=0.63%, sys=0.90%, ctx=14949, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,14949,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1314MiB/s (1378MB/s), 1314MiB/s-1314MiB/s (1378MB/s-1378MB/s), io=12.8GiB (13.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=5969KiB/s (6113kB/s), 5969KiB/s-5969KiB/s (6113kB/s-6113kB/s), io=58.4MiB (61.2MB), run=10017-10017msec

Disk stats (read/write):
  nvme0n1: ios=1/34036, sectors=8/918336, merge=0/50894, ticks=0/32230, in_queue=32232, util=46.50%
```
