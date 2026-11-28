[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-11-28 15:17:39

refs/heads/ref/mds-database

[c42dca2](https://github.com/rawstor/librawstor/commit/c42dca22311ccdacf33ffbb8cdd12f5e770efb61)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17010: Sat Nov 28 15:17:13 2026
  read: IOPS=439k, BW=1714MiB/s (1797MB/s)(16.7GiB/10001msec)
    slat (nsec): min=241, max=49378, avg=390.00, stdev=207.60
    clat (usec): min=2, max=107, avg= 3.98, stdev= 1.18
     lat (usec): min=2, max=108, avg= 4.37, stdev= 1.19
    clat percentiles (nsec):
     |  1.00th=[ 2480],  5.00th=[ 2640], 10.00th=[ 2768], 20.00th=[ 3216],
     | 30.00th=[ 3472], 40.00th=[ 3728], 50.00th=[ 3856], 60.00th=[ 3984],
     | 70.00th=[ 4128], 80.00th=[ 4448], 90.00th=[ 5024], 95.00th=[ 6240],
     | 99.00th=[ 6944], 99.50th=[ 8032], 99.90th=[15040], 99.95th=[16320],
     | 99.99th=[21376]
   bw (  MiB/s): min= 1686, max= 1730, per=100.00%, avg=1714.72, stdev= 9.63, samples=20
   iops        : min=431651, max=442961, avg=438968.10, stdev=2464.76, samples=20
  lat (usec)   : 4=62.40%, 10=37.15%, 20=0.43%, 50=0.01%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=54.64%, sys=45.35%, ctx=80, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4387217,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17012: Sat Nov 28 15:17:13 2026
  write: IOPS=2316, BW=9267KiB/s (9489kB/s)(90.5MiB/10001msec); 0 zone resets
    slat (nsec): min=537, max=40330, avg=1702.61, stdev=2109.64
    clat (usec): min=318, max=5479, avg=860.65, stdev=235.31
     lat (usec): min=320, max=5480, avg=862.36, stdev=235.12
    clat percentiles (usec):
     |  1.00th=[  363],  5.00th=[  420], 10.00th=[  515], 20.00th=[  766],
     | 30.00th=[  799], 40.00th=[  824], 50.00th=[  848], 60.00th=[  873],
     | 70.00th=[  906], 80.00th=[  947], 90.00th=[ 1172], 95.00th=[ 1287],
     | 99.00th=[ 1450], 99.50th=[ 1549], 99.90th=[ 2245], 99.95th=[ 3392],
     | 99.99th=[ 4359]
   bw (  KiB/s): min= 8824, max= 9680, per=100.00%, avg=9270.85, stdev=234.90, samples=20
   iops        : min= 2206, max= 2420, avg=2317.60, stdev=58.70, samples=20
  lat (usec)   : 500=9.73%, 750=6.83%, 1000=68.37%
  lat (msec)   : 2=14.95%, 4=0.10%, 10=0.02%
  cpu          : usr=1.72%, sys=6.90%, ctx=46487, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,23168,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1714MiB/s (1797MB/s), 1714MiB/s-1714MiB/s (1797MB/s-1797MB/s), io=16.7GiB (18.0GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9267KiB/s (9489kB/s), 9267KiB/s-9267KiB/s (9489kB/s-9489kB/s), io=90.5MiB (94.9MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=4/59074, sectors=80/1374232, merge=0/88929, ticks=1/20379, in_queue=20381, util=43.48%
```
