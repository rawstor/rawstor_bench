[&lt; back](..)

# perftest-file-4k-1-1

2026-12-09 17:42:22

refs/heads/add/raw-logstore

[eb9c6df](https://github.com/rawstor/librawstor/commit/eb9c6dfcbd1742acc969abe22714dbeb036ebd36)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17762: Wed Dec  9 17:41:43 2026
  read: IOPS=374k, BW=1461MiB/s (1532MB/s)(14.3GiB/10001msec)
    slat (nsec): min=300, max=67215, avg=343.24, stdev=205.95
    clat (nsec): min=1723, max=61071, avg=2086.19, stdev=509.26
     lat (nsec): min=2053, max=72856, avg=2429.42, stdev=556.53
    clat percentiles (nsec):
     |  1.00th=[ 1896],  5.00th=[ 1928], 10.00th=[ 1944], 20.00th=[ 1976],
     | 30.00th=[ 2008], 40.00th=[ 2024], 50.00th=[ 2040], 60.00th=[ 2064],
     | 70.00th=[ 2096], 80.00th=[ 2128], 90.00th=[ 2160], 95.00th=[ 2256],
     | 99.00th=[ 2928], 99.50th=[ 3408], 99.90th=[11072], 99.95th=[11456],
     | 99.99th=[18560]
   bw (  MiB/s): min= 1431, max= 1477, per=100.00%, avg=1462.26, stdev=11.68, samples=20
   iops        : min=366544, max=378184, avg=374337.95, stdev=2989.74, samples=20
  lat (usec)   : 2=28.00%, 4=71.69%, 10=0.10%, 20=0.20%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=37.61%, sys=62.37%, ctx=62, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3741332,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17764: Wed Dec  9 17:41:43 2026
  write: IOPS=2769, BW=10.8MiB/s (11.3MB/s)(108MiB/10001msec); 0 zone resets
    slat (nsec): min=1222, max=23714, avg=2371.49, stdev=902.95
    clat (usec): min=236, max=13391, avg=357.28, stdev=201.06
     lat (usec): min=238, max=13394, avg=359.65, stdev=201.08
    clat percentiles (usec):
     |  1.00th=[  251],  5.00th=[  265], 10.00th=[  273], 20.00th=[  293],
     | 30.00th=[  310], 40.00th=[  326], 50.00th=[  338], 60.00th=[  355],
     | 70.00th=[  371], 80.00th=[  388], 90.00th=[  424], 95.00th=[  469],
     | 99.00th=[  685], 99.50th=[  857], 99.90th=[ 2704], 99.95th=[ 3032],
     | 99.99th=[11338]
   bw (  KiB/s): min=10248, max=11992, per=100.00%, avg=11084.15, stdev=497.99, samples=20
   iops        : min= 2562, max= 2998, avg=2771.00, stdev=124.48, samples=20
  lat (usec)   : 250=0.89%, 500=95.27%, 750=3.15%, 1000=0.30%
  lat (msec)   : 2=0.12%, 4=0.25%, 10=0.01%, 20=0.01%
  cpu          : usr=2.17%, sys=2.62%, ctx=27702, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,27701,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1461MiB/s (1532MB/s), 1461MiB/s-1461MiB/s (1532MB/s-1532MB/s), io=14.3GiB (15.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.8MiB/s (11.3MB/s), 10.8MiB/s-10.8MiB/s (11.3MB/s-11.3MB/s), io=108MiB (113MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/70425, sectors=8/1629072, merge=0/106517, ticks=1/9488, in_queue=9490, util=35.79%
```
