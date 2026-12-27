[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-27 01:00:33

refs/heads/fix/reconstruct-versions

[eecbee3](https://github.com/rawstor/librawstor/commit/eecbee3c3c5eab87644f18a44aed12b515b9bbc1)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16724: Sun Dec 27 00:43:43 2026
  read: IOPS=273k, BW=1065MiB/s (1117MB/s)(10.4GiB/10001msec)
    slat (nsec): min=1302, max=81641, avg=1563.83, stdev=393.39
    clat (nsec): min=4367, max=100899, avg=5583.45, stdev=781.36
     lat (nsec): min=5929, max=102462, avg=7147.28, stdev=888.99
    clat percentiles (nsec):
     |  1.00th=[ 5152],  5.00th=[ 5216], 10.00th=[ 5280], 20.00th=[ 5344],
     | 30.00th=[ 5408], 40.00th=[ 5472], 50.00th=[ 5472], 60.00th=[ 5536],
     | 70.00th=[ 5600], 80.00th=[ 5664], 90.00th=[ 5792], 95.00th=[ 5856],
     | 99.00th=[ 7200], 99.50th=[13248], 99.90th=[16512], 99.95th=[18816],
     | 99.99th=[22144]
   bw (  MiB/s): min= 1052, max= 1074, per=100.00%, avg=1065.76, stdev= 6.92, samples=20
   iops        : min=269426, max=275018, avg=272834.35, stdev=1771.77, samples=20
  lat (usec)   : 10=99.43%, 20=0.54%, 50=0.03%, 100=0.01%, 250=0.01%
  cpu          : usr=40.00%, sys=59.98%, ctx=60, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2726992,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16732: Sun Dec 27 00:43:43 2026
  write: IOPS=3145, BW=12.3MiB/s (12.9MB/s)(123MiB/10042msec); 0 zone resets
    slat (nsec): min=1603, max=46950, avg=3015.72, stdev=1160.93
    clat (usec): min=193, max=416727, avg=631.97, stdev=5004.82
     lat (usec): min=195, max=416729, avg=634.98, stdev=5004.82
    clat percentiles (usec):
     |  1.00th=[   225],  5.00th=[   245], 10.00th=[   265], 20.00th=[   285],
     | 30.00th=[   306], 40.00th=[   326], 50.00th=[   343], 60.00th=[   363],
     | 70.00th=[   383], 80.00th=[   416], 90.00th=[   537], 95.00th=[   898],
     | 99.00th=[  4686], 99.50th=[  9896], 99.90th=[ 36963], 99.95th=[100140],
     | 99.99th=[200279]
   bw (  KiB/s): min= 2608, max=18976, per=100.00%, avg=12641.20, stdev=4690.77, samples=20
   iops        : min=  652, max= 4744, avg=3160.20, stdev=1172.68, samples=20
  lat (usec)   : 250=6.52%, 500=82.14%, 750=5.20%, 1000=1.65%
  lat (msec)   : 2=2.50%, 4=0.88%, 10=0.61%, 20=0.28%, 50=0.12%
  lat (msec)   : 100=0.04%, 250=0.04%, 500=0.01%
  cpu          : usr=2.37%, sys=2.44%, ctx=27862, majf=0, minf=38
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,31592,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1065MiB/s (1117MB/s), 1065MiB/s-1065MiB/s (1117MB/s-1117MB/s), io=10.4GiB (11.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.3MiB/s (12.9MB/s), 12.3MiB/s-12.3MiB/s (12.9MB/s-12.9MB/s), io=123MiB (129MB), run=10042-10042msec

Disk stats (read/write):
  nvme0n1: ios=2/71485, sectors=16/1658832, merge=0/105141, ticks=1/37920, in_queue=37922, util=43.54%
```
