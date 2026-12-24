[&lt; back](..)

# perftest-file-4k-1-1

2026-12-24 21:16:38

refs/heads/del/vhost-qemu

[b0b82ae](https://github.com/rawstor/librawstor/commit/b0b82ae705ecfa7bbaeddfdcdb6e938d1c7c9045)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16902: Thu Dec 24 21:15:54 2026
  read: IOPS=434k, BW=1697MiB/s (1779MB/s)(16.6GiB/10001msec)
    slat (nsec): min=412, max=68288, avg=496.76, stdev=321.72
    clat (nsec): min=1123, max=58362, avg=1588.82, stdev=564.68
     lat (nsec): min=1558, max=74638, avg=2085.58, stdev=670.95
    clat percentiles (nsec):
     |  1.00th=[ 1304],  5.00th=[ 1368], 10.00th=[ 1416], 20.00th=[ 1464],
     | 30.00th=[ 1496], 40.00th=[ 1528], 50.00th=[ 1560], 60.00th=[ 1592],
     | 70.00th=[ 1624], 80.00th=[ 1656], 90.00th=[ 1720], 95.00th=[ 1768],
     | 99.00th=[ 1976], 99.50th=[ 2224], 99.90th=[10816], 99.95th=[12608],
     | 99.99th=[25984]
   bw (  MiB/s): min= 1661, max= 1724, per=100.00%, avg=1697.64, stdev=13.59, samples=20
   iops        : min=425348, max=441366, avg=434595.85, stdev=3479.58, samples=20
  lat (usec)   : 2=99.10%, 4=0.64%, 10=0.09%, 20=0.16%, 50=0.02%
  lat (usec)   : 100=0.01%
  cpu          : usr=47.27%, sys=52.72%, ctx=59, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4343732,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16905: Thu Dec 24 21:15:54 2026
  write: IOPS=2237, BW=8950KiB/s (9164kB/s)(87.4MiB/10001msec); 0 zone resets
    slat (nsec): min=1131, max=27609, avg=1729.32, stdev=988.27
    clat (usec): min=305, max=1728, avg=444.55, stdev=55.84
     lat (usec): min=306, max=1730, avg=446.28, stdev=55.92
    clat percentiles (usec):
     |  1.00th=[  355],  5.00th=[  371], 10.00th=[  383], 20.00th=[  400],
     | 30.00th=[  416], 40.00th=[  429], 50.00th=[  441], 60.00th=[  453],
     | 70.00th=[  465], 80.00th=[  482], 90.00th=[  506], 95.00th=[  537],
     | 99.00th=[  603], 99.50th=[  676], 99.90th=[  848], 99.95th=[  906],
     | 99.99th=[ 1303]
   bw (  KiB/s): min= 8552, max= 9280, per=100.00%, avg=8953.55, stdev=178.88, samples=20
   iops        : min= 2138, max= 2320, avg=2238.30, stdev=44.70, samples=20
  lat (usec)   : 500=88.13%, 750=11.57%, 1000=0.28%
  lat (msec)   : 2=0.03%
  cpu          : usr=1.56%, sys=1.39%, ctx=22461, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,22376,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1697MiB/s (1779MB/s), 1697MiB/s-1697MiB/s (1779MB/s-1779MB/s), io=16.6GiB (17.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8950KiB/s (9164kB/s), 8950KiB/s-8950KiB/s (9164kB/s-9164kB/s), io=87.4MiB (91.7MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=14/57442, sectors=528/1375848, merge=0/86360, ticks=24/21945, in_queue=21973, util=40.90%
```
