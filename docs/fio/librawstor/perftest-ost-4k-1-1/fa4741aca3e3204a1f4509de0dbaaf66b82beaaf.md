[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-09 16:49:00

refs/heads/add/mds-membership-records

[fa4741a](https://github.com/rawstor/librawstor/commit/fa4741aca3e3204a1f4509de0dbaaf66b82beaaf)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17152: Wed Dec  9 16:48:06 2026
  read: IOPS=11.3k, BW=44.2MiB/s (46.4MB/s)(442MiB/10001msec)
    slat (nsec): min=3486, max=64891, avg=4626.86, stdev=1614.10
    clat (usec): min=63, max=1146, avg=82.51, stdev=14.26
     lat (usec): min=67, max=1153, avg=87.14, stdev=15.02
    clat percentiles (usec):
     |  1.00th=[   67],  5.00th=[   68], 10.00th=[   70], 20.00th=[   71],
     | 30.00th=[   72], 40.00th=[   74], 50.00th=[   78], 60.00th=[   88],
     | 70.00th=[   92], 80.00th=[   94], 90.00th=[   98], 95.00th=[  106],
     | 99.00th=[  122], 99.50th=[  125], 99.90th=[  141], 99.95th=[  151],
     | 99.99th=[  229]
   bw (  KiB/s): min=40288, max=50936, per=100.00%, avg=45294.60, stdev=3533.49, samples=20
   iops        : min=10072, max=12734, avg=11323.55, stdev=883.38, samples=20
  lat (usec)   : 100=92.06%, 250=7.93%, 500=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=21.36%, sys=27.85%, ctx=113193, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=113187,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17158: Wed Dec  9 16:48:06 2026
  write: IOPS=2157, BW=8628KiB/s (8835kB/s)(84.3MiB/10001msec); 0 zone resets
    slat (nsec): min=6833, max=87234, avg=9079.19, stdev=2338.96
    clat (usec): min=324, max=24191, avg=452.72, stdev=223.02
     lat (usec): min=332, max=24200, avg=461.80, stdev=223.08
    clat percentiles (usec):
     |  1.00th=[  347],  5.00th=[  359], 10.00th=[  371], 20.00th=[  388],
     | 30.00th=[  408], 40.00th=[  424], 50.00th=[  437], 60.00th=[  449],
     | 70.00th=[  461], 80.00th=[  478], 90.00th=[  510], 95.00th=[  562],
     | 99.00th=[  824], 99.50th=[ 1123], 99.90th=[ 2704], 99.95th=[ 2802],
     | 99.99th=[ 5473]
   bw (  KiB/s): min= 8176, max= 8993, per=100.00%, avg=8631.65, stdev=244.75, samples=20
   iops        : min= 2044, max= 2248, avg=2157.90, stdev=61.17, samples=20
  lat (usec)   : 500=87.71%, 750=10.84%, 1000=0.90%
  lat (msec)   : 2=0.21%, 4=0.32%, 10=0.01%, 50=0.01%
  cpu          : usr=5.61%, sys=6.18%, ctx=21574, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,21573,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=44.2MiB/s (46.4MB/s), 44.2MiB/s-44.2MiB/s (46.4MB/s-46.4MB/s), io=442MiB (464MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8628KiB/s (8835kB/s), 8628KiB/s-8628KiB/s (8835kB/s-8835kB/s), io=84.3MiB (88.4MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/55040, sectors=8/1289872, merge=0/83378, ticks=4/7599, in_queue=7604, util=27.41%
```
