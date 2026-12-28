[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-28 18:04:57

refs/heads/fix/test-mirror-dynamic-ports

[ab99cf1](https://github.com/rawstor/librawstor/commit/ab99cf175baa5da0cd3162e7e2ea28fef3775fdb)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18598: Mon Dec 28 18:02:20 2026
  read: IOPS=10.5k, BW=40.9MiB/s (42.9MB/s)(409MiB/10001msec)
    slat (nsec): min=4719, max=45234, avg=6244.52, stdev=1909.96
    clat (usec): min=69, max=1098, avg=87.85, stdev=14.59
     lat (usec): min=74, max=1105, avg=94.10, stdev=15.63
    clat percentiles (usec):
     |  1.00th=[   72],  5.00th=[   74], 10.00th=[   75], 20.00th=[   76],
     | 30.00th=[   77], 40.00th=[   79], 50.00th=[   81], 60.00th=[   92],
     | 70.00th=[   99], 80.00th=[  101], 90.00th=[  105], 95.00th=[  114],
     | 99.00th=[  128], 99.50th=[  131], 99.90th=[  141], 99.95th=[  147],
     | 99.99th=[  169]
   bw (  KiB/s): min=35712, max=46440, per=100.00%, avg=41921.30, stdev=3274.11, samples=20
   iops        : min= 8928, max=11610, avg=10480.15, stdev=818.48, samples=20
  lat (usec)   : 100=75.39%, 250=24.61%, 500=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=22.63%, sys=28.26%, ctx=104773, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=104756,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18602: Mon Dec 28 18:02:20 2026
  write: IOPS=2136, BW=8545KiB/s (8750kB/s)(83.5MiB/10001msec); 0 zone resets
    slat (nsec): min=8095, max=48089, avg=10310.50, stdev=2378.28
    clat (usec): min=330, max=10614, avg=455.95, stdev=126.12
     lat (usec): min=339, max=10624, avg=466.26, stdev=126.18
    clat percentiles (usec):
     |  1.00th=[  367],  5.00th=[  379], 10.00th=[  388], 20.00th=[  408],
     | 30.00th=[  429], 40.00th=[  441], 50.00th=[  449], 60.00th=[  461],
     | 70.00th=[  469], 80.00th=[  482], 90.00th=[  506], 95.00th=[  537],
     | 99.00th=[  685], 99.50th=[  775], 99.90th=[ 1811], 99.95th=[ 2147],
     | 99.99th=[ 3326]
   bw (  KiB/s): min= 8112, max= 8929, per=100.00%, avg=8548.95, stdev=198.84, samples=20
   iops        : min= 2028, max= 2232, avg=2137.20, stdev=49.67, samples=20
  lat (usec)   : 500=88.35%, 750=11.05%, 1000=0.35%
  lat (msec)   : 2=0.19%, 4=0.06%, 10=0.01%, 20=0.01%
  cpu          : usr=6.14%, sys=6.58%, ctx=21365, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,21365,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=40.9MiB/s (42.9MB/s), 40.9MiB/s-40.9MiB/s (42.9MB/s-42.9MB/s), io=409MiB (429MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8545KiB/s (8750kB/s), 8545KiB/s-8545KiB/s (8750kB/s-8750kB/s), io=83.5MiB (87.5MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/54871, sectors=0/1143736, merge=0/83117, ticks=0/7149, in_queue=7149, util=26.01%
```
