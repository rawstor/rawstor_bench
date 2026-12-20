[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-20 10:44:37

refs/heads/add/object-migrate

[bec7f9a](https://github.com/rawstor/librawstor/commit/bec7f9af39af1a1d1c0d5d182ba30eadfbc58aba)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16863: Sun Dec 20 10:43:59 2026
  read: IOPS=34.3k, BW=134MiB/s (141MB/s)(1341MiB/10001msec)
    slat (nsec): min=1101, max=43075, avg=1469.52, stdev=693.65
    clat (usec): min=15, max=861, avg=27.41, stdev=13.21
     lat (usec): min=16, max=875, avg=28.88, stdev=13.23
    clat percentiles (usec):
     |  1.00th=[   16],  5.00th=[   16], 10.00th=[   17], 20.00th=[   17],
     | 30.00th=[   17], 40.00th=[   17], 50.00th=[   20], 60.00th=[   31],
     | 70.00th=[   41], 80.00th=[   42], 90.00th=[   44], 95.00th=[   46],
     | 99.00th=[   55], 99.50th=[   58], 99.90th=[   69], 99.95th=[   83],
     | 99.99th=[  208]
   bw (  KiB/s): min=102496, max=189616, per=100.00%, avg=137431.50, stdev=24654.41, samples=20
   iops        : min=25624, max=47404, avg=34357.75, stdev=6163.52, samples=20
  lat (usec)   : 20=54.44%, 50=43.11%, 100=2.42%, 250=0.02%, 500=0.01%
  lat (usec)   : 1000=0.01%
  cpu          : usr=21.03%, sys=26.83%, ctx=343366, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=343363,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16866: Sun Dec 20 10:43:59 2026
  write: IOPS=4547, BW=17.8MiB/s (18.6MB/s)(178MiB/10001msec); 0 zone resets
    slat (nsec): min=1866, max=36479, avg=3504.67, stdev=1916.10
    clat (usec): min=145, max=1288, avg=215.89, stdev=30.53
     lat (usec): min=148, max=1291, avg=219.40, stdev=30.55
    clat percentiles (usec):
     |  1.00th=[  169],  5.00th=[  176], 10.00th=[  180], 20.00th=[  190],
     | 30.00th=[  200], 40.00th=[  210], 50.00th=[  217], 60.00th=[  223],
     | 70.00th=[  229], 80.00th=[  235], 90.00th=[  247], 95.00th=[  260],
     | 99.00th=[  302], 99.50th=[  330], 99.90th=[  461], 99.95th=[  537],
     | 99.99th=[  799]
   bw (  KiB/s): min=17202, max=19168, per=100.00%, avg=18197.75, stdev=637.70, samples=20
   iops        : min= 4300, max= 4792, avg=4549.35, stdev=159.48, samples=20
  lat (usec)   : 250=91.48%, 500=8.45%, 750=0.06%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=4.29%, sys=5.44%, ctx=45477, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,45476,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=134MiB/s (141MB/s), 134MiB/s-134MiB/s (141MB/s-141MB/s), io=1341MiB (1406MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=17.8MiB/s (18.6MB/s), 17.8MiB/s-17.8MiB/s (18.6MB/s-18.6MB/s), io=178MiB (186MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/324403, sectors=0/2595224, merge=0/0, ticks=0/64106, in_queue=64106, util=22.50%, aggrios=0/101072, aggsectors=0/1542836, aggrmerge=0/91782, aggrticks=0/3055, aggrin_queue=3055, aggrutil=19.59%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/202144, sectors=0/3085672, merge=0/183565, ticks=0/6111, in_queue=6111, util=19.59%
```
