[&lt; back](..)

# perftest-file-4k-1-1

2026-12-26 12:29:36

refs/heads/main

[fc0e95a](https://github.com/rawstor/librawstor/commit/fc0e95abbe087e6b0aadb7d52c4ac5a79af9b011)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16914: Sat Dec 26 12:29:13 2026
  read: IOPS=320k, BW=1248MiB/s (1309MB/s)(12.2GiB/10001msec)
    slat (nsec): min=550, max=45816, avg=610.36, stdev=267.16
    clat (nsec): min=1874, max=53732, avg=2265.02, stdev=522.99
     lat (nsec): min=2464, max=54363, avg=2875.38, stdev=596.58
    clat percentiles (nsec):
     |  1.00th=[ 2040],  5.00th=[ 2096], 10.00th=[ 2128], 20.00th=[ 2160],
     | 30.00th=[ 2160], 40.00th=[ 2192], 50.00th=[ 2224], 60.00th=[ 2224],
     | 70.00th=[ 2256], 80.00th=[ 2320], 90.00th=[ 2384], 95.00th=[ 2480],
     | 99.00th=[ 2800], 99.50th=[ 3376], 99.90th=[11456], 99.95th=[11968],
     | 99.99th=[18304]
   bw (  MiB/s): min= 1230, max= 1261, per=100.00%, avg=1248.88, stdev= 7.68, samples=20
   iops        : min=315014, max=322919, avg=319713.95, stdev=1967.03, samples=20
  lat (usec)   : 2=0.20%, 4=99.48%, 10=0.09%, 20=0.22%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=44.32%, sys=55.66%, ctx=71, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3195543,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16920: Sat Dec 26 12:29:13 2026
  write: IOPS=2679, BW=10.5MiB/s (11.0MB/s)(105MiB/10001msec); 0 zone resets
    slat (nsec): min=1262, max=24676, avg=2461.25, stdev=958.44
    clat (usec): min=238, max=18161, avg=369.40, stdev=311.78
     lat (usec): min=240, max=18164, avg=371.86, stdev=311.79
    clat percentiles (usec):
     |  1.00th=[  255],  5.00th=[  273], 10.00th=[  285], 20.00th=[  306],
     | 30.00th=[  318], 40.00th=[  334], 50.00th=[  347], 60.00th=[  359],
     | 70.00th=[  375], 80.00th=[  396], 90.00th=[  433], 95.00th=[  474],
     | 99.00th=[  709], 99.50th=[  963], 99.90th=[ 3130], 99.95th=[ 4080],
     | 99.99th=[16712]
   bw (  KiB/s): min= 9832, max=11248, per=100.00%, avg=10721.85, stdev=408.62, samples=20
   iops        : min= 2458, max= 2812, avg=2680.40, stdev=102.13, samples=20
  lat (usec)   : 250=0.51%, 500=95.68%, 750=2.96%, 1000=0.37%
  lat (msec)   : 2=0.18%, 4=0.26%, 10=0.03%, 20=0.03%
  cpu          : usr=2.46%, sys=2.30%, ctx=26799, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,26796,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1248MiB/s (1309MB/s), 1248MiB/s-1248MiB/s (1309MB/s-1309MB/s), io=12.2GiB (13.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.5MiB/s (11.0MB/s), 10.5MiB/s-10.5MiB/s (11.0MB/s-11.0MB/s), io=105MiB (110MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/69247, sectors=8/1619080, merge=0/104727, ticks=1/9466, in_queue=9468, util=35.96%
```
