[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-30 13:01:33

refs/heads/main

[ed84c5e](https://github.com/rawstor/librawstor/commit/ed84c5edef197cdd2bd0e76bc0bdbe9bcff184e3)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2634: Wed Dec 30 13:00:42 2026
  read: IOPS=9122, BW=35.6MiB/s (37.4MB/s)(356MiB/10001msec)
    slat (nsec): min=6022, max=45705, avg=7680.06, stdev=2064.95
    clat (usec): min=77, max=1961, avg=100.63, stdev=16.63
     lat (usec): min=84, max=1974, avg=108.31, stdev=17.41
    clat percentiles (usec):
     |  1.00th=[   81],  5.00th=[   83], 10.00th=[   84], 20.00th=[   86],
     | 30.00th=[   88], 40.00th=[   91], 50.00th=[   97], 60.00th=[  110],
     | 70.00th=[  113], 80.00th=[  115], 90.00th=[  119], 95.00th=[  128],
     | 99.00th=[  141], 99.50th=[  145], 99.90th=[  153], 99.95th=[  157],
     | 99.99th=[  174]
   bw (  KiB/s): min=31623, max=41808, per=100.00%, avg=36508.45, stdev=2699.12, samples=20
   iops        : min= 7905, max=10452, avg=9127.00, stdev=674.84, samples=20
  lat (usec)   : 100=53.34%, 250=46.66%
  lat (msec)   : 2=0.01%
  cpu          : usr=23.73%, sys=26.49%, ctx=91270, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=91233,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2641: Wed Dec 30 13:00:42 2026
  write: IOPS=1976, BW=7905KiB/s (8095kB/s)(77.2MiB/10001msec); 0 zone resets
    slat (nsec): min=9147, max=44844, avg=11359.15, stdev=2587.64
    clat (usec): min=359, max=9071, avg=492.84, stdev=246.69
     lat (usec): min=370, max=9094, avg=504.20, stdev=246.74
    clat percentiles (usec):
     |  1.00th=[  383],  5.00th=[  396], 10.00th=[  408], 20.00th=[  429],
     | 30.00th=[  445], 40.00th=[  457], 50.00th=[  469], 60.00th=[  482],
     | 70.00th=[  498], 80.00th=[  515], 90.00th=[  545], 95.00th=[  594],
     | 99.00th=[  824], 99.50th=[ 1450], 99.90th=[ 3785], 99.95th=[ 7242],
     | 99.99th=[ 8356]
   bw (  KiB/s): min= 7703, max= 8192, per=100.00%, avg=7908.25, stdev=162.91, samples=20
   iops        : min= 1925, max= 2048, avg=1976.95, stdev=40.81, samples=20
  lat (usec)   : 500=71.56%, 750=26.94%, 1000=0.85%
  lat (msec)   : 2=0.29%, 4=0.27%, 10=0.09%
  cpu          : usr=6.42%, sys=6.34%, ctx=19765, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,19765,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=35.6MiB/s (37.4MB/s), 35.6MiB/s-35.6MiB/s (37.4MB/s-37.4MB/s), io=356MiB (374MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=7905KiB/s (8095kB/s), 7905KiB/s-7905KiB/s (8095kB/s-8095kB/s), io=77.2MiB (81.0MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/50875, sectors=8/1305800, merge=0/77350, ticks=0/8102, in_queue=8103, util=25.79%
```
