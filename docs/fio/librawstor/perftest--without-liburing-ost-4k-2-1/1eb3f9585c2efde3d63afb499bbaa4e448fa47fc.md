[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-12 22:56:56

refs/heads/add/mds-reconfiguration-plans

[1eb3f95](https://github.com/rawstor/librawstor/commit/1eb3f9585c2efde3d63afb499bbaa4e448fa47fc)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17003: Sat Dec 12 22:56:12 2026
  read: IOPS=32.3k, BW=126MiB/s (132MB/s)(1262MiB/10001msec)
    slat (nsec): min=470, max=46850, avg=2411.47, stdev=1113.24
    clat (usec): min=29, max=2262, avg=59.04, stdev=15.45
     lat (usec): min=31, max=2264, avg=61.46, stdev=15.77
    clat percentiles (usec):
     |  1.00th=[   39],  5.00th=[   42], 10.00th=[   44], 20.00th=[   48],
     | 30.00th=[   51], 40.00th=[   54], 50.00th=[   58], 60.00th=[   62],
     | 70.00th=[   67], 80.00th=[   71], 90.00th=[   77], 95.00th=[   82],
     | 99.00th=[   95], 99.50th=[  101], 99.90th=[  116], 99.95th=[  123],
     | 99.99th=[  165]
   bw (  KiB/s): min=116304, max=141968, per=100.00%, avg=129273.80, stdev=6663.93, samples=20
   iops        : min=29076, max=35492, avg=32318.35, stdev=1665.98, samples=20
  lat (usec)   : 50=28.74%, 100=70.72%, 250=0.53%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=28.34%, sys=41.01%, ctx=200672, majf=0, minf=40
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=323031,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17006: Sat Dec 12 22:56:12 2026
  write: IOPS=2327, BW=9312KiB/s (9535kB/s)(90.9MiB/10001msec); 0 zone resets
    slat (nsec): min=751, max=38507, avg=5864.90, stdev=2241.39
    clat (usec): min=250, max=235683, avg=852.54, stdev=5502.95
     lat (usec): min=256, max=235688, avg=858.40, stdev=5502.98
    clat percentiles (usec):
     |  1.00th=[   281],  5.00th=[   306], 10.00th=[   322], 20.00th=[   351],
     | 30.00th=[   371], 40.00th=[   388], 50.00th=[   412], 60.00th=[   453],
     | 70.00th=[   529], 80.00th=[   611], 90.00th=[   693], 95.00th=[   857],
     | 99.00th=[  5735], 99.50th=[ 16450], 99.90th=[ 91751], 99.95th=[143655],
     | 99.99th=[217056]
   bw (  KiB/s): min= 1448, max=16976, per=100.00%, avg=9314.75, stdev=4706.10, samples=20
   iops        : min=  362, max= 4244, avg=2328.65, stdev=1176.54, samples=20
  lat (usec)   : 500=66.63%, 750=26.44%, 1000=3.00%
  lat (msec)   : 2=2.28%, 4=0.53%, 10=0.41%, 20=0.25%, 50=0.22%
  lat (msec)   : 100=0.17%, 250=0.07%
  cpu          : usr=3.86%, sys=4.69%, ctx=20392, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,23281,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=126MiB/s (132MB/s), 126MiB/s-126MiB/s (132MB/s-132MB/s), io=1262MiB (1323MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9312KiB/s (9535kB/s), 9312KiB/s-9312KiB/s (9535kB/s-9535kB/s), io=90.9MiB (95.4MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/53460, sectors=16/1298776, merge=0/82556, ticks=8/27005, in_queue=27013, util=42.92%
```
