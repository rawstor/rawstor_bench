[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-19 14:21:26

refs/heads/fix/quorum-recovery

[d8ca73f](https://github.com/rawstor/librawstor/commit/d8ca73ffa7371eb9ac518ed9847d3f48ccbd3eaa)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16630: Sat Dec 19 14:19:14 2026
  read: IOPS=53.3k, BW=208MiB/s (219MB/s)(2084MiB/10001msec)
    slat (nsec): min=561, max=46910, avg=1859.40, stdev=535.33
    clat (usec): min=22, max=1393, avg=35.31, stdev= 7.68
     lat (usec): min=23, max=1396, avg=37.17, stdev= 7.77
    clat percentiles (nsec):
     |  1.00th=[23168],  5.00th=[23680], 10.00th=[24448], 20.00th=[29824],
     | 30.00th=[33024], 40.00th=[35072], 50.00th=[36096], 60.00th=[37120],
     | 70.00th=[38144], 80.00th=[39168], 90.00th=[41216], 95.00th=[46336],
     | 99.00th=[56064], 99.50th=[60160], 99.90th=[71168], 99.95th=[77312],
     | 99.99th=[99840]
   bw (  KiB/s): min=190188, max=219808, per=100.00%, avg=213510.30, stdev=8502.02, samples=20
   iops        : min=47547, max=54952, avg=53377.50, stdev=2125.48, samples=20
  lat (usec)   : 50=97.32%, 100=2.67%, 250=0.01%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=32.10%, sys=52.32%, ctx=222403, majf=0, minf=40
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=533510,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16634: Sat Dec 19 14:19:14 2026
  write: IOPS=3027, BW=11.8MiB/s (12.4MB/s)(118MiB/10001msec); 0 zone resets
    slat (nsec): min=831, max=33329, avg=6071.10, stdev=1917.27
    clat (usec): min=259, max=237467, avg=653.13, stdev=4927.30
     lat (usec): min=265, max=237474, avg=659.20, stdev=4927.29
    clat percentiles (usec):
     |  1.00th=[   285],  5.00th=[   302], 10.00th=[   318], 20.00th=[   338],
     | 30.00th=[   351], 40.00th=[   363], 50.00th=[   379], 60.00th=[   400],
     | 70.00th=[   445], 80.00th=[   498], 90.00th=[   562], 95.00th=[   644],
     | 99.00th=[  1827], 99.50th=[  8356], 99.90th=[ 62129], 99.95th=[131597],
     | 99.99th=[208667]
   bw (  KiB/s): min= 1968, max=18192, per=100.00%, avg=12117.10, stdev=4662.47, samples=20
   iops        : min=  492, max= 4548, avg=3029.20, stdev=1165.60, samples=20
  lat (usec)   : 500=80.06%, 750=16.71%, 1000=1.17%
  lat (msec)   : 2=1.11%, 4=0.25%, 10=0.30%, 20=0.18%, 50=0.12%
  lat (msec)   : 100=0.05%, 250=0.07%
  cpu          : usr=5.40%, sys=6.47%, ctx=29120, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,30282,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=208MiB/s (219MB/s), 208MiB/s-208MiB/s (219MB/s-219MB/s), io=2084MiB (2185MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.8MiB/s (12.4MB/s), 11.8MiB/s-11.8MiB/s (12.4MB/s-12.4MB/s), io=118MiB (124MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/75709, sectors=16/1717992, merge=0/113183, ticks=1/22896, in_queue=22897, util=40.04%
```
