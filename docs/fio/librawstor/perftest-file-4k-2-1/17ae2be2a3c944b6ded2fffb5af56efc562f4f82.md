[&lt; back](..)

# perftest-file-4k-2-1

2026-12-27 23:41:20

refs/heads/worktree-fix-tests-nofile-limit

[17ae2be](https://github.com/rawstor/librawstor/commit/17ae2be2a3c944b6ded2fffb5af56efc562f4f82)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18111: Sun Dec 27 23:02:59 2026
  read: IOPS=455k, BW=1778MiB/s (1864MB/s)(17.4GiB/10001msec)
    slat (nsec): min=378, max=375694, avg=562.39, stdev=395.53
    clat (usec): min=2, max=383, avg= 3.63, stdev= 1.04
     lat (usec): min=3, max=397, avg= 4.20, stdev= 1.15
    clat percentiles (nsec):
     |  1.00th=[ 3152],  5.00th=[ 3280], 10.00th=[ 3344], 20.00th=[ 3408],
     | 30.00th=[ 3472], 40.00th=[ 3504], 50.00th=[ 3568], 60.00th=[ 3600],
     | 70.00th=[ 3664], 80.00th=[ 3728], 90.00th=[ 3824], 95.00th=[ 3920],
     | 99.00th=[ 4640], 99.50th=[ 7648], 99.90th=[18048], 99.95th=[24704],
     | 99.99th=[38144]
   bw (  MiB/s): min= 1727, max= 1800, per=100.00%, avg=1778.72, stdev=18.68, samples=20
   iops        : min=442172, max=461040, avg=455351.60, stdev=4782.32, samples=20
  lat (usec)   : 4=96.96%, 10=2.58%, 20=0.39%, 50=0.07%, 100=0.01%
  lat (usec)   : 250=0.01%, 500=0.01%
  cpu          : usr=50.38%, sys=49.60%, ctx=55, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4551298,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18114: Sun Dec 27 23:02:59 2026
  write: IOPS=3363, BW=13.1MiB/s (13.8MB/s)(131MiB/10001msec); 0 zone resets
    slat (nsec): min=642, max=53836, avg=2833.36, stdev=2406.54
    clat (usec): min=291, max=7248, avg=590.88, stdev=182.02
     lat (usec): min=294, max=7251, avg=593.71, stdev=181.87
    clat percentiles (usec):
     |  1.00th=[  343],  5.00th=[  375], 10.00th=[  400], 20.00th=[  437],
     | 30.00th=[  474], 40.00th=[  515], 50.00th=[  553], 60.00th=[  594],
     | 70.00th=[  652], 80.00th=[  758], 90.00th=[  848], 95.00th=[  914],
     | 99.00th=[ 1045], 99.50th=[ 1106], 99.90th=[ 1336], 99.95th=[ 1549],
     | 99.99th=[ 2540]
   bw (  KiB/s): min=12248, max=14352, per=100.00%, avg=13458.15, stdev=514.13, samples=20
   iops        : min= 3062, max= 3588, avg=3364.45, stdev=128.52, samples=20
  lat (usec)   : 500=36.73%, 750=42.61%, 1000=18.96%
  lat (msec)   : 2=1.67%, 4=0.02%, 10=0.01%
  cpu          : usr=3.64%, sys=2.30%, ctx=32598, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,33634,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1778MiB/s (1864MB/s), 1778MiB/s-1778MiB/s (1864MB/s-1864MB/s), io=17.4GiB (18.6GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=13.1MiB/s (13.8MB/s), 13.1MiB/s-13.1MiB/s (13.8MB/s-13.8MB/s), io=131MiB (138MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/79124, sectors=16/1606864, merge=0/117074, ticks=2/16098, in_queue=16102, util=38.78%
```
