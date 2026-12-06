[&lt; back](..)

# perftest-file-4k-2-1

2026-12-06 21:57:51

refs/heads/docs/migration-membership

[d360fcf](https://github.com/rawstor/librawstor/commit/d360fcfd17bb22012f1bcca4bcdfaaabe4b29852)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17163: Sun Dec  6 21:57:16 2026
  read: IOPS=419k, BW=1638MiB/s (1718MB/s)(16.0GiB/10001msec)
    slat (nsec): min=280, max=66153, avg=343.53, stdev=232.37
    clat (usec): min=3, max=814, avg= 4.20, stdev= 1.07
     lat (usec): min=3, max=815, avg= 4.54, stdev= 1.11
    clat percentiles (nsec):
     |  1.00th=[ 3760],  5.00th=[ 3856], 10.00th=[ 3888], 20.00th=[ 3952],
     | 30.00th=[ 3984], 40.00th=[ 4016], 50.00th=[ 4080], 60.00th=[ 4128],
     | 70.00th=[ 4128], 80.00th=[ 4256], 90.00th=[ 4384], 95.00th=[ 4576],
     | 99.00th=[ 6240], 99.50th=[ 8384], 99.90th=[16512], 99.95th=[20864],
     | 99.99th=[24704]
   bw (  MiB/s): min= 1406, max= 1690, per=100.00%, avg=1639.36, stdev=71.87, samples=20
   iops        : min=360078, max=432794, avg=419676.70, stdev=18397.98, samples=20
  lat (usec)   : 4=33.11%, 10=66.44%, 20=0.38%, 50=0.06%, 100=0.01%
  lat (usec)   : 250=0.01%, 500=0.01%, 1000=0.01%
  cpu          : usr=38.82%, sys=61.14%, ctx=335, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4194642,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17167: Sun Dec  6 21:57:16 2026
  write: IOPS=4142, BW=16.2MiB/s (17.0MB/s)(162MiB/10001msec); 0 zone resets
    slat (nsec): min=521, max=115035, avg=2535.01, stdev=1460.57
    clat (usec): min=244, max=11682, avg=478.82, stdev=262.05
     lat (usec): min=246, max=11682, avg=481.35, stdev=261.98
    clat percentiles (usec):
     |  1.00th=[  285],  5.00th=[  314], 10.00th=[  330], 20.00th=[  359],
     | 30.00th=[  383], 40.00th=[  408], 50.00th=[  433], 60.00th=[  461],
     | 70.00th=[  498], 80.00th=[  553], 90.00th=[  668], 95.00th=[  758],
     | 99.00th=[  979], 99.50th=[ 1385], 99.90th=[ 3228], 99.95th=[ 4948],
     | 99.99th=[ 9503]
   bw (  KiB/s): min=16104, max=17104, per=100.00%, avg=16576.15, stdev=308.46, samples=20
   iops        : min= 4026, max= 4276, avg=4144.00, stdev=77.10, samples=20
  lat (usec)   : 250=0.01%, 500=70.77%, 750=24.05%, 1000=4.24%
  lat (msec)   : 2=0.51%, 4=0.38%, 10=0.05%, 20=0.01%
  cpu          : usr=3.65%, sys=4.21%, ctx=43623, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,41425,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1638MiB/s (1718MB/s), 1638MiB/s-1638MiB/s (1718MB/s-1718MB/s), io=16.0GiB (17.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=16.2MiB/s (17.0MB/s), 16.2MiB/s-16.2MiB/s (17.0MB/s-17.0MB/s), io=162MiB (170MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/100239, sectors=0/2274360, merge=0/160851, ticks=0/15302, in_queue=15303, util=35.17%
```
