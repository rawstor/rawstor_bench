[&lt; back](..)

# perftest-file-4k-1-1

2026-12-27 23:41:20

refs/heads/worktree-fix-tests-nofile-limit

[17ae2be](https://github.com/rawstor/librawstor/commit/17ae2be2a3c944b6ded2fffb5af56efc562f4f82)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18340: Sun Dec 27 23:08:05 2026
  read: IOPS=313k, BW=1224MiB/s (1283MB/s)(12.0GiB/10001msec)
    slat (nsec): min=561, max=291786, avg=634.63, stdev=454.71
    clat (nsec): min=1854, max=172202, avg=2293.32, stdev=933.77
     lat (usec): min=2, max=294, avg= 2.93, stdev= 1.05
    clat percentiles (nsec):
     |  1.00th=[ 2008],  5.00th=[ 2096], 10.00th=[ 2128], 20.00th=[ 2160],
     | 30.00th=[ 2192], 40.00th=[ 2224], 50.00th=[ 2256], 60.00th=[ 2256],
     | 70.00th=[ 2288], 80.00th=[ 2320], 90.00th=[ 2384], 95.00th=[ 2480],
     | 99.00th=[ 2960], 99.50th=[ 3536], 99.90th=[11456], 99.95th=[12224],
     | 99.99th=[23168]
   bw (  MiB/s): min= 1169, max= 1235, per=100.00%, avg=1224.61, stdev=13.89, samples=20
   iops        : min=299474, max=316248, avg=313499.95, stdev=3554.26, samples=20
  lat (usec)   : 2=0.99%, 4=98.67%, 10=0.11%, 20=0.22%, 50=0.01%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=46.44%, sys=53.54%, ctx=66, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3133279,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18344: Sun Dec 27 23:08:05 2026
  write: IOPS=2673, BW=10.4MiB/s (11.0MB/s)(104MiB/10001msec); 0 zone resets
    slat (nsec): min=1643, max=24265, avg=3038.47, stdev=1045.59
    clat (usec): min=241, max=9100, avg=369.63, stdev=252.54
     lat (usec): min=244, max=9104, avg=372.67, stdev=252.58
    clat percentiles (usec):
     |  1.00th=[  262],  5.00th=[  273], 10.00th=[  281], 20.00th=[  302],
     | 30.00th=[  318], 40.00th=[  330], 50.00th=[  343], 60.00th=[  355],
     | 70.00th=[  371], 80.00th=[  396], 90.00th=[  433], 95.00th=[  478],
     | 99.00th=[  783], 99.50th=[ 1319], 99.90th=[ 4080], 99.95th=[ 5342],
     | 99.99th=[ 8979]
   bw (  KiB/s): min= 9624, max=11640, per=100.00%, avg=10699.30, stdev=588.45, samples=20
   iops        : min= 2406, max= 2910, avg=2674.75, stdev=147.14, samples=20
  lat (usec)   : 250=0.09%, 500=95.97%, 750=2.84%, 1000=0.45%
  lat (msec)   : 2=0.28%, 4=0.27%, 10=0.10%
  cpu          : usr=2.83%, sys=2.30%, ctx=26742, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,26739,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1224MiB/s (1283MB/s), 1224MiB/s-1224MiB/s (1283MB/s-1283MB/s), io=12.0GiB (12.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.4MiB/s (11.0MB/s), 10.4MiB/s-10.4MiB/s (11.0MB/s-11.0MB/s), io=104MiB (110MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/67828, sectors=0/1406048, merge=0/102632, ticks=0/9370, in_queue=9371, util=35.50%
```
