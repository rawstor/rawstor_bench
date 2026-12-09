[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-09 17:42:22

refs/heads/add/raw-logstore

[eb9c6df](https://github.com/rawstor/librawstor/commit/eb9c6dfcbd1742acc969abe22714dbeb036ebd36)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17770: Wed Dec  9 17:41:53 2026
  read: IOPS=26.6k, BW=104MiB/s (109MB/s)(1038MiB/10001msec)
    slat (nsec): min=521, max=46611, avg=3753.60, stdev=1564.84
    clat (usec): min=33, max=1428, avg=70.61, stdev=13.04
     lat (usec): min=36, max=1434, avg=74.36, stdev=13.16
    clat percentiles (usec):
     |  1.00th=[   37],  5.00th=[   52], 10.00th=[   60], 20.00th=[   65],
     | 30.00th=[   68], 40.00th=[   69], 50.00th=[   70], 60.00th=[   71],
     | 70.00th=[   74], 80.00th=[   80], 90.00th=[   86], 95.00th=[   92],
     | 99.00th=[  106], 99.50th=[  112], 99.90th=[  129], 99.95th=[  139],
     | 99.99th=[  169]
   bw (  KiB/s): min=99584, max=110184, per=100.00%, avg=106306.60, stdev=3474.85, samples=20
   iops        : min=24896, max=27546, avg=26576.50, stdev=868.67, samples=20
  lat (usec)   : 50=4.60%, 100=93.53%, 250=1.87%, 500=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=36.09%, sys=44.32%, ctx=113573, majf=0, minf=40
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=265638,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17775: Wed Dec  9 17:41:53 2026
  write: IOPS=3802, BW=14.9MiB/s (15.6MB/s)(149MiB/10001msec); 0 zone resets
    slat (nsec): min=942, max=56496, avg=9995.52, stdev=3757.88
    clat (usec): min=332, max=4260, avg=514.09, stdev=171.54
     lat (usec): min=341, max=4261, avg=524.09, stdev=171.29
    clat percentiles (usec):
     |  1.00th=[  367],  5.00th=[  392], 10.00th=[  404], 20.00th=[  424],
     | 30.00th=[  437], 40.00th=[  453], 50.00th=[  469], 60.00th=[  494],
     | 70.00th=[  537], 80.00th=[  586], 90.00th=[  652], 95.00th=[  717],
     | 99.00th=[ 1139], 99.50th=[ 1500], 99.90th=[ 2507], 99.95th=[ 3294],
     | 99.99th=[ 4113]
   bw (  KiB/s): min=14536, max=15616, per=100.00%, avg=15215.90, stdev=314.29, samples=20
   iops        : min= 3634, max= 3904, avg=3803.85, stdev=78.54, samples=20
  lat (usec)   : 500=61.94%, 750=34.41%, 1000=2.33%
  lat (msec)   : 2=1.13%, 4=0.17%, 10=0.02%
  cpu          : usr=10.38%, sys=12.60%, ctx=36508, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,38026,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=104MiB/s (109MB/s), 104MiB/s-104MiB/s (109MB/s-109MB/s), io=1038MiB (1088MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.9MiB/s (15.6MB/s), 14.9MiB/s-14.9MiB/s (15.6MB/s-15.6MB/s), io=149MiB (156MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/96091, sectors=8/2203040, merge=0/152839, ticks=2/11509, in_queue=11511, util=31.22%
```
