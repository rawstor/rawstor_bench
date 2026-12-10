[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-10 12:33:26

refs/heads/code-coverage-agent/fix-188633334-911583424-134481b2-0f96-4fd1-aefa-790962ba3f62

[c2927cd](https://github.com/rawstor/librawstor/commit/c2927cdfcaea03dec45c6b954eb6e9fb66dbfdf0)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16998: Thu Dec 10 12:31:42 2026
  read: IOPS=17.4k, BW=67.9MiB/s (71.2MB/s)(679MiB/10001msec)
    slat (nsec): min=1669, max=52370, avg=2069.54, stdev=758.23
    clat (usec): min=33, max=788, avg=55.06, stdev=11.93
     lat (usec): min=35, max=791, avg=57.13, stdev=11.95
    clat percentiles (usec):
     |  1.00th=[   36],  5.00th=[   38], 10.00th=[   40], 20.00th=[   43],
     | 30.00th=[   48], 40.00th=[   54], 50.00th=[   56], 60.00th=[   58],
     | 70.00th=[   61], 80.00th=[   67], 90.00th=[   70], 95.00th=[   74],
     | 99.00th=[   85], 99.50th=[   92], 99.90th=[  112], 99.95th=[  125],
     | 99.99th=[  157]
   bw (  KiB/s): min=60776, max=88785, per=100.00%, avg=69615.80, stdev=6476.76, samples=20
   iops        : min=15194, max=22196, avg=17403.80, stdev=1619.16, samples=20
  lat (usec)   : 50=31.52%, 100=68.27%, 250=0.21%, 500=0.01%, 1000=0.01%
  cpu          : usr=16.80%, sys=17.94%, ctx=173949, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=173942,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17001: Thu Dec 10 12:31:42 2026
  write: IOPS=1597, BW=6390KiB/s (6543kB/s)(62.4MiB/10001msec); 0 zone resets
    slat (nsec): min=2386, max=45598, avg=3913.66, stdev=1798.95
    clat (usec): min=395, max=19353, avg=621.50, stdev=199.49
     lat (usec): min=398, max=19357, avg=625.42, stdev=199.53
    clat percentiles (usec):
     |  1.00th=[  449],  5.00th=[  482], 10.00th=[  502], 20.00th=[  529],
     | 30.00th=[  553], 40.00th=[  578], 50.00th=[  611], 60.00th=[  644],
     | 70.00th=[  676], 80.00th=[  701], 90.00th=[  742], 95.00th=[  775],
     | 99.00th=[  873], 99.50th=[  988], 99.90th=[ 1942], 99.95th=[ 3458],
     | 99.99th=[ 6456]
   bw (  KiB/s): min= 5627, max= 6952, per=100.00%, avg=6393.05, stdev=331.18, samples=20
   iops        : min= 1406, max= 1738, avg=1598.20, stdev=82.87, samples=20
  lat (usec)   : 500=9.86%, 750=81.75%, 1000=7.91%
  lat (msec)   : 2=0.41%, 4=0.04%, 10=0.03%, 20=0.01%
  cpu          : usr=1.93%, sys=2.65%, ctx=15977, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,15976,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=67.9MiB/s (71.2MB/s), 67.9MiB/s-67.9MiB/s (71.2MB/s-71.2MB/s), io=679MiB (712MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=6390KiB/s (6543kB/s), 6390KiB/s-6390KiB/s (6543kB/s-6543kB/s), io=62.4MiB (65.4MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/40443, sectors=16/1003696, merge=0/60905, ticks=1/18867, in_queue=18869, util=38.70%
```
