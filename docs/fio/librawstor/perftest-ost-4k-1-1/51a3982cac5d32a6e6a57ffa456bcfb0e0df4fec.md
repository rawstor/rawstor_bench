[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-06 21:20:09

refs/heads/main

[51a3982](https://github.com/rawstor/librawstor/commit/51a3982cac5d32a6e6a57ffa456bcfb0e0df4fec)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17227: Sun Dec  6 21:19:30 2026
  read: IOPS=32.0k, BW=125MiB/s (131MB/s)(1251MiB/10001msec)
    slat (nsec): min=990, max=47392, avg=1277.72, stdev=708.42
    clat (usec): min=15, max=1533, avg=29.72, stdev=13.94
     lat (usec): min=16, max=1535, avg=31.00, stdev=13.97
    clat percentiles (usec):
     |  1.00th=[   16],  5.00th=[   17], 10.00th=[   17], 20.00th=[   17],
     | 30.00th=[   17], 40.00th=[   18], 50.00th=[   23], 60.00th=[   41],
     | 70.00th=[   42], 80.00th=[   42], 90.00th=[   45], 95.00th=[   47],
     | 99.00th=[   57], 99.50th=[   62], 99.90th=[   76], 99.95th=[   85],
     | 99.99th=[  221]
   bw (  KiB/s): min=91639, max=182768, per=100.00%, avg=128118.95, stdev=25099.79, samples=20
   iops        : min=22909, max=45692, avg=32029.60, stdev=6275.11, samples=20
  lat (usec)   : 20=46.90%, 50=50.10%, 100=2.96%, 250=0.02%, 500=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=20.91%, sys=25.67%, ctx=320148, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=320145,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17234: Sun Dec  6 21:19:30 2026
  write: IOPS=4458, BW=17.4MiB/s (18.3MB/s)(174MiB/10001msec); 0 zone resets
    slat (nsec): min=1808, max=43462, avg=3521.42, stdev=1862.74
    clat (usec): min=141, max=1308, avg=220.23, stdev=35.26
     lat (usec): min=144, max=1329, avg=223.76, stdev=35.29
    clat percentiles (usec):
     |  1.00th=[  174],  5.00th=[  180], 10.00th=[  184], 20.00th=[  194],
     | 30.00th=[  204], 40.00th=[  215], 50.00th=[  221], 60.00th=[  225],
     | 70.00th=[  231], 80.00th=[  239], 90.00th=[  251], 95.00th=[  262],
     | 99.00th=[  367], 99.50th=[  429], 99.90th=[  494], 99.95th=[  523],
     | 99.99th=[  889]
   bw (  KiB/s): min=16584, max=19624, per=100.00%, avg=17845.65, stdev=706.55, samples=20
   iops        : min= 4146, max= 4906, avg=4461.35, stdev=176.66, samples=20
  lat (usec)   : 250=89.45%, 500=10.46%, 750=0.07%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=4.83%, sys=4.82%, ctx=44597, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,44594,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=125MiB/s (131MB/s), 125MiB/s-125MiB/s (131MB/s-131MB/s), io=1251MiB (1311MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=17.4MiB/s (18.3MB/s), 17.4MiB/s-17.4MiB/s (18.3MB/s-18.3MB/s), io=174MiB (183MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/370160, sectors=0/2961280, merge=0/0, ticks=0/130846, in_queue=130846, util=23.07%, aggrios=0/100571, aggsectors=0/1722740, aggrmerge=0/114771, aggrticks=0/4739, aggrin_queue=4739, aggrutil=20.15%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/201143, sectors=0/3445480, merge=0/229542, ticks=0/9478, in_queue=9479, util=20.15%
```
