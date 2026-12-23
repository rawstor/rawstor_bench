[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-23 12:19:43

refs/heads/fix/resync-across-close

[c7ef82f](https://github.com/rawstor/librawstor/commit/c7ef82ff4fa6ffc79df76c4cb1ce86c6c742f8ce)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16945: Wed Dec 23 12:16:51 2026
  read: IOPS=31.6k, BW=123MiB/s (129MB/s)(1233MiB/10001msec)
    slat (nsec): min=676, max=289522, avg=3421.17, stdev=1411.08
    clat (usec): min=24, max=2975, avg=59.55, stdev=16.14
     lat (usec): min=26, max=2978, avg=62.97, stdev=16.11
    clat percentiles (usec):
     |  1.00th=[   33],  5.00th=[   42], 10.00th=[   47], 20.00th=[   52],
     | 30.00th=[   55], 40.00th=[   57], 50.00th=[   59], 60.00th=[   61],
     | 70.00th=[   64], 80.00th=[   68], 90.00th=[   74], 95.00th=[   81],
     | 99.00th=[   94], 99.50th=[  101], 99.90th=[  128], 99.95th=[  149],
     | 99.99th=[  429]
   bw (  KiB/s): min=111992, max=133864, per=100.00%, avg=126310.35, stdev=4614.04, samples=20
   iops        : min=27998, max=33466, avg=31577.50, stdev=1153.49, samples=20
  lat (usec)   : 50=15.94%, 100=83.53%, 250=0.51%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=40.51%, sys=30.87%, ctx=146725, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=315608,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16951: Wed Dec 23 12:16:51 2026
  write: IOPS=2988, BW=11.7MiB/s (12.2MB/s)(117MiB/10001msec); 0 zone resets
    slat (nsec): min=1199, max=68204, avg=8440.37, stdev=3813.59
    clat (usec): min=422, max=4892, avg=659.46, stdev=115.98
     lat (usec): min=427, max=4898, avg=667.90, stdev=116.34
    clat percentiles (usec):
     |  1.00th=[  494],  5.00th=[  529], 10.00th=[  553], 20.00th=[  586],
     | 30.00th=[  603], 40.00th=[  627], 50.00th=[  644], 60.00th=[  668],
     | 70.00th=[  693], 80.00th=[  725], 90.00th=[  775], 95.00th=[  824],
     | 99.00th=[  988], 99.50th=[ 1074], 99.90th=[ 1647], 99.95th=[ 2008],
     | 99.99th=[ 4555]
   bw (  KiB/s): min=11024, max=12408, per=100.00%, avg=11959.05, stdev=398.63, samples=20
   iops        : min= 2756, max= 3102, avg=2989.70, stdev=99.74, samples=20
  lat (usec)   : 500=1.54%, 750=84.90%, 1000=12.69%
  lat (msec)   : 2=0.82%, 4=0.04%, 10=0.01%
  cpu          : usr=8.11%, sys=6.08%, ctx=28377, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,29885,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=123MiB/s (129MB/s), 123MiB/s-123MiB/s (129MB/s-129MB/s), io=1233MiB (1293MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.7MiB/s (12.2MB/s), 11.7MiB/s-11.7MiB/s (12.2MB/s-12.2MB/s), io=117MiB (122MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/72655, sectors=8/1678200, merge=0/108325, ticks=0/26882, in_queue=26883, util=35.14%
```
