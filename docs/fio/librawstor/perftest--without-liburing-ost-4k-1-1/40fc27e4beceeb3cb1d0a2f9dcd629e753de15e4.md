[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-27 22:31:40

refs/heads/worktree-test-port-isolation

[40fc27e](https://github.com/rawstor/librawstor/commit/40fc27e4beceeb3cb1d0a2f9dcd629e753de15e4)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18130: Sun Dec 27 22:10:45 2026
  read: IOPS=16.6k, BW=64.9MiB/s (68.0MB/s)(649MiB/10001msec)
    slat (nsec): min=2700, max=89301, avg=3649.20, stdev=1083.75
    clat (usec): min=40, max=1234, avg=56.13, stdev=11.11
     lat (usec): min=44, max=1238, avg=59.78, stdev=11.41
    clat percentiles (usec):
     |  1.00th=[   46],  5.00th=[   47], 10.00th=[   48], 20.00th=[   49],
     | 30.00th=[   50], 40.00th=[   51], 50.00th=[   53], 60.00th=[   56],
     | 70.00th=[   60], 80.00th=[   64], 90.00th=[   70], 95.00th=[   76],
     | 99.00th=[   89], 99.50th=[   95], 99.90th=[  112], 99.95th=[  130],
     | 99.99th=[  326]
   bw (  KiB/s): min=61768, max=71656, per=100.00%, avg=66442.70, stdev=3013.72, samples=20
   iops        : min=15442, max=17914, avg=16610.60, stdev=753.44, samples=20
  lat (usec)   : 50=35.52%, 100=64.18%, 250=0.28%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=27.89%, sys=18.90%, ctx=166040, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=166038,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18149: Sun Dec 27 22:10:45 2026
  write: IOPS=2127, BW=8508KiB/s (8713kB/s)(83.1MiB/10001msec); 0 zone resets
    slat (nsec): min=3742, max=39198, avg=5763.47, stdev=2771.47
    clat (usec): min=325, max=2976, avg=463.65, stdev=60.87
     lat (usec): min=330, max=2980, avg=469.42, stdev=61.41
    clat percentiles (usec):
     |  1.00th=[  367],  5.00th=[  388], 10.00th=[  400], 20.00th=[  420],
     | 30.00th=[  437], 40.00th=[  449], 50.00th=[  461], 60.00th=[  474],
     | 70.00th=[  486], 80.00th=[  502], 90.00th=[  529], 95.00th=[  545],
     | 99.00th=[  603], 99.50th=[  660], 99.90th=[  824], 99.95th=[ 1012],
     | 99.99th=[ 2573]
   bw (  KiB/s): min= 7912, max= 8776, per=100.00%, avg=8511.70, stdev=204.58, samples=20
   iops        : min= 1978, max= 2194, avg=2127.90, stdev=51.12, samples=20
  lat (usec)   : 500=79.46%, 750=20.29%, 1000=0.20%
  lat (msec)   : 2=0.04%, 4=0.01%
  cpu          : usr=4.31%, sys=2.96%, ctx=21277, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,21273,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=64.9MiB/s (68.0MB/s), 64.9MiB/s-64.9MiB/s (68.0MB/s-68.0MB/s), io=649MiB (680MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8508KiB/s (8713kB/s), 8508KiB/s-8508KiB/s (8713kB/s-8713kB/s), io=83.1MiB (87.1MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=22/54704, sectors=1208/1145408, merge=0/82723, ticks=6/9951, in_queue=9959, util=31.64%
```
