[&lt; back](..)

# perftest-file-4k-1-1

2026-12-29 17:47:26

refs/heads/mds-pg/03-dbpool-ha

[a1febe4](https://github.com/rawstor/librawstor/commit/a1febe45e5826b7d3e2dfb7b2da4ad61bd80b6d3)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2538: Tue Dec 29 17:46:53 2026
  read: IOPS=600k, BW=2345MiB/s (2459MB/s)(22.9GiB/10001msec)
    slat (nsec): min=318, max=108469, avg=419.48, stdev=313.41
    clat (nsec): min=743, max=105422, avg=1108.19, stdev=546.98
     lat (nsec): min=1085, max=114050, avg=1527.68, stdev=658.49
    clat percentiles (nsec):
     |  1.00th=[  892],  5.00th=[  940], 10.00th=[  964], 20.00th=[  996],
     | 30.00th=[ 1032], 40.00th=[ 1048], 50.00th=[ 1080], 60.00th=[ 1112],
     | 70.00th=[ 1128], 80.00th=[ 1160], 90.00th=[ 1224], 95.00th=[ 1288],
     | 99.00th=[ 1416], 99.50th=[ 1528], 99.90th=[15040], 99.95th=[16512],
     | 99.99th=[17280]
   bw (  MiB/s): min= 2297, max= 2377, per=100.00%, avg=2346.26, stdev=20.03, samples=20
   iops        : min=588130, max=608680, avg=600642.55, stdev=5127.91, samples=20
  lat (nsec)   : 750=0.01%, 1000=21.42%
  lat (usec)   : 2=78.27%, 4=0.16%, 10=0.03%, 20=0.11%, 50=0.01%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=51.16%, sys=48.82%, ctx=40, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=6003093,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2541: Tue Dec 29 17:46:53 2026
  write: IOPS=5161, BW=20.2MiB/s (21.1MB/s)(202MiB/10001msec); 0 zone resets
    slat (nsec): min=594, max=34174, avg=2012.11, stdev=1828.83
    clat (usec): min=115, max=2185, avg=190.93, stdev=37.88
     lat (usec): min=116, max=2187, avg=192.94, stdev=38.21
    clat percentiles (usec):
     |  1.00th=[  147],  5.00th=[  157], 10.00th=[  161], 20.00th=[  172],
     | 30.00th=[  176], 40.00th=[  182], 50.00th=[  186], 60.00th=[  192],
     | 70.00th=[  198], 80.00th=[  206], 90.00th=[  219], 95.00th=[  237],
     | 99.00th=[  314], 99.50th=[  404], 99.90th=[  603], 99.95th=[  668],
     | 99.99th=[  988]
   bw (  KiB/s): min=17952, max=22496, per=100.00%, avg=20658.00, stdev=1156.83, samples=20
   iops        : min= 4488, max= 5624, avg=5164.40, stdev=289.13, samples=20
  lat (usec)   : 250=96.51%, 500=3.29%, 750=0.18%, 1000=0.02%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=4.90%, sys=2.38%, ctx=51620, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,51619,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=2345MiB/s (2459MB/s), 2345MiB/s-2345MiB/s (2459MB/s-2459MB/s), io=22.9GiB (24.6GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=20.2MiB/s (21.1MB/s), 20.2MiB/s-20.2MiB/s (21.1MB/s-21.1MB/s), io=202MiB (211MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/357006, sectors=0/2856048, merge=0/0, ticks=0/74994, in_queue=74994, util=28.64%, aggrios=0/114923, aggsectors=0/1704832, aggrmerge=0/98181, aggrticks=0/3846, aggrin_queue=3846, aggrutil=25.04%
  nvme0n1: ios=0/1, sectors=0/16, merge=0/1, ticks=0/1, in_queue=1, util=0.00%
  nvme1n1: ios=0/229845, sectors=0/3409648, merge=0/196361, ticks=0/7691, in_queue=7691, util=25.04%
```
