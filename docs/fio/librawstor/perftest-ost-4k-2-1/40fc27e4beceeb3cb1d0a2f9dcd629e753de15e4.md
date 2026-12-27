[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-27 22:31:40

refs/heads/worktree-test-port-isolation

[40fc27e](https://github.com/rawstor/librawstor/commit/40fc27e4beceeb3cb1d0a2f9dcd629e753de15e4)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18891: Sun Dec 27 22:09:04 2026
  read: IOPS=25.2k, BW=98.3MiB/s (103MB/s)(983MiB/10001msec)
    slat (nsec): min=862, max=57838, avg=4484.57, stdev=1531.03
    clat (usec): min=36, max=2304, avg=74.13, stdev=14.53
     lat (usec): min=39, max=2312, avg=78.61, stdev=14.71
    clat percentiles (usec):
     |  1.00th=[   40],  5.00th=[   57], 10.00th=[   68], 20.00th=[   70],
     | 30.00th=[   71], 40.00th=[   72], 50.00th=[   73], 60.00th=[   74],
     | 70.00th=[   76], 80.00th=[   82], 90.00th=[   88], 95.00th=[   95],
     | 99.00th=[  110], 99.50th=[  117], 99.90th=[  137], 99.95th=[  147],
     | 99.99th=[  188]
   bw (  KiB/s): min=96552, max=103808, per=100.00%, avg=100700.70, stdev=2863.18, samples=20
   iops        : min=24138, max=25952, avg=25175.05, stdev=715.80, samples=20
  lat (usec)   : 50=4.14%, 100=93.05%, 250=2.80%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=37.16%, sys=42.76%, ctx=117781, majf=0, minf=44
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=251628,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18899: Sun Dec 27 22:09:04 2026
  write: IOPS=3747, BW=14.6MiB/s (15.3MB/s)(146MiB/10001msec); 0 zone resets
    slat (nsec): min=1082, max=54602, avg=10742.58, stdev=4032.38
    clat (usec): min=314, max=5739, avg=521.17, stdev=161.95
     lat (usec): min=323, max=5750, avg=531.91, stdev=161.70
    clat percentiles (usec):
     |  1.00th=[  359],  5.00th=[  388], 10.00th=[  404], 20.00th=[  429],
     | 30.00th=[  449], 40.00th=[  469], 50.00th=[  490], 60.00th=[  515],
     | 70.00th=[  545], 80.00th=[  594], 90.00th=[  660], 95.00th=[  725],
     | 99.00th=[  955], 99.50th=[ 1270], 99.90th=[ 2573], 99.95th=[ 2966],
     | 99.99th=[ 5211]
   bw (  KiB/s): min=13840, max=15536, per=100.00%, avg=14996.60, stdev=396.17, samples=20
   iops        : min= 3460, max= 3884, avg=3749.10, stdev=99.02, samples=20
  lat (usec)   : 500=55.41%, 750=40.59%, 1000=3.17%
  lat (msec)   : 2=0.67%, 4=0.14%, 10=0.02%
  cpu          : usr=10.51%, sys=12.95%, ctx=35959, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,37478,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=98.3MiB/s (103MB/s), 98.3MiB/s-98.3MiB/s (103MB/s-103MB/s), io=983MiB (1031MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.6MiB/s (15.3MB/s), 14.6MiB/s-14.6MiB/s (15.3MB/s-15.3MB/s), io=146MiB (154MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=2/94060, sectors=16/1924072, merge=0/141003, ticks=0/11537, in_queue=11539, util=31.21%
```
