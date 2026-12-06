[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-06 21:57:51

refs/heads/docs/migration-membership

[d360fcf](https://github.com/rawstor/librawstor/commit/d360fcfd17bb22012f1bcca4bcdfaaabe4b29852)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17159: Sun Dec  6 21:57:18 2026
  read: IOPS=26.0k, BW=101MiB/s (106MB/s)(1014MiB/10001msec)
    slat (nsec): min=501, max=69760, avg=3603.37, stdev=1490.52
    clat (usec): min=33, max=1164, avg=72.54, stdev=13.36
     lat (usec): min=35, max=1169, avg=76.15, stdev=13.50
    clat percentiles (usec):
     |  1.00th=[   37],  5.00th=[   54], 10.00th=[   62], 20.00th=[   67],
     | 30.00th=[   69], 40.00th=[   70], 50.00th=[   71], 60.00th=[   73],
     | 70.00th=[   78], 80.00th=[   82], 90.00th=[   88], 95.00th=[   95],
     | 99.00th=[  111], 99.50th=[  118], 99.90th=[  139], 99.95th=[  149],
     | 99.99th=[  176]
   bw (  KiB/s): min=96553, max=108632, per=100.00%, avg=103919.10, stdev=4024.74, samples=20
   iops        : min=24138, max=27158, avg=25979.70, stdev=1006.24, samples=20
  lat (usec)   : 50=4.20%, 100=93.07%, 250=2.74%, 500=0.01%, 750=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=34.68%, sys=43.20%, ctx=113746, majf=0, minf=44
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=259671,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17165: Sun Dec  6 21:57:18 2026
  write: IOPS=3660, BW=14.3MiB/s (15.0MB/s)(143MiB/10011msec); 0 zone resets
    slat (nsec): min=941, max=53881, avg=9946.94, stdev=3710.80
    clat (usec): min=308, max=11953, avg=534.35, stdev=246.18
     lat (usec): min=317, max=11965, avg=544.30, stdev=245.96
    clat percentiles (usec):
     |  1.00th=[  371],  5.00th=[  396], 10.00th=[  412], 20.00th=[  433],
     | 30.00th=[  453], 40.00th=[  469], 50.00th=[  490], 60.00th=[  515],
     | 70.00th=[  562], 80.00th=[  611], 90.00th=[  685], 95.00th=[  750],
     | 99.00th=[ 1004], 99.50th=[ 1500], 99.90th=[ 2769], 99.95th=[ 4752],
     | 99.99th=[10814]
   bw (  KiB/s): min=14136, max=15040, per=100.00%, avg=14663.00, stdev=319.31, samples=20
   iops        : min= 3534, max= 3760, avg=3665.70, stdev=79.78, samples=20
  lat (usec)   : 500=54.82%, 750=40.27%, 1000=3.91%
  lat (msec)   : 2=0.62%, 4=0.33%, 10=0.04%, 20=0.02%
  cpu          : usr=9.57%, sys=12.31%, ctx=35155, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,36644,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=101MiB/s (106MB/s), 101MiB/s-101MiB/s (106MB/s-106MB/s), io=1014MiB (1064MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.3MiB/s (15.0MB/s), 14.3MiB/s-14.3MiB/s (15.0MB/s-15.0MB/s), io=143MiB (150MB), run=10011-10011msec

Disk stats (read/write):
  sda: ios=1/91844, sectors=8/2108368, merge=0/149114, ticks=4/12079, in_queue=12085, util=31.69%
```
