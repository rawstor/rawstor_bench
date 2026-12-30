[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-30 13:19:31

refs/heads/fix/quali-quorum-write-failure

[aa1f5e3](https://github.com/rawstor/librawstor/commit/aa1f5e3bd7c6764e73b4b3ebfd50c954fc68bfaf)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2585: Wed Dec 30 13:18:39 2026
  read: IOPS=15.0k, BW=58.6MiB/s (61.4MB/s)(586MiB/10001msec)
    slat (nsec): min=3239, max=45611, avg=4366.27, stdev=1255.34
    clat (usec): min=45, max=861, avg=61.46, stdev=11.31
     lat (usec): min=48, max=865, avg=65.82, stdev=11.78
    clat percentiles (usec):
     |  1.00th=[   49],  5.00th=[   51], 10.00th=[   52], 20.00th=[   55],
     | 30.00th=[   56], 40.00th=[   57], 50.00th=[   59], 60.00th=[   62],
     | 70.00th=[   64], 80.00th=[   69], 90.00th=[   75], 95.00th=[   81],
     | 99.00th=[   94], 99.50th=[  101], 99.90th=[  128], 99.95th=[  145],
     | 99.99th=[  400]
   bw (  KiB/s): min=55480, max=64488, per=100.00%, avg=60036.80, stdev=2365.91, samples=20
   iops        : min=13870, max=16122, avg=15009.10, stdev=591.43, samples=20
  lat (usec)   : 50=2.99%, 100=96.45%, 250=0.53%, 500=0.02%, 750=0.01%
  lat (usec)   : 1000=0.01%
  cpu          : usr=23.76%, sys=23.32%, ctx=150033, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=150025,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2591: Wed Dec 30 13:18:39 2026
  write: IOPS=2296, BW=9187KiB/s (9407kB/s)(89.7MiB/10001msec); 0 zone resets
    slat (nsec): min=5353, max=43389, avg=8826.86, stdev=2415.27
    clat (usec): min=273, max=8616, avg=425.06, stdev=134.24
     lat (usec): min=280, max=8628, avg=433.89, stdev=134.57
    clat percentiles (usec):
     |  1.00th=[  306],  5.00th=[  322], 10.00th=[  334], 20.00th=[  359],
     | 30.00th=[  379], 40.00th=[  396], 50.00th=[  412], 60.00th=[  429],
     | 70.00th=[  445], 80.00th=[  469], 90.00th=[  506], 95.00th=[  545],
     | 99.00th=[  750], 99.50th=[ 1123], 99.90th=[ 1942], 99.95th=[ 2212],
     | 99.99th=[ 4948]
   bw (  KiB/s): min= 8024, max=10152, per=100.00%, avg=9190.75, stdev=653.70, samples=20
   iops        : min= 2006, max= 2538, avg=2297.60, stdev=163.41, samples=20
  lat (usec)   : 500=89.08%, 750=9.92%, 1000=0.41%
  lat (msec)   : 2=0.50%, 4=0.08%, 10=0.01%
  cpu          : usr=5.82%, sys=4.96%, ctx=22969, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,22969,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=58.6MiB/s (61.4MB/s), 58.6MiB/s-58.6MiB/s (61.4MB/s-61.4MB/s), io=586MiB (615MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9187KiB/s (9407kB/s), 9187KiB/s-9187KiB/s (9407kB/s-9407kB/s), io=89.7MiB (94.1MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/57992, sectors=0/1324248, merge=0/87639, ticks=0/7494, in_queue=7496, util=27.04%
```
