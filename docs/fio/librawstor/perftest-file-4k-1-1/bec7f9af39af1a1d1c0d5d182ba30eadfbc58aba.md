[&lt; back](..)

# perftest-file-4k-1-1

2026-12-20 10:44:37

refs/heads/add/object-migrate

[bec7f9a](https://github.com/rawstor/librawstor/commit/bec7f9af39af1a1d1c0d5d182ba30eadfbc58aba)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16692: Sun Dec 20 10:43:33 2026
  read: IOPS=353k, BW=1380MiB/s (1448MB/s)(13.5GiB/10001msec)
    slat (nsec): min=400, max=88622, avg=476.05, stdev=218.01
    clat (nsec): min=1622, max=127128, avg=2156.15, stdev=519.72
     lat (nsec): min=2063, max=127609, avg=2632.20, stdev=569.03
    clat percentiles (nsec):
     |  1.00th=[ 1880],  5.00th=[ 1928], 10.00th=[ 1992], 20.00th=[ 2040],
     | 30.00th=[ 2064], 40.00th=[ 2096], 50.00th=[ 2128], 60.00th=[ 2160],
     | 70.00th=[ 2192], 80.00th=[ 2224], 90.00th=[ 2288], 95.00th=[ 2352],
     | 99.00th=[ 2576], 99.50th=[ 2864], 99.90th=[ 9536], 99.95th=[10944],
     | 99.99th=[17024]
   bw (  MiB/s): min= 1329, max= 1396, per=100.00%, avg=1381.41, stdev=15.84, samples=20
   iops        : min=340258, max=357442, avg=353641.55, stdev=4056.04, samples=20
  lat (usec)   : 2=11.44%, 4=88.27%, 10=0.22%, 20=0.07%, 50=0.01%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=38.49%, sys=61.49%, ctx=65, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3534420,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16697: Sun Dec 20 10:43:33 2026
  write: IOPS=3475, BW=13.6MiB/s (14.2MB/s)(136MiB/10001msec); 0 zone resets
    slat (nsec): min=641, max=17005, avg=1206.31, stdev=581.89
    clat (usec): min=177, max=31986, avg=285.95, stdev=499.22
     lat (usec): min=178, max=31987, avg=287.16, stdev=499.22
    clat percentiles (usec):
     |  1.00th=[  192],  5.00th=[  202], 10.00th=[  208], 20.00th=[  221],
     | 30.00th=[  237], 40.00th=[  253], 50.00th=[  265], 60.00th=[  277],
     | 70.00th=[  285], 80.00th=[  293], 90.00th=[  314], 95.00th=[  334],
     | 99.00th=[  578], 99.50th=[  971], 99.90th=[ 6128], 99.95th=[12256],
     | 99.99th=[25822]
   bw (  KiB/s): min=11248, max=15232, per=100.00%, avg=13906.95, stdev=985.95, samples=20
   iops        : min= 2812, max= 3808, avg=3476.65, stdev=246.57, samples=20
  lat (usec)   : 250=37.75%, 500=60.99%, 750=0.52%, 1000=0.27%
  lat (msec)   : 2=0.23%, 4=0.10%, 10=0.08%, 20=0.05%, 50=0.01%
  cpu          : usr=1.43%, sys=1.99%, ctx=34755, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,34755,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1380MiB/s (1448MB/s), 1380MiB/s-1380MiB/s (1448MB/s-1448MB/s), io=13.5GiB (14.5GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=13.6MiB/s (14.2MB/s), 13.6MiB/s-13.6MiB/s (14.2MB/s-14.2MB/s), io=136MiB (142MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/85020, sectors=8/1933456, merge=0/127818, ticks=25/28272, in_queue=28298, util=39.66%
```
