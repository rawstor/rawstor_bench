[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-10 12:33:25

refs/heads/code-coverage-agent/fix-188633334-911583424-134481b2-0f96-4fd1-aefa-790962ba3f62

[c2927cd](https://github.com/rawstor/librawstor/commit/c2927cdfcaea03dec45c6b954eb6e9fb66dbfdf0)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17226: Thu Dec 10 12:31:56 2026
  read: IOPS=349k, BW=1364MiB/s (1430MB/s)(13.3GiB/10001msec)
    slat (nsec): min=411, max=41848, avg=555.13, stdev=300.29
    clat (usec): min=2, max=506, avg= 4.93, stdev= 1.60
     lat (usec): min=3, max=507, avg= 5.49, stdev= 1.65
    clat percentiles (nsec):
     |  1.00th=[ 3152],  5.00th=[ 3312], 10.00th=[ 3472], 20.00th=[ 4128],
     | 30.00th=[ 4448], 40.00th=[ 4576], 50.00th=[ 4640], 60.00th=[ 4768],
     | 70.00th=[ 4896], 80.00th=[ 5152], 90.00th=[ 7392], 95.00th=[ 7904],
     | 99.00th=[ 9152], 99.50th=[13376], 99.90th=[19072], 99.95th=[23424],
     | 99.99th=[29824]
   bw (  MiB/s): min= 1315, max= 1400, per=100.00%, avg=1364.94, stdev=16.91, samples=20
   iops        : min=336805, max=358400, avg=349425.75, stdev=4328.37, samples=20
  lat (usec)   : 4=18.68%, 10=80.45%, 20=0.78%, 50=0.09%, 100=0.01%
  lat (usec)   : 500=0.01%, 750=0.01%
  cpu          : usr=55.68%, sys=44.30%, ctx=65, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3492658,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17256: Thu Dec 10 12:31:56 2026
  write: IOPS=2913, BW=11.4MiB/s (11.9MB/s)(114MiB/10001msec); 0 zone resets
    slat (nsec): min=611, max=26069, avg=2045.20, stdev=1337.39
    clat (usec): min=230, max=21453, avg=683.45, stdev=443.04
     lat (usec): min=233, max=21454, avg=685.49, stdev=442.90
    clat percentiles (usec):
     |  1.00th=[  265],  5.00th=[  322], 10.00th=[  433], 20.00th=[  562],
     | 30.00th=[  594], 40.00th=[  619], 50.00th=[  644], 60.00th=[  668],
     | 70.00th=[  701], 80.00th=[  758], 90.00th=[  930], 95.00th=[ 1045],
     | 99.00th=[ 1729], 99.50th=[ 2212], 99.90th=[ 2900], 99.95th=[ 5473],
     | 99.99th=[20841]
   bw (  KiB/s): min=11006, max=12176, per=100.00%, avg=11656.90, stdev=355.78, samples=20
   iops        : min= 2751, max= 3044, avg=2914.15, stdev=89.06, samples=20
  lat (usec)   : 250=0.32%, 500=10.86%, 750=68.02%, 1000=14.25%
  lat (msec)   : 2=5.86%, 4=0.63%, 10=0.03%, 20=0.01%, 50=0.02%
  cpu          : usr=2.54%, sys=10.21%, ctx=58606, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,29133,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1364MiB/s (1430MB/s), 1364MiB/s-1364MiB/s (1430MB/s-1430MB/s), io=13.3GiB (14.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.4MiB/s (11.9MB/s), 11.4MiB/s-11.4MiB/s (11.9MB/s-11.9MB/s), io=114MiB (119MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=7/74605, sectors=232/1690824, merge=0/112548, ticks=2/10237, in_queue=10241, util=37.83%
```
