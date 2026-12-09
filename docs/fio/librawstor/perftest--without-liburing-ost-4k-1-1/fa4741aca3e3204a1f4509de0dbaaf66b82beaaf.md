[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-09 16:48:59

refs/heads/add/mds-membership-records

[fa4741a](https://github.com/rawstor/librawstor/commit/fa4741aca3e3204a1f4509de0dbaaf66b82beaaf)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17263: Wed Dec  9 16:48:17 2026
  read: IOPS=9530, BW=37.2MiB/s (39.0MB/s)(372MiB/10001msec)
    slat (usec): min=3, max=116, avg= 4.95, stdev= 1.93
    clat (usec): min=72, max=2921, avg=98.59, stdev=22.08
     lat (usec): min=75, max=2925, avg=103.54, stdev=22.61
    clat percentiles (usec):
     |  1.00th=[   77],  5.00th=[   79], 10.00th=[   80], 20.00th=[   83],
     | 30.00th=[   85], 40.00th=[   91], 50.00th=[  102], 60.00th=[  104],
     | 70.00th=[  106], 80.00th=[  110], 90.00th=[  117], 95.00th=[  127],
     | 99.00th=[  145], 99.50th=[  157], 99.90th=[  221], 99.95th=[  258],
     | 99.99th=[  619]
   bw (  KiB/s): min=34352, max=41971, per=100.00%, avg=38145.00, stdev=2120.91, samples=20
   iops        : min= 8588, max=10492, avg=9536.15, stdev=530.17, samples=20
  lat (usec)   : 100=47.59%, 250=52.35%, 500=0.04%, 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=19.95%, sys=25.59%, ctx=95325, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=95317,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17265: Wed Dec  9 16:48:17 2026
  write: IOPS=2048, BW=8196KiB/s (8393kB/s)(80.0MiB/10001msec); 0 zone resets
    slat (usec): min=6, max=875, avg= 9.65, stdev= 6.70
    clat (usec): min=300, max=8421, avg=476.56, stdev=221.25
     lat (usec): min=307, max=8432, avg=486.21, stdev=221.43
    clat percentiles (usec):
     |  1.00th=[  338],  5.00th=[  363], 10.00th=[  375], 20.00th=[  400],
     | 30.00th=[  420], 40.00th=[  437], 50.00th=[  449], 60.00th=[  465],
     | 70.00th=[  486], 80.00th=[  506], 90.00th=[  553], 95.00th=[  627],
     | 99.00th=[  938], 99.50th=[ 1450], 99.90th=[ 3458], 99.95th=[ 4146],
     | 99.99th=[ 7111]
   bw (  KiB/s): min= 7608, max= 8857, per=100.00%, avg=8199.60, stdev=295.51, samples=20
   iops        : min= 1902, max= 2214, avg=2049.85, stdev=73.92, samples=20
  lat (usec)   : 500=77.08%, 750=20.76%, 1000=1.35%
  lat (msec)   : 2=0.37%, 4=0.38%, 10=0.06%
  cpu          : usr=5.96%, sys=6.07%, ctx=20495, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20492,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=37.2MiB/s (39.0MB/s), 37.2MiB/s-37.2MiB/s (39.0MB/s-39.0MB/s), io=372MiB (390MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8196KiB/s (8393kB/s), 8196KiB/s-8196KiB/s (8393kB/s-8393kB/s), io=80.0MiB (83.9MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=3/52052, sectors=24/1241328, merge=0/78769, ticks=6/7649, in_queue=7656, util=28.84%
```
