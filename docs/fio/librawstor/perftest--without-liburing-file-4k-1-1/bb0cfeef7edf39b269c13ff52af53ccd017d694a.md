[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-30 18:21:12

refs/heads/rawlogstore/06-space-accounting

[bb0cfee](https://github.com/rawstor/librawstor/commit/bb0cfeef7edf39b269c13ff52af53ccd017d694a)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=3055: Wed Dec 30 18:14:27 2026
  read: IOPS=243k, BW=949MiB/s (995MB/s)(9494MiB/10001msec)
    slat (nsec): min=1623, max=80039, avg=1707.83, stdev=445.46
    clat (nsec): min=1693, max=67587, avg=2132.20, stdev=522.67
     lat (nsec): min=3376, max=85159, avg=3840.03, stdev=704.80
    clat percentiles (nsec):
     |  1.00th=[ 1912],  5.00th=[ 1960], 10.00th=[ 1976], 20.00th=[ 2008],
     | 30.00th=[ 2040], 40.00th=[ 2064], 50.00th=[ 2096], 60.00th=[ 2096],
     | 70.00th=[ 2128], 80.00th=[ 2160], 90.00th=[ 2256], 95.00th=[ 2352],
     | 99.00th=[ 2864], 99.50th=[ 3472], 99.90th=[11200], 99.95th=[11584],
     | 99.99th=[18560]
   bw (  KiB/s): min=960760, max=977936, per=100.00%, avg=972713.25, stdev=3984.66, samples=20
   iops        : min=240190, max=244484, avg=243178.20, stdev=996.14, samples=20
  lat (usec)   : 2=15.97%, 4=83.71%, 10=0.11%, 20=0.21%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=51.99%, sys=47.99%, ctx=82, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2430437,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=3067: Wed Dec 30 18:14:27 2026
  write: IOPS=2751, BW=10.7MiB/s (11.3MB/s)(108MiB/10001msec); 0 zone resets
    slat (nsec): min=3175, max=49452, avg=4889.14, stdev=1368.75
    clat (usec): min=245, max=9242, avg=357.15, stdev=163.65
     lat (usec): min=250, max=9248, avg=362.04, stdev=163.68
    clat percentiles (usec):
     |  1.00th=[  260],  5.00th=[  273], 10.00th=[  281], 20.00th=[  297],
     | 30.00th=[  318], 40.00th=[  326], 50.00th=[  338], 60.00th=[  351],
     | 70.00th=[  367], 80.00th=[  388], 90.00th=[  420], 95.00th=[  465],
     | 99.00th=[  660], 99.50th=[  914], 99.90th=[ 2311], 99.95th=[ 2769],
     | 99.99th=[ 6849]
   bw (  KiB/s): min= 9584, max=11664, per=100.00%, avg=11012.25, stdev=494.71, samples=20
   iops        : min= 2396, max= 2916, avg=2753.00, stdev=123.65, samples=20
  lat (usec)   : 250=0.09%, 500=96.61%, 750=2.62%, 1000=0.19%
  lat (msec)   : 2=0.29%, 4=0.16%, 10=0.03%
  cpu          : usr=3.64%, sys=2.93%, ctx=27530, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,27522,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=949MiB/s (995MB/s), 949MiB/s-949MiB/s (995MB/s-995MB/s), io=9494MiB (9955MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.7MiB/s (11.3MB/s), 10.7MiB/s-10.7MiB/s (11.3MB/s-11.3MB/s), io=108MiB (113MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=30/70320, sectors=480/1574696, merge=30/106371, ticks=8/9148, in_queue=9156, util=34.17%
```
