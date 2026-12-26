[&lt; back](..)

# perftest-file-4k-2-1

2026-12-26 20:57:23

refs/heads/add/register-user-data

[9fa94a3](https://github.com/rawstor/librawstor/commit/9fa94a3a3b7eaa0937caaaf575afdc82e0e8ad91)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16909: Sat Dec 26 20:55:42 2026
  read: IOPS=375k, BW=1465MiB/s (1536MB/s)(14.3GiB/10001msec)
    slat (nsec): min=501, max=46267, avg=588.98, stdev=260.28
    clat (nsec): min=3797, max=104134, avg=4503.74, stdev=805.29
     lat (nsec): min=4389, max=104655, avg=5092.72, stdev=863.70
    clat percentiles (nsec):
     |  1.00th=[ 4128],  5.00th=[ 4192], 10.00th=[ 4256], 20.00th=[ 4320],
     | 30.00th=[ 4320], 40.00th=[ 4384], 50.00th=[ 4384], 60.00th=[ 4448],
     | 70.00th=[ 4512], 80.00th=[ 4576], 90.00th=[ 4640], 95.00th=[ 4768],
     | 99.00th=[ 6688], 99.50th=[ 9664], 99.90th=[14400], 99.95th=[18816],
     | 99.99th=[23936]
   bw (  MiB/s): min= 1444, max= 1483, per=100.00%, avg=1465.60, stdev=11.68, samples=20
   iops        : min=369775, max=379768, avg=375192.55, stdev=2990.68, samples=20
  lat (usec)   : 4=0.02%, 10=99.50%, 20=0.45%, 50=0.04%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=46.62%, sys=53.35%, ctx=67, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3749932,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16913: Sat Dec 26 20:55:42 2026
  write: IOPS=4421, BW=17.3MiB/s (18.1MB/s)(173MiB/10001msec); 0 zone resets
    slat (nsec): min=611, max=28593, avg=2643.64, stdev=1366.79
    clat (usec): min=238, max=6561, avg=448.32, stdev=233.96
     lat (usec): min=242, max=6564, avg=450.96, stdev=233.90
    clat percentiles (usec):
     |  1.00th=[  273],  5.00th=[  293], 10.00th=[  310], 20.00th=[  338],
     | 30.00th=[  359], 40.00th=[  383], 50.00th=[  404], 60.00th=[  424],
     | 70.00th=[  457], 80.00th=[  523], 90.00th=[  619], 95.00th=[  701],
     | 99.00th=[  996], 99.50th=[ 1696], 99.90th=[ 3490], 99.95th=[ 4015],
     | 99.99th=[ 5800]
   bw (  KiB/s): min=16712, max=18520, per=100.00%, avg=17694.95, stdev=498.67, samples=20
   iops        : min= 4178, max= 4630, avg=4423.60, stdev=124.71, samples=20
  lat (usec)   : 250=0.04%, 500=77.41%, 750=19.24%, 1000=2.34%
  lat (msec)   : 2=0.55%, 4=0.37%, 10=0.05%
  cpu          : usr=4.00%, sys=4.54%, ctx=46028, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,44221,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1465MiB/s (1536MB/s), 1465MiB/s-1465MiB/s (1536MB/s-1536MB/s), io=14.3GiB (15.4GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=17.3MiB/s (18.1MB/s), 17.3MiB/s-17.3MiB/s (18.1MB/s-18.1MB/s), io=173MiB (181MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=14/105730, sectors=528/2335992, merge=0/155649, ticks=7/14398, in_queue=14406, util=35.27%
```
