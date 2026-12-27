[&lt; back](..)

# perftest-file-4k-2-1

2026-12-27 18:41:48

refs/heads/add/rawrdma-plugin

[0bd6e3b](https://github.com/rawstor/librawstor/commit/0bd6e3bd5fd9c7b52f4b0995c6fdf8dc3a7a7f9e)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18393: Sun Dec 27 18:41:14 2026
  read: IOPS=360k, BW=1408MiB/s (1476MB/s)(13.8GiB/10001msec)
    slat (nsec): min=510, max=102463, avg=609.73, stdev=341.94
    clat (usec): min=3, max=122, avg= 4.70, stdev= 1.06
     lat (usec): min=4, max=123, avg= 5.31, stdev= 1.15
    clat percentiles (nsec):
     |  1.00th=[ 4256],  5.00th=[ 4320], 10.00th=[ 4384], 20.00th=[ 4448],
     | 30.00th=[ 4512], 40.00th=[ 4512], 50.00th=[ 4576], 60.00th=[ 4640],
     | 70.00th=[ 4704], 80.00th=[ 4768], 90.00th=[ 4896], 95.00th=[ 4960],
     | 99.00th=[ 7584], 99.50th=[11200], 99.90th=[21376], 99.95th=[24448],
     | 99.99th=[30336]
   bw (  MiB/s): min= 1337, max= 1433, per=100.00%, avg=1408.96, stdev=25.47, samples=20
   iops        : min=342389, max=367060, avg=360694.75, stdev=6521.44, samples=20
  lat (usec)   : 4=0.01%, 10=99.43%, 20=0.45%, 50=0.11%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=46.10%, sys=53.88%, ctx=65, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3604818,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18397: Sun Dec 27 18:41:14 2026
  write: IOPS=4541, BW=17.7MiB/s (18.6MB/s)(177MiB/10001msec); 0 zone resets
    slat (nsec): min=621, max=27602, avg=2965.99, stdev=1536.10
    clat (usec): min=239, max=7890, avg=435.97, stdev=215.29
     lat (usec): min=240, max=7893, avg=438.93, stdev=215.20
    clat percentiles (usec):
     |  1.00th=[  269],  5.00th=[  289], 10.00th=[  306], 20.00th=[  334],
     | 30.00th=[  355], 40.00th=[  371], 50.00th=[  392], 60.00th=[  416],
     | 70.00th=[  445], 80.00th=[  506], 90.00th=[  611], 95.00th=[  676],
     | 99.00th=[  930], 99.50th=[ 1401], 99.90th=[ 3032], 99.95th=[ 4293],
     | 99.99th=[ 5604]
   bw (  KiB/s): min=16272, max=18808, per=100.00%, avg=18176.00, stdev=603.08, samples=20
   iops        : min= 4068, max= 4702, avg=4543.95, stdev=150.79, samples=20
  lat (usec)   : 250=0.03%, 500=79.40%, 750=17.93%, 1000=1.83%
  lat (msec)   : 2=0.43%, 4=0.33%, 10=0.06%
  cpu          : usr=4.77%, sys=4.50%, ctx=47214, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,45422,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1408MiB/s (1476MB/s), 1408MiB/s-1408MiB/s (1476MB/s-1476MB/s), io=13.8GiB (14.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=17.7MiB/s (18.6MB/s), 17.7MiB/s-17.7MiB/s (18.6MB/s-18.6MB/s), io=177MiB (186MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/108459, sectors=0/2186560, merge=0/159572, ticks=0/14190, in_queue=14192, util=34.04%
```
