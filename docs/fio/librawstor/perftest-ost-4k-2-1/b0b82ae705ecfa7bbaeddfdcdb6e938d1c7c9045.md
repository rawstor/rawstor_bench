[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-24 21:16:38

refs/heads/del/vhost-qemu

[b0b82ae](https://github.com/rawstor/librawstor/commit/b0b82ae705ecfa7bbaeddfdcdb6e938d1c7c9045)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16681: Thu Dec 24 21:14:56 2026
  read: IOPS=64.3k, BW=251MiB/s (263MB/s)(2512MiB/10001msec)
    slat (nsec): min=421, max=183067, avg=1393.15, stdev=1235.79
    clat (usec): min=19, max=1251, avg=29.53, stdev=13.95
     lat (usec): min=20, max=1252, avg=30.93, stdev=14.12
    clat percentiles (usec):
     |  1.00th=[   21],  5.00th=[   21], 10.00th=[   22], 20.00th=[   25],
     | 30.00th=[   26], 40.00th=[   28], 50.00th=[   29], 60.00th=[   30],
     | 70.00th=[   32], 80.00th=[   33], 90.00th=[   35], 95.00th=[   39],
     | 99.00th=[   50], 99.50th=[  119], 99.90th=[  231], 99.95th=[  285],
     | 99.99th=[  375]
   bw (  KiB/s): min=225936, max=276904, per=100.00%, avg=257326.85, stdev=16746.22, samples=20
   iops        : min=56484, max=69226, avg=64331.60, stdev=4186.63, samples=20
  lat (usec)   : 20=0.17%, 50=98.86%, 100=0.42%, 250=0.47%, 500=0.08%
  lat (usec)   : 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=27.16%, sys=58.52%, ctx=236554, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=642946,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16686: Thu Dec 24 21:14:56 2026
  write: IOPS=4395, BW=17.2MiB/s (18.0MB/s)(172MiB/10001msec); 0 zone resets
    slat (nsec): min=531, max=147894, avg=2688.43, stdev=1812.41
    clat (usec): min=257, max=15952, avg=451.94, stdev=278.55
     lat (usec): min=259, max=15954, avg=454.63, stdev=278.59
    clat percentiles (usec):
     |  1.00th=[  285],  5.00th=[  306], 10.00th=[  318], 20.00th=[  343],
     | 30.00th=[  355], 40.00th=[  371], 50.00th=[  388], 60.00th=[  412],
     | 70.00th=[  445], 80.00th=[  519], 90.00th=[  627], 95.00th=[  783],
     | 99.00th=[ 1336], 99.50th=[ 1532], 99.90th=[ 2073], 99.95th=[ 2638],
     | 99.99th=[15270]
   bw (  KiB/s): min=15912, max=18800, per=100.00%, avg=17588.95, stdev=776.24, samples=20
   iops        : min= 3978, max= 4700, avg=4397.15, stdev=194.07, samples=20
  lat (usec)   : 500=78.38%, 750=16.01%, 1000=2.87%
  lat (msec)   : 2=2.62%, 4=0.10%, 10=0.01%, 20=0.02%
  cpu          : usr=3.34%, sys=6.77%, ctx=40660, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,43956,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=251MiB/s (263MB/s), 251MiB/s-251MiB/s (263MB/s-263MB/s), io=2512MiB (2634MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=17.2MiB/s (18.0MB/s), 17.2MiB/s-17.2MiB/s (18.0MB/s-18.0MB/s), io=172MiB (180MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/105951, sectors=8/2441976, merge=0/169228, ticks=11/22264, in_queue=22275, util=36.39%
```
