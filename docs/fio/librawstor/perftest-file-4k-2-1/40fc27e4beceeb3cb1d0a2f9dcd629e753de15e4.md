[&lt; back](..)

# perftest-file-4k-2-1

2026-12-27 22:31:40

refs/heads/worktree-test-port-isolation

[40fc27e](https://github.com/rawstor/librawstor/commit/40fc27e4beceeb3cb1d0a2f9dcd629e753de15e4)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18265: Sun Dec 27 22:06:06 2026
  read: IOPS=458k, BW=1789MiB/s (1876MB/s)(17.5GiB/10001msec)
    slat (nsec): min=415, max=67122, avg=557.61, stdev=310.93
    clat (nsec): min=2726, max=211587, avg=3614.19, stdev=860.37
     lat (nsec): min=3279, max=212089, avg=4171.80, stdev=942.24
    clat percentiles (nsec):
     |  1.00th=[ 3184],  5.00th=[ 3280], 10.00th=[ 3344], 20.00th=[ 3408],
     | 30.00th=[ 3440], 40.00th=[ 3504], 50.00th=[ 3536], 60.00th=[ 3600],
     | 70.00th=[ 3632], 80.00th=[ 3696], 90.00th=[ 3792], 95.00th=[ 3888],
     | 99.00th=[ 4768], 99.50th=[ 7648], 99.90th=[14912], 99.95th=[18816],
     | 99.99th=[27008]
   bw (  MiB/s): min= 1761, max= 1812, per=100.00%, avg=1790.08, stdev=13.60, samples=20
   iops        : min=450820, max=464028, avg=458261.65, stdev=3480.65, samples=20
  lat (usec)   : 4=97.46%, 10=2.12%, 20=0.39%, 50=0.03%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=51.43%, sys=48.55%, ctx=82, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4580126,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18290: Sun Dec 27 22:06:06 2026
  write: IOPS=3256, BW=12.7MiB/s (13.3MB/s)(127MiB/10001msec); 0 zone resets
    slat (nsec): min=700, max=43731, avg=2763.79, stdev=2085.71
    clat (usec): min=336, max=6775, avg=610.35, stdev=188.57
     lat (usec): min=338, max=6779, avg=613.12, stdev=188.49
    clat percentiles (usec):
     |  1.00th=[  392],  5.00th=[  424], 10.00th=[  441], 20.00th=[  469],
     | 30.00th=[  498], 40.00th=[  529], 50.00th=[  570], 60.00th=[  611],
     | 70.00th=[  652], 80.00th=[  717], 90.00th=[  865], 95.00th=[  955],
     | 99.00th=[ 1139], 99.50th=[ 1205], 99.90th=[ 1500], 99.95th=[ 1926],
     | 99.99th=[ 5407]
   bw (  KiB/s): min=12416, max=13715, per=100.00%, avg=13031.70, stdev=352.55, samples=20
   iops        : min= 3104, max= 3428, avg=3257.80, stdev=88.04, samples=20
  lat (usec)   : 500=31.41%, 750=51.52%, 1000=13.74%
  lat (msec)   : 2=3.29%, 4=0.02%, 10=0.02%
  cpu          : usr=3.83%, sys=2.11%, ctx=34224, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,32565,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1789MiB/s (1876MB/s), 1789MiB/s-1789MiB/s (1876MB/s-1876MB/s), io=17.5GiB (18.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.7MiB/s (13.3MB/s), 12.7MiB/s-12.7MiB/s (13.3MB/s-13.3MB/s), io=127MiB (133MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=2/78492, sectors=48/1664848, merge=0/124796, ticks=1/16840, in_queue=16847, util=38.53%
```
