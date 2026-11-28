[&lt; back](..)

# perftest-file-4k-2-1

2026-11-28 15:17:39

refs/heads/ref/mds-database

[c42dca2](https://github.com/rawstor/librawstor/commit/c42dca22311ccdacf33ffbb8cdd12f5e770efb61)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16755: Sat Nov 28 15:16:44 2026
  read: IOPS=691k, BW=2698MiB/s (2829MB/s)(26.4GiB/10001msec)
    slat (nsec): min=199, max=41307, avg=245.30, stdev=177.17
    clat (nsec): min=1988, max=86811, avg=2493.98, stdev=562.02
     lat (nsec): min=2221, max=87057, avg=2739.28, stdev=598.09
    clat percentiles (nsec):
     |  1.00th=[ 2224],  5.00th=[ 2288], 10.00th=[ 2320], 20.00th=[ 2352],
     | 30.00th=[ 2384], 40.00th=[ 2416], 50.00th=[ 2448], 60.00th=[ 2480],
     | 70.00th=[ 2512], 80.00th=[ 2576], 90.00th=[ 2640], 95.00th=[ 2672],
     | 99.00th=[ 2832], 99.50th=[ 3312], 99.90th=[11712], 99.95th=[12864],
     | 99.99th=[17536]
   bw (  MiB/s): min= 2688, max= 2709, per=100.00%, avg=2699.43, stdev= 5.79, samples=20
   iops        : min=688130, max=693568, avg=691053.65, stdev=1482.01, samples=20
  lat (usec)   : 2=0.01%, 4=99.65%, 10=0.08%, 20=0.27%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=44.70%, sys=55.29%, ctx=59, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=6908330,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16759: Sat Nov 28 15:16:44 2026
  write: IOPS=3665, BW=14.3MiB/s (15.0MB/s)(143MiB/10001msec); 0 zone resets
    slat (nsec): min=462, max=25570, avg=1594.14, stdev=2023.32
    clat (usec): min=268, max=10295, avg=542.91, stdev=175.62
     lat (usec): min=269, max=10296, avg=544.50, stdev=175.54
    clat percentiles (usec):
     |  1.00th=[  322],  5.00th=[  351], 10.00th=[  367], 20.00th=[  396],
     | 30.00th=[  429], 40.00th=[  469], 50.00th=[  506], 60.00th=[  545],
     | 70.00th=[  594], 80.00th=[  701], 90.00th=[  783], 95.00th=[  840],
     | 99.00th=[  963], 99.50th=[ 1004], 99.90th=[ 1156], 99.95th=[ 1385],
     | 99.99th=[ 1811]
   bw (  KiB/s): min=13552, max=15567, per=100.00%, avg=14668.00, stdev=509.85, samples=20
   iops        : min= 3388, max= 3891, avg=3666.90, stdev=127.44, samples=20
  lat (usec)   : 500=47.95%, 750=38.41%, 1000=13.07%
  lat (msec)   : 2=0.56%, 10=0.01%, 20=0.01%
  cpu          : usr=2.21%, sys=2.36%, ctx=35506, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,36662,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=2698MiB/s (2829MB/s), 2698MiB/s-2698MiB/s (2829MB/s-2829MB/s), io=26.4GiB (28.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.3MiB/s (15.0MB/s), 14.3MiB/s-14.3MiB/s (15.0MB/s-15.0MB/s), io=143MiB (150MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=0/86691, sectors=0/1897704, merge=0/127768, ticks=0/19607, in_queue=19607, util=40.50%
```
