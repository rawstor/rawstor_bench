[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-06 21:20:09

refs/heads/main

[51a3982](https://github.com/rawstor/librawstor/commit/51a3982cac5d32a6e6a57ffa456bcfb0e0df4fec)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17229: Sun Dec  6 21:19:49 2026
  read: IOPS=24.6k, BW=96.2MiB/s (101MB/s)(962MiB/10001msec)
    slat (nsec): min=531, max=50861, avg=3666.46, stdev=1579.39
    clat (usec): min=40, max=1005, avg=76.65, stdev=20.69
     lat (usec): min=44, max=1013, avg=80.31, stdev=21.46
    clat percentiles (usec):
     |  1.00th=[   48],  5.00th=[   56], 10.00th=[   59], 20.00th=[   62],
     | 30.00th=[   65], 40.00th=[   68], 50.00th=[   72], 60.00th=[   76],
     | 70.00th=[   82], 80.00th=[   89], 90.00th=[  104], 95.00th=[  121],
     | 99.00th=[  145], 99.50th=[  153], 99.90th=[  174], 99.95th=[  192],
     | 99.99th=[  269]
   bw (  KiB/s): min=61595, max=112400, per=100.00%, avg=98590.70, stdev=14083.17, samples=20
   iops        : min=15398, max=28100, avg=24647.60, stdev=3520.88, samples=20
  lat (usec)   : 50=1.59%, 100=86.65%, 250=11.75%, 500=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=36.08%, sys=40.20%, ctx=143751, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=246360,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17231: Sun Dec  6 21:19:49 2026
  write: IOPS=3462, BW=13.5MiB/s (14.2MB/s)(135MiB/10001msec); 0 zone resets
    slat (nsec): min=901, max=125734, avg=9649.54, stdev=4247.96
    clat (usec): min=334, max=13087, avg=566.01, stdev=320.33
     lat (usec): min=338, max=13097, avg=575.66, stdev=320.09
    clat percentiles (usec):
     |  1.00th=[  375],  5.00th=[  400], 10.00th=[  416], 20.00th=[  441],
     | 30.00th=[  461], 40.00th=[  482], 50.00th=[  502], 60.00th=[  529],
     | 70.00th=[  562], 80.00th=[  652], 90.00th=[  775], 95.00th=[  848],
     | 99.00th=[ 1205], 99.50th=[ 2507], 99.90th=[ 4359], 99.95th=[ 5407],
     | 99.99th=[12518]
   bw (  KiB/s): min=13184, max=14296, per=100.00%, avg=13858.40, stdev=370.85, samples=20
   iops        : min= 3296, max= 3574, avg=3464.50, stdev=92.78, samples=20
  lat (usec)   : 500=49.82%, 750=38.35%, 1000=9.93%
  lat (msec)   : 2=1.37%, 4=0.41%, 10=0.11%, 20=0.01%
  cpu          : usr=9.87%, sys=10.45%, ctx=29389, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,34633,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=96.2MiB/s (101MB/s), 96.2MiB/s-96.2MiB/s (101MB/s-101MB/s), io=962MiB (1009MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=13.5MiB/s (14.2MB/s), 13.5MiB/s-13.5MiB/s (14.2MB/s-14.2MB/s), io=135MiB (142MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/83928, sectors=8/1962944, merge=0/137257, ticks=1/12073, in_queue=12074, util=30.45%
```
