[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-27 23:41:20

refs/heads/worktree-fix-tests-nofile-limit

[17ae2be](https://github.com/rawstor/librawstor/commit/17ae2be2a3c944b6ded2fffb5af56efc562f4f82)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18061: Sun Dec 27 23:07:32 2026
  read: IOPS=28.3k, BW=110MiB/s (116MB/s)(1105MiB/10001msec)
    slat (nsec): min=1201, max=203046, avg=1385.54, stdev=730.71
    clat (usec): min=27, max=992, avg=33.76, stdev= 9.01
     lat (usec): min=29, max=994, avg=35.15, stdev= 9.14
    clat percentiles (usec):
     |  1.00th=[   30],  5.00th=[   31], 10.00th=[   31], 20.00th=[   32],
     | 30.00th=[   32], 40.00th=[   32], 50.00th=[   33], 60.00th=[   34],
     | 70.00th=[   35], 80.00th=[   36], 90.00th=[   38], 95.00th=[   41],
     | 99.00th=[   49], 99.50th=[   52], 99.90th=[  157], 99.95th=[  219],
     | 99.99th=[  420]
   bw (  KiB/s): min=99856, max=119664, per=100.00%, avg=113209.45, stdev=5102.50, samples=20
   iops        : min=24964, max=29916, avg=28302.30, stdev=1275.60, samples=20
  lat (usec)   : 50=99.27%, 100=0.59%, 250=0.10%, 500=0.03%, 750=0.01%
  lat (usec)   : 1000=0.01%
  cpu          : usr=14.04%, sys=34.20%, ctx=282889, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=282888,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18067: Sun Dec 27 23:07:32 2026
  write: IOPS=3073, BW=12.0MiB/s (12.6MB/s)(120MiB/10001msec); 0 zone resets
    slat (nsec): min=1642, max=173473, avg=2289.12, stdev=1356.66
    clat (usec): min=238, max=9443, avg=322.75, stdev=89.71
     lat (usec): min=240, max=9445, avg=325.04, stdev=89.87
    clat percentiles (usec):
     |  1.00th=[  258],  5.00th=[  269], 10.00th=[  277], 20.00th=[  289],
     | 30.00th=[  302], 40.00th=[  310], 50.00th=[  318], 60.00th=[  326],
     | 70.00th=[  334], 80.00th=[  347], 90.00th=[  359], 95.00th=[  375],
     | 99.00th=[  453], 99.50th=[  553], 99.90th=[ 1205], 99.95th=[ 1582],
     | 99.99th=[ 2606]
   bw (  KiB/s): min=11086, max=12704, per=100.00%, avg=12299.50, stdev=330.01, samples=20
   iops        : min= 2771, max= 3176, avg=3074.85, stdev=82.60, samples=20
  lat (usec)   : 250=0.21%, 500=99.06%, 750=0.52%, 1000=0.08%
  lat (msec)   : 2=0.11%, 4=0.02%, 10=0.01%
  cpu          : usr=1.60%, sys=4.35%, ctx=30738, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,30738,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=110MiB/s (116MB/s), 110MiB/s-110MiB/s (116MB/s-116MB/s), io=1105MiB (1159MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.0MiB/s (12.6MB/s), 12.0MiB/s-12.0MiB/s (12.6MB/s-12.6MB/s), io=120MiB (126MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/78906, sectors=16/1633904, merge=0/119200, ticks=1/9511, in_queue=9512, util=33.91%
```
