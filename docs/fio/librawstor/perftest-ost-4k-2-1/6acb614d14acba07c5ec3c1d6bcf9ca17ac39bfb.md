[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-14 08:40:09

refs/heads/add/mds-writer-takeover

[6acb614](https://github.com/rawstor/librawstor/commit/6acb614d14acba07c5ec3c1d6bcf9ca17ac39bfb)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17205: Mon Dec 14 08:39:17 2026
  read: IOPS=25.8k, BW=101MiB/s (106MB/s)(1009MiB/10001msec)
    slat (nsec): min=621, max=69731, avg=4006.91, stdev=1574.17
    clat (usec): min=34, max=1249, avg=72.32, stdev=13.99
     lat (usec): min=37, max=1255, avg=76.33, stdev=14.09
    clat percentiles (usec):
     |  1.00th=[   38],  5.00th=[   51], 10.00th=[   62], 20.00th=[   66],
     | 30.00th=[   69], 40.00th=[   70], 50.00th=[   71], 60.00th=[   73],
     | 70.00th=[   76], 80.00th=[   82], 90.00th=[   88], 95.00th=[   95],
     | 99.00th=[  111], 99.50th=[  118], 99.90th=[  139], 99.95th=[  149],
     | 99.99th=[  202]
   bw (  KiB/s): min=97995, max=107406, per=100.00%, avg=103396.00, stdev=3127.00, samples=20
   iops        : min=24498, max=26851, avg=25848.85, stdev=781.80, samples=20
  lat (usec)   : 50=4.89%, 100=92.41%, 250=2.69%, 500=0.01%, 750=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=36.70%, sys=43.53%, ctx=107780, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=258361,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17286: Mon Dec 14 08:39:17 2026
  write: IOPS=3462, BW=13.5MiB/s (14.2MB/s)(135MiB/10001msec); 0 zone resets
    slat (nsec): min=962, max=60253, avg=9869.77, stdev=3680.09
    clat (usec): min=346, max=14830, avg=565.77, stdev=299.65
     lat (usec): min=355, max=14845, avg=575.64, stdev=299.44
    clat percentiles (usec):
     |  1.00th=[  383],  5.00th=[  408], 10.00th=[  424], 20.00th=[  453],
     | 30.00th=[  469], 40.00th=[  490], 50.00th=[  510], 60.00th=[  537],
     | 70.00th=[  578], 80.00th=[  644], 90.00th=[  717], 95.00th=[  799],
     | 99.00th=[ 1205], 99.50th=[ 2409], 99.90th=[ 3752], 99.95th=[ 5669],
     | 99.99th=[11338]
   bw (  KiB/s): min=13320, max=14360, per=100.00%, avg=13858.25, stdev=285.01, samples=20
   iops        : min= 3330, max= 3590, avg=3464.45, stdev=71.28, samples=20
  lat (usec)   : 500=45.72%, 750=46.72%, 1000=5.90%
  lat (msec)   : 2=1.02%, 4=0.55%, 10=0.08%, 20=0.01%
  cpu          : usr=10.42%, sys=10.50%, ctx=33263, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,34633,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=101MiB/s (106MB/s), 101MiB/s-101MiB/s (106MB/s-106MB/s), io=1009MiB (1058MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=13.5MiB/s (14.2MB/s), 13.5MiB/s-13.5MiB/s (14.2MB/s-14.2MB/s), io=135MiB (142MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=2/86550, sectors=16/2041784, merge=0/143795, ticks=1/12408, in_queue=12410, util=31.80%
```
