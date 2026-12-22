[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-22 16:28:26

refs/heads/main

[5cac128](https://github.com/rawstor/librawstor/commit/5cac128e114af036a8c42acbcac66ef94dac6aa0)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16951: Tue Dec 22 16:25:57 2026
  read: IOPS=12.6k, BW=49.4MiB/s (51.8MB/s)(494MiB/10001msec)
    slat (nsec): min=3786, max=44145, avg=5064.28, stdev=1697.43
    clat (usec): min=58, max=318, avg=73.18, stdev=13.45
     lat (usec): min=62, max=325, avg=78.24, stdev=14.57
    clat percentiles (usec):
     |  1.00th=[   60],  5.00th=[   61], 10.00th=[   62], 20.00th=[   63],
     | 30.00th=[   64], 40.00th=[   65], 50.00th=[   67], 60.00th=[   71],
     | 70.00th=[   83], 80.00th=[   87], 90.00th=[   91], 95.00th=[   97],
     | 99.00th=[  115], 99.50th=[  118], 99.90th=[  131], 99.95th=[  137],
     | 99.99th=[  153]
   bw (  KiB/s): min=44112, max=56096, per=100.00%, avg=50599.80, stdev=3003.04, samples=20
   iops        : min=11028, max=14024, avg=12649.90, stdev=750.77, samples=20
  lat (usec)   : 100=96.10%, 250=3.90%, 500=0.01%
  cpu          : usr=20.40%, sys=27.78%, ctx=126450, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=126438,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16959: Tue Dec 22 16:25:57 2026
  write: IOPS=2538, BW=9.92MiB/s (10.4MB/s)(99.2MiB/10001msec); 0 zone resets
    slat (nsec): min=6650, max=35282, avg=10367.23, stdev=2191.43
    clat (usec): min=277, max=8184, avg=381.63, stdev=134.07
     lat (usec): min=287, max=8194, avg=392.00, stdev=134.10
    clat percentiles (usec):
     |  1.00th=[  293],  5.00th=[  306], 10.00th=[  314], 20.00th=[  330],
     | 30.00th=[  351], 40.00th=[  363], 50.00th=[  375], 60.00th=[  383],
     | 70.00th=[  396], 80.00th=[  408], 90.00th=[  433], 95.00th=[  461],
     | 99.00th=[  578], 99.50th=[  922], 99.90th=[ 1614], 99.95th=[ 2606],
     | 99.99th=[ 5997]
   bw (  KiB/s): min= 9656, max=10404, per=100.00%, avg=10160.55, stdev=209.01, samples=20
   iops        : min= 2414, max= 2601, avg=2540.10, stdev=52.32, samples=20
  lat (usec)   : 500=97.55%, 750=1.86%, 1000=0.17%
  lat (msec)   : 2=0.34%, 4=0.04%, 10=0.04%
  cpu          : usr=6.47%, sys=8.04%, ctx=25393, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,25391,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=49.4MiB/s (51.8MB/s), 49.4MiB/s-49.4MiB/s (51.8MB/s-51.8MB/s), io=494MiB (518MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9.92MiB/s (10.4MB/s), 9.92MiB/s-9.92MiB/s (10.4MB/s-10.4MB/s), io=99.2MiB (104MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/65639, sectors=0/1554136, merge=0/99280, ticks=0/6172, in_queue=6173, util=23.52%
```
