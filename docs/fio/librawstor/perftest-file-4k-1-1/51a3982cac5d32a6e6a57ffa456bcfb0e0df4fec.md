[&lt; back](..)

# perftest-file-4k-1-1

2026-12-06 21:20:09

refs/heads/main

[51a3982](https://github.com/rawstor/librawstor/commit/51a3982cac5d32a6e6a57ffa456bcfb0e0df4fec)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17171: Sun Dec  6 21:19:38 2026
  read: IOPS=357k, BW=1395MiB/s (1462MB/s)(13.6GiB/10001msec)
    slat (nsec): min=320, max=48641, avg=362.00, stdev=216.54
    clat (nsec): min=1764, max=131375, avg=2186.97, stdev=545.15
     lat (nsec): min=2114, max=131736, avg=2548.96, stdev=596.55
    clat percentiles (nsec):
     |  1.00th=[ 1960],  5.00th=[ 2008], 10.00th=[ 2040], 20.00th=[ 2064],
     | 30.00th=[ 2096], 40.00th=[ 2128], 50.00th=[ 2128], 60.00th=[ 2160],
     | 70.00th=[ 2192], 80.00th=[ 2224], 90.00th=[ 2320], 95.00th=[ 2416],
     | 99.00th=[ 2960], 99.50th=[ 3376], 99.90th=[11200], 99.95th=[11968],
     | 99.99th=[19072]
   bw (  MiB/s): min= 1335, max= 1410, per=100.00%, avg=1395.50, stdev=15.82, samples=20
   iops        : min=341829, max=361132, avg=357248.65, stdev=4050.44, samples=20
  lat (usec)   : 2=4.53%, 4=95.17%, 10=0.07%, 20=0.22%, 50=0.01%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=37.09%, sys=62.89%, ctx=70, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3570527,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17178: Sun Dec  6 21:19:38 2026
  write: IOPS=2436, BW=9747KiB/s (9981kB/s)(95.2MiB/10001msec); 0 zone resets
    slat (nsec): min=1232, max=27972, avg=2291.45, stdev=962.06
    clat (usec): min=213, max=19288, avg=406.68, stdev=608.76
     lat (usec): min=215, max=19290, avg=408.97, stdev=608.78
    clat percentiles (usec):
     |  1.00th=[  241],  5.00th=[  269], 10.00th=[  285], 20.00th=[  306],
     | 30.00th=[  326], 40.00th=[  343], 50.00th=[  355], 60.00th=[  371],
     | 70.00th=[  388], 80.00th=[  408], 90.00th=[  449], 95.00th=[  519],
     | 99.00th=[  898], 99.50th=[ 2966], 99.90th=[11994], 99.95th=[14353],
     | 99.99th=[18220]
   bw (  KiB/s): min= 8576, max=10464, per=100.00%, avg=9751.00, stdev=489.79, samples=20
   iops        : min= 2144, max= 2616, avg=2437.65, stdev=122.46, samples=20
  lat (usec)   : 250=1.92%, 500=92.33%, 750=4.26%, 1000=0.62%
  lat (msec)   : 2=0.24%, 4=0.29%, 10=0.19%, 20=0.15%
  cpu          : usr=1.98%, sys=2.19%, ctx=24369, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,24369,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1395MiB/s (1462MB/s), 1395MiB/s-1395MiB/s (1462MB/s-1462MB/s), io=13.6GiB (14.6GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9747KiB/s (9981kB/s), 9747KiB/s-9747KiB/s (9981kB/s-9981kB/s), io=95.2MiB (99.8MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=2/62407, sectors=16/1434144, merge=0/94326, ticks=3/9888, in_queue=9892, util=37.34%
```
