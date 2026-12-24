[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-24 21:16:38

refs/heads/del/vhost-qemu

[b0b82ae](https://github.com/rawstor/librawstor/commit/b0b82ae705ecfa7bbaeddfdcdb6e938d1c7c9045)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16693: Thu Dec 24 21:15:21 2026
  read: IOPS=19.4k, BW=75.7MiB/s (79.3MB/s)(757MiB/10001msec)
    slat (nsec): min=1893, max=33520, avg=2929.20, stdev=1127.50
    clat (usec): min=36, max=3414, avg=48.06, stdev=11.85
     lat (usec): min=38, max=3416, avg=50.99, stdev=12.41
    clat percentiles (usec):
     |  1.00th=[   38],  5.00th=[   39], 10.00th=[   39], 20.00th=[   40],
     | 30.00th=[   41], 40.00th=[   43], 50.00th=[   47], 60.00th=[   51],
     | 70.00th=[   53], 80.00th=[   56], 90.00th=[   59], 95.00th=[   64],
     | 99.00th=[   76], 99.50th=[   79], 99.90th=[   90], 99.95th=[   98],
     | 99.99th=[  117]
   bw (  KiB/s): min=68240, max=86656, per=100.00%, avg=77515.85, stdev=4990.30, samples=20
   iops        : min=17060, max=21664, avg=19378.90, stdev=1247.60, samples=20
  lat (usec)   : 50=53.18%, 100=46.77%, 250=0.04%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 4=0.01%
  cpu          : usr=19.42%, sys=30.39%, ctx=193703, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=193697,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16699: Thu Dec 24 21:15:21 2026
  write: IOPS=2058, BW=8234KiB/s (8431kB/s)(80.4MiB/10001msec); 0 zone resets
    slat (usec): min=3, max=153, avg= 6.05, stdev= 2.06
    clat (usec): min=247, max=201169, avg=478.54, stdev=2650.54
     lat (usec): min=251, max=201176, avg=484.59, stdev=2650.69
    clat percentiles (usec):
     |  1.00th=[   269],  5.00th=[   281], 10.00th=[   293], 20.00th=[   314],
     | 30.00th=[   326], 40.00th=[   334], 50.00th=[   343], 60.00th=[   355],
     | 70.00th=[   367], 80.00th=[   383], 90.00th=[   424], 95.00th=[   498],
     | 99.00th=[  1663], 99.50th=[  6194], 99.90th=[ 19792], 99.95th=[ 29754],
     | 99.99th=[154141]
   bw (  KiB/s): min= 2813, max=11400, per=100.00%, avg=8237.15, stdev=2945.83, samples=20
   iops        : min=  703, max= 2850, avg=2059.20, stdev=736.46, samples=20
  lat (usec)   : 250=0.01%, 500=95.10%, 750=2.43%, 1000=0.59%
  lat (msec)   : 2=1.01%, 4=0.22%, 10=0.33%, 20=0.21%, 50=0.07%
  lat (msec)   : 100=0.01%, 250=0.02%
  cpu          : usr=3.17%, sys=4.28%, ctx=20586, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20586,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=75.7MiB/s (79.3MB/s), 75.7MiB/s-75.7MiB/s (79.3MB/s-79.3MB/s), io=757MiB (793MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8234KiB/s (8431kB/s), 8234KiB/s-8234KiB/s (8431kB/s-8431kB/s), io=80.4MiB (84.3MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/52029, sectors=8/1271888, merge=0/78229, ticks=8/26168, in_queue=26177, util=37.31%
```
