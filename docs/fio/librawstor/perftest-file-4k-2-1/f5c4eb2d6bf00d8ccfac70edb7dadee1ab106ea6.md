[&lt; back](..)

# perftest-file-4k-2-1

2026-12-10 19:12:27

refs/heads/add/raw-logstore

[f5c4eb2](https://github.com/rawstor/librawstor/commit/f5c4eb2d6bf00d8ccfac70edb7dadee1ab106ea6)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17799: Thu Dec 10 19:11:50 2026
  read: IOPS=485k, BW=1893MiB/s (1985MB/s)(18.5GiB/10001msec)
    slat (nsec): min=408, max=52941, avg=471.33, stdev=237.25
    clat (nsec): min=2615, max=90881, avg=3435.79, stdev=782.74
     lat (nsec): min=3100, max=91406, avg=3907.12, stdev=829.29
    clat percentiles (nsec):
     |  1.00th=[ 2992],  5.00th=[ 3088], 10.00th=[ 3120], 20.00th=[ 3184],
     | 30.00th=[ 3216], 40.00th=[ 3280], 50.00th=[ 3312], 60.00th=[ 3376],
     | 70.00th=[ 3472], 80.00th=[ 3568], 90.00th=[ 3696], 95.00th=[ 3856],
     | 99.00th=[ 5856], 99.50th=[ 9408], 99.90th=[13888], 99.95th=[15936],
     | 99.99th=[20608]
   bw (  MiB/s): min= 1856, max= 1912, per=100.00%, avg=1894.62, stdev=14.50, samples=20
   iops        : min=475180, max=489712, avg=485022.10, stdev=3711.53, samples=20
  lat (usec)   : 4=97.11%, 10=2.41%, 20=0.47%, 50=0.01%, 100=0.01%
  cpu          : usr=50.06%, sys=49.92%, ctx=68, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4847801,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17803: Thu Dec 10 19:11:50 2026
  write: IOPS=5574, BW=21.8MiB/s (22.8MB/s)(218MiB/10001msec); 0 zone resets
    slat (nsec): min=656, max=25550, avg=2218.69, stdev=1497.78
    clat (usec): min=173, max=18082, avg=355.41, stdev=533.92
     lat (usec): min=176, max=18084, avg=357.63, stdev=533.91
    clat percentiles (usec):
     |  1.00th=[  215],  5.00th=[  231], 10.00th=[  243], 20.00th=[  265],
     | 30.00th=[  281], 40.00th=[  293], 50.00th=[  310], 60.00th=[  326],
     | 70.00th=[  355], 80.00th=[  396], 90.00th=[  469], 95.00th=[  529],
     | 99.00th=[  676], 99.50th=[  791], 99.90th=[13304], 99.95th=[15008],
     | 99.99th=[17695]
   bw (  KiB/s): min=21587, max=23320, per=100.00%, avg=22307.95, stdev=400.42, samples=20
   iops        : min= 5396, max= 5830, avg=5576.95, stdev=100.18, samples=20
  lat (usec)   : 250=13.07%, 500=79.68%, 750=6.63%, 1000=0.35%
  lat (msec)   : 2=0.13%, 4=0.01%, 10=0.02%, 20=0.12%
  cpu          : usr=4.52%, sys=3.70%, ctx=59978, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,55750,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1893MiB/s (1985MB/s), 1893MiB/s-1893MiB/s (1985MB/s-1985MB/s), io=18.5GiB (19.9GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=21.8MiB/s (22.8MB/s), 21.8MiB/s-21.8MiB/s (22.8MB/s-22.8MB/s), io=218MiB (228MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/135808, sectors=0/3058944, merge=0/219421, ticks=0/14518, in_queue=14518, util=32.44%
```
