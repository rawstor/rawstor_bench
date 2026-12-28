[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-28 08:50:00

refs/heads/worktree-test-port-isolation

[3cb0bff](https://github.com/rawstor/librawstor/commit/3cb0bffe5280dca128fc1fea65cdf8c1d57ed883)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18792: Mon Dec 28 08:46:07 2026
  read: IOPS=29.0k, BW=113MiB/s (119MB/s)(1134MiB/10001msec)
    slat (nsec): min=1162, max=140002, avg=1304.22, stdev=649.93
    clat (usec): min=26, max=813, avg=32.96, stdev=11.92
     lat (usec): min=27, max=815, avg=34.27, stdev=12.02
    clat percentiles (usec):
     |  1.00th=[   29],  5.00th=[   30], 10.00th=[   30], 20.00th=[   30],
     | 30.00th=[   31], 40.00th=[   32], 50.00th=[   32], 60.00th=[   33],
     | 70.00th=[   34], 80.00th=[   35], 90.00th=[   37], 95.00th=[   40],
     | 99.00th=[   48], 99.50th=[   52], 99.90th=[  241], 99.95th=[  314],
     | 99.99th=[  433]
   bw (  KiB/s): min=94252, max=125920, per=100.00%, avg=116135.80, stdev=6998.61, samples=20
   iops        : min=23563, max=31480, avg=29033.90, stdev=1749.65, samples=20
  lat (usec)   : 50=99.33%, 100=0.48%, 250=0.11%, 500=0.08%, 750=0.01%
  lat (usec)   : 1000=0.01%
  cpu          : usr=13.34%, sys=35.24%, ctx=290273, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=290263,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18799: Mon Dec 28 08:46:07 2026
  write: IOPS=2994, BW=11.7MiB/s (12.3MB/s)(117MiB/10003msec); 0 zone resets
    slat (nsec): min=1633, max=310589, avg=2326.35, stdev=1945.53
    clat (usec): min=236, max=28082, avg=331.20, stdev=284.85
     lat (usec): min=239, max=28084, avg=333.53, stdev=284.87
    clat percentiles (usec):
     |  1.00th=[  253],  5.00th=[  265], 10.00th=[  273], 20.00th=[  285],
     | 30.00th=[  302], 40.00th=[  310], 50.00th=[  318], 60.00th=[  326],
     | 70.00th=[  334], 80.00th=[  347], 90.00th=[  363], 95.00th=[  379],
     | 99.00th=[  529], 99.50th=[  979], 99.90th=[ 2573], 99.95th=[ 4293],
     | 99.99th=[14877]
   bw (  KiB/s): min= 9400, max=13000, per=100.00%, avg=11985.10, stdev=743.32, samples=20
   iops        : min= 2350, max= 3250, avg=2996.20, stdev=185.84, samples=20
  lat (usec)   : 250=0.44%, 500=98.41%, 750=0.56%, 1000=0.11%
  lat (msec)   : 2=0.34%, 4=0.09%, 10=0.04%, 20=0.01%, 50=0.01%
  cpu          : usr=1.64%, sys=4.20%, ctx=29962, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,29958,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=113MiB/s (119MB/s), 113MiB/s-113MiB/s (119MB/s-119MB/s), io=1134MiB (1189MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.7MiB/s (12.3MB/s), 11.7MiB/s-11.7MiB/s (12.3MB/s-12.3MB/s), io=117MiB (123MB), run=10003-10003msec

Disk stats (read/write):
  nvme0n1: ios=2/76558, sectors=16/1586208, merge=0/115723, ticks=3/9847, in_queue=9852, util=35.51%
```
