[&lt; back](..)

# perftest-file-4k-1-1

2026-12-27 18:41:48

refs/heads/add/rawrdma-plugin

[0bd6e3b](https://github.com/rawstor/librawstor/commit/0bd6e3bd5fd9c7b52f4b0995c6fdf8dc3a7a7f9e)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18138: Sun Dec 27 18:39:48 2026
  read: IOPS=580k, BW=2266MiB/s (2376MB/s)(22.1GiB/10001msec)
    slat (nsec): min=285, max=52239, avg=383.68, stdev=315.07
    clat (nsec): min=751, max=71658, avg=1214.49, stdev=590.36
     lat (nsec): min=1059, max=71982, avg=1598.17, stdev=691.41
    clat percentiles (nsec):
     |  1.00th=[  948],  5.00th=[  996], 10.00th=[ 1020], 20.00th=[ 1064],
     | 30.00th=[ 1112], 40.00th=[ 1144], 50.00th=[ 1176], 60.00th=[ 1208],
     | 70.00th=[ 1256], 80.00th=[ 1304], 90.00th=[ 1384], 95.00th=[ 1448],
     | 99.00th=[ 1624], 99.50th=[ 1752], 99.90th=[13504], 99.95th=[14656],
     | 99.99th=[25728]
   bw (  MiB/s): min= 2151, max= 2296, per=100.00%, avg=2266.49, stdev=28.90, samples=20
   iops        : min=550814, max=587824, avg=580220.55, stdev=7398.35, samples=20
  lat (nsec)   : 1000=5.69%
  lat (usec)   : 2=93.97%, 4=0.13%, 10=0.08%, 20=0.12%, 50=0.02%
  lat (usec)   : 100=0.01%
  cpu          : usr=44.92%, sys=55.06%, ctx=49, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5800291,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18142: Sun Dec 27 18:39:48 2026
  write: IOPS=1681, BW=6725KiB/s (6886kB/s)(65.7MiB/10001msec); 0 zone resets
    slat (nsec): min=1070, max=23509, avg=1833.88, stdev=1173.92
    clat (usec): min=351, max=23104, avg=592.32, stdev=226.17
     lat (usec): min=354, max=23106, avg=594.16, stdev=226.18
    clat percentiles (usec):
     |  1.00th=[  420],  5.00th=[  449], 10.00th=[  469], 20.00th=[  502],
     | 30.00th=[  523], 40.00th=[  545], 50.00th=[  570], 60.00th=[  611],
     | 70.00th=[  652], 80.00th=[  685], 90.00th=[  725], 95.00th=[  750],
     | 99.00th=[  816], 99.50th=[  865], 99.90th=[ 1336], 99.95th=[ 2114],
     | 99.99th=[11994]
   bw (  KiB/s): min= 6256, max= 7118, per=100.00%, avg=6728.50, stdev=252.10, samples=20
   iops        : min= 1564, max= 1779, avg=1682.05, stdev=62.96, samples=20
  lat (usec)   : 500=20.10%, 750=75.20%, 1000=4.47%
  lat (msec)   : 2=0.18%, 4=0.04%, 10=0.01%, 20=0.01%, 50=0.01%
  cpu          : usr=1.11%, sys=1.26%, ctx=16815, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,16814,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=2266MiB/s (2376MB/s), 2266MiB/s-2266MiB/s (2376MB/s-2376MB/s), io=22.1GiB (23.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=6725KiB/s (6886kB/s), 6725KiB/s-6725KiB/s (6886kB/s-6886kB/s), io=65.7MiB (68.9MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/42194, sectors=16/891912, merge=0/63859, ticks=1/11384, in_queue=11388, util=39.04%
```
