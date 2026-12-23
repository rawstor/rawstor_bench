[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-23 12:19:44

refs/heads/fix/resync-across-close

[c7ef82f](https://github.com/rawstor/librawstor/commit/c7ef82ff4fa6ffc79df76c4cb1ce86c6c742f8ce)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17315: Wed Dec 23 12:18:15 2026
  read: IOPS=21.8k, BW=85.1MiB/s (89.3MB/s)(851MiB/10001msec)
    slat (nsec): min=1994, max=53368, avg=2350.39, stdev=874.50
    clat (usec): min=31, max=511, avg=43.21, stdev= 9.00
     lat (usec): min=34, max=513, avg=45.56, stdev= 9.24
    clat percentiles (usec):
     |  1.00th=[   37],  5.00th=[   38], 10.00th=[   38], 20.00th=[   38],
     | 30.00th=[   39], 40.00th=[   39], 50.00th=[   40], 60.00th=[   42],
     | 70.00th=[   44], 80.00th=[   49], 90.00th=[   54], 95.00th=[   62],
     | 99.00th=[   74], 99.50th=[   80], 99.90th=[   97], 99.95th=[  114],
     | 99.99th=[  289]
   bw (  KiB/s): min=76152, max=95136, per=100.00%, avg=87209.05, stdev=4267.39, samples=20
   iops        : min=19038, max=23784, avg=21802.20, stdev=1066.88, samples=20
  lat (usec)   : 50=84.73%, 100=15.20%, 250=0.06%, 500=0.02%, 750=0.01%
  cpu          : usr=23.34%, sys=21.17%, ctx=217926, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=217921,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17318: Wed Dec 23 12:18:15 2026
  write: IOPS=2122, BW=8489KiB/s (8693kB/s)(82.9MiB/10001msec); 0 zone resets
    slat (nsec): min=2771, max=41088, avg=4038.37, stdev=2129.31
    clat (usec): min=330, max=19338, avg=466.60, stdev=143.69
     lat (usec): min=333, max=19342, avg=470.64, stdev=143.83
    clat percentiles (usec):
     |  1.00th=[  359],  5.00th=[  379], 10.00th=[  396], 20.00th=[  416],
     | 30.00th=[  433], 40.00th=[  445], 50.00th=[  461], 60.00th=[  474],
     | 70.00th=[  490], 80.00th=[  506], 90.00th=[  537], 95.00th=[  570],
     | 99.00th=[  652], 99.50th=[  725], 99.90th=[  881], 99.95th=[  922],
     | 99.99th=[ 1467]
   bw (  KiB/s): min= 7608, max= 8936, per=100.00%, avg=8492.95, stdev=370.68, samples=20
   iops        : min= 1902, max= 2234, avg=2123.20, stdev=92.64, samples=20
  lat (usec)   : 500=76.58%, 750=23.00%, 1000=0.40%
  lat (msec)   : 2=0.02%, 20=0.01%
  cpu          : usr=3.26%, sys=2.59%, ctx=21230, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,21225,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=85.1MiB/s (89.3MB/s), 85.1MiB/s-85.1MiB/s (89.3MB/s-89.3MB/s), io=851MiB (893MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8489KiB/s (8693kB/s), 8489KiB/s-8489KiB/s (8693kB/s-8693kB/s), io=82.9MiB (86.9MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/54949, sectors=8/1326272, merge=0/82616, ticks=20/20334, in_queue=20355, util=35.95%
```
