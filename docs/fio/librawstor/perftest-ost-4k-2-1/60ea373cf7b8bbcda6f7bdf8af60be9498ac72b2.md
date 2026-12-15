[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-15 14:39:24

refs/heads/rawlogstore/04a-store-core

[60ea373](https://github.com/rawstor/librawstor/commit/60ea373cf7b8bbcda6f7bdf8af60be9498ac72b2)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18162: Tue Dec 15 14:38:42 2026
  read: IOPS=25.4k, BW=99.2MiB/s (104MB/s)(992MiB/10001msec)
    slat (nsec): min=651, max=88976, avg=4086.61, stdev=1620.69
    clat (usec): min=33, max=3836, avg=73.73, stdev=23.06
     lat (usec): min=36, max=3840, avg=77.82, stdev=23.16
    clat percentiles (usec):
     |  1.00th=[   38],  5.00th=[   55], 10.00th=[   62], 20.00th=[   67],
     | 30.00th=[   70], 40.00th=[   71], 50.00th=[   72], 60.00th=[   74],
     | 70.00th=[   78], 80.00th=[   83], 90.00th=[   90], 95.00th=[   97],
     | 99.00th=[  118], 99.50th=[  129], 99.90th=[  165], 99.95th=[  194],
     | 99.99th=[  537]
   bw (  KiB/s): min=91672, max=106388, per=100.00%, avg=101635.70, stdev=4135.54, samples=20
   iops        : min=22918, max=26597, avg=25408.80, stdev=1033.94, samples=20
  lat (usec)   : 50=3.92%, 100=92.29%, 250=3.76%, 500=0.02%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=36.30%, sys=42.42%, ctx=109044, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=253949,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18169: Tue Dec 15 14:38:42 2026
  write: IOPS=3765, BW=14.7MiB/s (15.4MB/s)(147MiB/10001msec); 0 zone resets
    slat (nsec): min=922, max=52387, avg=9822.77, stdev=3654.44
    clat (usec): min=322, max=8810, avg=519.50, stdev=195.18
     lat (usec): min=331, max=8822, avg=529.32, stdev=195.02
    clat percentiles (usec):
     |  1.00th=[  367],  5.00th=[  396], 10.00th=[  412], 20.00th=[  433],
     | 30.00th=[  453], 40.00th=[  469], 50.00th=[  482], 60.00th=[  498],
     | 70.00th=[  523], 80.00th=[  570], 90.00th=[  652], 95.00th=[  725],
     | 99.00th=[ 1057], 99.50th=[ 1565], 99.90th=[ 2507], 99.95th=[ 2966],
     | 99.99th=[ 8356]
   bw (  KiB/s): min=14432, max=15494, per=100.00%, avg=15069.85, stdev=312.08, samples=20
   iops        : min= 3608, max= 3873, avg=3767.35, stdev=77.94, samples=20
  lat (usec)   : 500=60.39%, 750=35.79%, 1000=2.68%
  lat (msec)   : 2=0.86%, 4=0.25%, 10=0.03%
  cpu          : usr=10.26%, sys=12.33%, ctx=35973, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,37661,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=99.2MiB/s (104MB/s), 99.2MiB/s-99.2MiB/s (104MB/s-104MB/s), io=992MiB (1040MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.7MiB/s (15.4MB/s), 14.7MiB/s-14.7MiB/s (15.4MB/s-15.4MB/s), io=147MiB (154MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/94295, sectors=8/2081216, merge=0/141239, ticks=2/12061, in_queue=12062, util=30.62%
```
