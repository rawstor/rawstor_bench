[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-23 09:18:47

refs/heads/add/migrate-versions

[f281d0c](https://github.com/rawstor/librawstor/commit/f281d0c5bbabdb42ab457e606ceab32a4cdac28d)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16697: Wed Dec 23 09:17:20 2026
  read: IOPS=66.8k, BW=261MiB/s (274MB/s)(2610MiB/10001msec)
    slat (nsec): min=431, max=72678, avg=1365.32, stdev=491.95
    clat (usec): min=19, max=1086, avg=28.38, stdev= 6.21
     lat (usec): min=20, max=1087, avg=29.75, stdev= 6.26
    clat percentiles (nsec):
     |  1.00th=[20096],  5.00th=[20608], 10.00th=[20864], 20.00th=[24192],
     | 30.00th=[25984], 40.00th=[27520], 50.00th=[28544], 60.00th=[29568],
     | 70.00th=[30592], 80.00th=[31872], 90.00th=[33536], 95.00th=[36608],
     | 99.00th=[43776], 99.50th=[47360], 99.90th=[61696], 99.95th=[68096],
     | 99.99th=[95744]
   bw (  KiB/s): min=233482, max=279152, per=100.00%, avg=267415.70, stdev=11068.98, samples=20
   iops        : min=58370, max=69788, avg=66853.85, stdev=2767.38, samples=20
  lat (usec)   : 20=0.60%, 50=99.05%, 100=0.34%, 250=0.01%, 500=0.01%
  lat (usec)   : 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=29.81%, sys=57.11%, ctx=244176, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=668214,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16707: Wed Dec 23 09:17:20 2026
  write: IOPS=4491, BW=17.5MiB/s (18.4MB/s)(175MiB/10001msec); 0 zone resets
    slat (nsec): min=510, max=95662, avg=2676.67, stdev=1555.51
    clat (usec): min=251, max=15552, avg=442.17, stdev=285.07
     lat (usec): min=253, max=15554, avg=444.84, stdev=285.13
    clat percentiles (usec):
     |  1.00th=[  289],  5.00th=[  310], 10.00th=[  326], 20.00th=[  351],
     | 30.00th=[  367], 40.00th=[  383], 50.00th=[  400], 60.00th=[  420],
     | 70.00th=[  445], 80.00th=[  494], 90.00th=[  586], 95.00th=[  660],
     | 99.00th=[ 1004], 99.50th=[ 1303], 99.90th=[ 2737], 99.95th=[ 6718],
     | 99.99th=[12518]
   bw (  KiB/s): min=12328, max=19408, per=100.00%, avg=17973.70, stdev=1625.26, samples=20
   iops        : min= 3082, max= 4852, avg=4493.30, stdev=406.32, samples=20
  lat (usec)   : 500=80.98%, 750=16.64%, 1000=1.38%
  lat (msec)   : 2=0.85%, 4=0.09%, 10=0.04%, 20=0.03%
  cpu          : usr=3.14%, sys=6.91%, ctx=41374, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,44915,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=261MiB/s (274MB/s), 261MiB/s-261MiB/s (274MB/s-274MB/s), io=2610MiB (2737MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=17.5MiB/s (18.4MB/s), 17.5MiB/s-17.5MiB/s (18.4MB/s-18.4MB/s), io=175MiB (184MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=6/107287, sectors=96/2371208, merge=0/159041, ticks=3/41824, in_queue=41827, util=36.98%
```
