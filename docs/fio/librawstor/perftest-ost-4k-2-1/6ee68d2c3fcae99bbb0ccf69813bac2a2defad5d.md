[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-15 15:25:46

refs/heads/add/reconstruct-membership

[6ee68d2](https://github.com/rawstor/librawstor/commit/6ee68d2c3fcae99bbb0ccf69813bac2a2defad5d)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16867: Tue Dec 15 15:24:28 2026
  read: IOPS=70.6k, BW=276MiB/s (289MB/s)(2757MiB/10001msec)
    slat (nsec): min=361, max=220255, avg=1219.89, stdev=858.52
    clat (usec): min=18, max=1156, avg=26.96, stdev= 8.45
     lat (usec): min=19, max=1158, avg=28.18, stdev= 8.57
    clat percentiles (usec):
     |  1.00th=[   20],  5.00th=[   20], 10.00th=[   21], 20.00th=[   22],
     | 30.00th=[   25], 40.00th=[   26], 50.00th=[   28], 60.00th=[   28],
     | 70.00th=[   29], 80.00th=[   31], 90.00th=[   32], 95.00th=[   35],
     | 99.00th=[   42], 99.50th=[   45], 99.90th=[  103], 99.95th=[  200],
     | 99.99th=[  326]
   bw (  KiB/s): min=254760, max=298696, per=100.00%, avg=282420.65, stdev=13819.65, samples=20
   iops        : min=63690, max=74674, avg=70605.00, stdev=3455.03, samples=20
  lat (usec)   : 20=8.83%, 50=90.95%, 100=0.12%, 250=0.08%, 500=0.02%
  lat (usec)   : 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=28.66%, sys=58.72%, ctx=253340, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=705725,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16875: Tue Dec 15 15:24:28 2026
  write: IOPS=4602, BW=18.0MiB/s (18.9MB/s)(180MiB/10001msec); 0 zone resets
    slat (nsec): min=481, max=79687, avg=2500.46, stdev=1101.79
    clat (usec): min=254, max=14890, avg=431.65, stdev=156.89
     lat (usec): min=256, max=14892, avg=434.15, stdev=156.85
    clat percentiles (usec):
     |  1.00th=[  281],  5.00th=[  302], 10.00th=[  318], 20.00th=[  343],
     | 30.00th=[  359], 40.00th=[  379], 50.00th=[  396], 60.00th=[  420],
     | 70.00th=[  461], 80.00th=[  529], 90.00th=[  586], 95.00th=[  635],
     | 99.00th=[  766], 99.50th=[  881], 99.90th=[ 1532], 99.95th=[ 1958],
     | 99.99th=[ 2900]
   bw (  KiB/s): min=16456, max=19360, per=100.00%, avg=18417.30, stdev=601.73, samples=20
   iops        : min= 4114, max= 4840, avg=4604.25, stdev=150.45, samples=20
  lat (usec)   : 500=75.48%, 750=23.30%, 1000=0.91%
  lat (msec)   : 2=0.27%, 4=0.05%, 20=0.01%
  cpu          : usr=2.70%, sys=7.07%, ctx=42661, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,46027,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=276MiB/s (289MB/s), 276MiB/s-276MiB/s (289MB/s-289MB/s), io=2757MiB (2891MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=18.0MiB/s (18.9MB/s), 18.0MiB/s-18.0MiB/s (18.9MB/s-18.9MB/s), io=180MiB (189MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/110274, sectors=16/2404472, merge=0/163565, ticks=2/25354, in_queue=25360, util=37.65%
```
