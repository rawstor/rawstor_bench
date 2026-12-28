[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-28 18:04:57

refs/heads/fix/test-mirror-dynamic-ports

[ab99cf1](https://github.com/rawstor/librawstor/commit/ab99cf175baa5da0cd3162e7e2ea28fef3775fdb)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18856: Mon Dec 28 18:00:33 2026
  read: IOPS=72.7k, BW=284MiB/s (298MB/s)(2841MiB/10001msec)
    slat (nsec): min=420, max=425725, avg=1258.15, stdev=913.09
    clat (usec): min=18, max=614, avg=26.08, stdev=10.35
     lat (usec): min=19, max=615, avg=27.34, stdev=10.47
    clat percentiles (usec):
     |  1.00th=[   19],  5.00th=[   20], 10.00th=[   20], 20.00th=[   21],
     | 30.00th=[   24], 40.00th=[   25], 50.00th=[   26], 60.00th=[   28],
     | 70.00th=[   29], 80.00th=[   30], 90.00th=[   31], 95.00th=[   32],
     | 99.00th=[   40], 99.50th=[   45], 99.90th=[  196], 99.95th=[  237],
     | 99.99th=[  355]
   bw (  KiB/s): min=270280, max=304536, per=100.00%, avg=291013.00, stdev=8947.18, samples=20
   iops        : min=67570, max=76134, avg=72753.10, stdev=2236.84, samples=20
  lat (usec)   : 20=16.53%, 50=83.12%, 100=0.11%, 250=0.19%, 500=0.04%
  lat (usec)   : 750=0.01%
  cpu          : usr=28.77%, sys=58.43%, ctx=267409, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=727169,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18861: Mon Dec 28 18:00:33 2026
  write: IOPS=5331, BW=20.8MiB/s (21.8MB/s)(208MiB/10001msec); 0 zone resets
    slat (nsec): min=510, max=153598, avg=2654.24, stdev=1385.51
    clat (usec): min=236, max=2588, avg=372.02, stdev=107.06
     lat (usec): min=238, max=2673, avg=374.67, stdev=107.03
    clat percentiles (usec):
     |  1.00th=[  260],  5.00th=[  277], 10.00th=[  289], 20.00th=[  306],
     | 30.00th=[  322], 40.00th=[  334], 50.00th=[  347], 60.00th=[  363],
     | 70.00th=[  383], 80.00th=[  416], 90.00th=[  498], 95.00th=[  553],
     | 99.00th=[  676], 99.50th=[  807], 99.90th=[ 1614], 99.95th=[ 2008],
     | 99.99th=[ 2376]
   bw (  KiB/s): min=19703, max=22208, per=100.00%, avg=21337.55, stdev=584.59, samples=20
   iops        : min= 4925, max= 5552, avg=5334.25, stdev=146.24, samples=20
  lat (usec)   : 250=0.20%, 500=89.96%, 750=9.22%, 1000=0.37%
  lat (msec)   : 2=0.20%, 4=0.05%
  cpu          : usr=3.76%, sys=7.64%, ctx=49632, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,53324,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=284MiB/s (298MB/s), 284MiB/s-284MiB/s (298MB/s-298MB/s), io=2841MiB (2978MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=20.8MiB/s (21.8MB/s), 20.8MiB/s-20.8MiB/s (21.8MB/s-21.8MB/s), io=208MiB (218MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/125456, sectors=8/2653168, merge=0/199894, ticks=1/16978, in_queue=16979, util=34.33%
```
