[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-10 19:12:27

refs/heads/add/raw-logstore

[f5c4eb2](https://github.com/rawstor/librawstor/commit/f5c4eb2d6bf00d8ccfac70edb7dadee1ab106ea6)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17540: Thu Dec 10 19:11:58 2026
  read: IOPS=53.6k, BW=210MiB/s (220MB/s)(2096MiB/10001msec)
    slat (nsec): min=441, max=32619, avg=1756.55, stdev=515.98
    clat (usec): min=21, max=879, avg=35.22, stdev= 7.43
     lat (usec): min=23, max=881, avg=36.98, stdev= 7.50
    clat percentiles (nsec):
     |  1.00th=[22400],  5.00th=[23168], 10.00th=[23936], 20.00th=[30080],
     | 30.00th=[32384], 40.00th=[34048], 50.00th=[35584], 60.00th=[36608],
     | 70.00th=[37632], 80.00th=[39168], 90.00th=[43264], 95.00th=[46336],
     | 99.00th=[57088], 99.50th=[61184], 99.90th=[73216], 99.95th=[78336],
     | 99.99th=[97792]
   bw (  KiB/s): min=190224, max=224120, per=100.00%, avg=214717.80, stdev=9697.83, samples=20
   iops        : min=47556, max=56030, avg=53679.35, stdev=2424.48, samples=20
  lat (usec)   : 50=97.06%, 100=2.93%, 250=0.01%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  cpu          : usr=30.50%, sys=50.71%, ctx=233356, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=536507,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17543: Thu Dec 10 19:11:58 2026
  write: IOPS=1902, BW=7609KiB/s (7792kB/s)(74.3MiB/10001msec); 0 zone resets
    slat (nsec): min=721, max=397100, avg=6554.79, stdev=3715.45
    clat (usec): min=261, max=278801, avg=1043.69, stdev=5652.40
     lat (usec): min=267, max=278808, avg=1050.24, stdev=5652.42
    clat percentiles (usec):
     |  1.00th=[   302],  5.00th=[   330], 10.00th=[   351], 20.00th=[   375],
     | 30.00th=[   396], 40.00th=[   416], 50.00th=[   437], 60.00th=[   469],
     | 70.00th=[   537], 80.00th=[   668], 90.00th=[  1221], 95.00th=[  2999],
     | 99.00th=[  7570], 99.50th=[ 13304], 99.90th=[ 80217], 99.95th=[110625],
     | 99.99th=[278922]
   bw (  KiB/s): min= 2853, max=12488, per=100.00%, avg=7611.05, stdev=2918.63, samples=20
   iops        : min=  713, max= 3122, avg=1902.65, stdev=729.72, samples=20
  lat (usec)   : 500=65.54%, 750=18.20%, 1000=4.46%
  lat (msec)   : 2=4.86%, 4=3.18%, 10=3.13%, 20=0.23%, 50=0.23%
  lat (msec)   : 100=0.12%, 250=0.04%, 500=0.01%
  cpu          : usr=3.32%, sys=4.32%, ctx=17902, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,19024,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=210MiB/s (220MB/s), 210MiB/s-210MiB/s (220MB/s-220MB/s), io=2096MiB (2198MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=7609KiB/s (7792kB/s), 7609KiB/s-7609KiB/s (7792kB/s-7792kB/s), io=74.3MiB (77.9MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/48857, sectors=16/1244800, merge=0/78565, ticks=234/23263, in_queue=23498, util=44.59%
```
