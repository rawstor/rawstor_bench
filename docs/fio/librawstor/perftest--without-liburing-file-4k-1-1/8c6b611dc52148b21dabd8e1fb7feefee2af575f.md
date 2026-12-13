[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-13 22:57:02

refs/heads/add/mds-resize-operation

[8c6b611](https://github.com/rawstor/librawstor/commit/8c6b611dc52148b21dabd8e1fb7feefee2af575f)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17267: Sun Dec 13 22:55:23 2026
  read: IOPS=309k, BW=1208MiB/s (1267MB/s)(11.8GiB/10001msec)
    slat (nsec): min=440, max=41628, avg=557.36, stdev=248.78
    clat (nsec): min=1743, max=63600, avg=2423.99, stdev=555.56
     lat (nsec): min=2245, max=64141, avg=2981.35, stdev=626.17
    clat percentiles (nsec):
     |  1.00th=[ 1960],  5.00th=[ 2008], 10.00th=[ 2040], 20.00th=[ 2160],
     | 30.00th=[ 2384], 40.00th=[ 2416], 50.00th=[ 2448], 60.00th=[ 2480],
     | 70.00th=[ 2480], 80.00th=[ 2512], 90.00th=[ 2576], 95.00th=[ 2672],
     | 99.00th=[ 3280], 99.50th=[ 4016], 99.90th=[11456], 99.95th=[11712],
     | 99.99th=[17536]
   bw (  MiB/s): min= 1175, max= 1219, per=100.00%, avg=1209.01, stdev=10.08, samples=20
   iops        : min=300927, max=312106, avg=309506.45, stdev=2580.40, samples=20
  lat (usec)   : 2=3.82%, 4=95.67%, 10=0.27%, 20=0.24%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=55.61%, sys=44.37%, ctx=59, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3093380,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17272: Sun Dec 13 22:55:23 2026
  write: IOPS=2942, BW=11.5MiB/s (12.1MB/s)(115MiB/10001msec); 0 zone resets
    slat (nsec): min=1383, max=27091, avg=2695.78, stdev=1005.28
    clat (usec): min=216, max=17294, avg=335.61, stdev=233.93
     lat (usec): min=217, max=17297, avg=338.31, stdev=233.94
    clat percentiles (usec):
     |  1.00th=[  233],  5.00th=[  247], 10.00th=[  258], 20.00th=[  273],
     | 30.00th=[  293], 40.00th=[  302], 50.00th=[  314], 60.00th=[  326],
     | 70.00th=[  343], 80.00th=[  363], 90.00th=[  400], 95.00th=[  449],
     | 99.00th=[  644], 99.50th=[  791], 99.90th=[ 2900], 99.95th=[ 5407],
     | 99.99th=[11469]
   bw (  KiB/s): min=11102, max=12512, per=100.00%, avg=11775.65, stdev=380.92, samples=20
   iops        : min= 2775, max= 3128, avg=2943.80, stdev=95.36, samples=20
  lat (usec)   : 250=6.17%, 500=90.80%, 750=2.45%, 1000=0.23%
  lat (msec)   : 2=0.08%, 4=0.21%, 10=0.04%, 20=0.01%
  cpu          : usr=3.20%, sys=10.33%, ctx=59100, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,29430,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1208MiB/s (1267MB/s), 1208MiB/s-1208MiB/s (1267MB/s-1267MB/s), io=11.8GiB (12.7GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.5MiB/s (12.1MB/s), 11.5MiB/s-11.5MiB/s (12.1MB/s-12.1MB/s), io=115MiB (121MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/75249, sectors=0/1721584, merge=0/113687, ticks=0/10093, in_queue=10094, util=37.70%
```
