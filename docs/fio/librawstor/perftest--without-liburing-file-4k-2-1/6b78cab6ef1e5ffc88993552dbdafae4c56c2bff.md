[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-23 21:28:49

refs/heads/add/s3-gateway-design

[6b78cab](https://github.com/rawstor/librawstor/commit/6b78cab6ef1e5ffc88993552dbdafae4c56c2bff)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17894: Wed Dec 23 21:18:51 2026
  read: IOPS=269k, BW=1053MiB/s (1104MB/s)(10.3GiB/10001msec)
    slat (nsec): min=1492, max=90630, avg=1620.48, stdev=448.04
    clat (nsec): min=3928, max=126147, avg=5568.88, stdev=932.66
     lat (usec): min=5, max=128, avg= 7.19, stdev= 1.07
    clat percentiles (nsec):
     |  1.00th=[ 5152],  5.00th=[ 5216], 10.00th=[ 5280], 20.00th=[ 5344],
     | 30.00th=[ 5344], 40.00th=[ 5408], 50.00th=[ 5472], 60.00th=[ 5472],
     | 70.00th=[ 5536], 80.00th=[ 5600], 90.00th=[ 5728], 95.00th=[ 5856],
     | 99.00th=[ 8384], 99.50th=[14272], 99.90th=[16320], 99.95th=[21888],
     | 99.99th=[27008]
   bw (  MiB/s): min= 1017, max= 1069, per=100.00%, avg=1053.14, stdev=10.31, samples=20
   iops        : min=260556, max=273756, avg=269603.10, stdev=2638.48, samples=20
  lat (usec)   : 4=0.01%, 10=99.33%, 20=0.60%, 50=0.07%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=49.46%, sys=50.52%, ctx=85, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2694682,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17900: Wed Dec 23 21:18:51 2026
  write: IOPS=5012, BW=19.6MiB/s (20.5MB/s)(196MiB/10002msec); 0 zone resets
    slat (nsec): min=1714, max=32671, avg=4219.06, stdev=1705.88
    clat (usec): min=242, max=10823, avg=393.34, stdev=285.74
     lat (usec): min=245, max=10827, avg=397.56, stdev=285.77
    clat percentiles (usec):
     |  1.00th=[  277],  5.00th=[  289], 10.00th=[  302], 20.00th=[  322],
     | 30.00th=[  338], 40.00th=[  355], 50.00th=[  367], 60.00th=[  383],
     | 70.00th=[  400], 80.00th=[  424], 90.00th=[  461], 95.00th=[  515],
     | 99.00th=[  734], 99.50th=[ 1287], 99.90th=[ 5669], 99.95th=[ 8291],
     | 99.99th=[10028]
   bw (  KiB/s): min=19216, max=20896, per=100.00%, avg=20062.75, stdev=419.97, samples=20
   iops        : min= 4804, max= 5224, avg=5015.60, stdev=105.04, samples=20
  lat (usec)   : 250=0.03%, 500=94.18%, 750=4.88%, 1000=0.35%
  lat (msec)   : 2=0.38%, 4=0.07%, 10=0.11%, 20=0.01%
  cpu          : usr=5.76%, sys=5.45%, ctx=43329, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,50138,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1053MiB/s (1104MB/s), 1053MiB/s-1053MiB/s (1104MB/s-1104MB/s), io=10.3GiB (11.0GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=19.6MiB/s (20.5MB/s), 19.6MiB/s-19.6MiB/s (20.5MB/s-20.5MB/s), io=196MiB (205MB), run=10002-10002msec

Disk stats (read/write):
  sda: ios=15/119760, sectors=120/2702448, merge=0/188125, ticks=7/15516, in_queue=15523, util=33.00%
```
