[&lt; back](..)

# perftest-file-4k-1-1

2026-12-30 13:01:33

refs/heads/main

[ed84c5e](https://github.com/rawstor/librawstor/commit/ed84c5edef197cdd2bd0e76bc0bdbe9bcff184e3)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2590: Wed Dec 30 13:00:38 2026
  read: IOPS=310k, BW=1213MiB/s (1272MB/s)(11.8GiB/10001msec)
    slat (nsec): min=581, max=93200, avg=641.85, stdev=310.08
    clat (nsec): min=1894, max=79906, avg=2295.28, stdev=579.80
     lat (nsec): min=2525, max=99131, avg=2937.12, stdev=673.60
    clat percentiles (nsec):
     |  1.00th=[ 2040],  5.00th=[ 2096], 10.00th=[ 2128], 20.00th=[ 2160],
     | 30.00th=[ 2192], 40.00th=[ 2224], 50.00th=[ 2256], 60.00th=[ 2256],
     | 70.00th=[ 2288], 80.00th=[ 2320], 90.00th=[ 2416], 95.00th=[ 2512],
     | 99.00th=[ 3056], 99.50th=[ 3600], 99.90th=[11968], 99.95th=[13248],
     | 99.99th=[20864]
   bw (  MiB/s): min= 1186, max= 1225, per=100.00%, avg=1213.63, stdev= 9.41, samples=20
   iops        : min=303628, max=313606, avg=310689.25, stdev=2409.18, samples=20
  lat (usec)   : 2=0.58%, 4=99.08%, 10=0.11%, 20=0.22%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=46.28%, sys=53.70%, ctx=51, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3105108,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2595: Wed Dec 30 13:00:38 2026
  write: IOPS=2572, BW=10.0MiB/s (10.5MB/s)(101MiB/10001msec); 0 zone resets
    slat (nsec): min=1563, max=29544, avg=2923.18, stdev=1169.21
    clat (usec): min=241, max=12454, avg=384.33, stdev=298.25
     lat (usec): min=243, max=12462, avg=387.25, stdev=298.32
    clat percentiles (usec):
     |  1.00th=[  262],  5.00th=[  277], 10.00th=[  285], 20.00th=[  306],
     | 30.00th=[  326], 40.00th=[  338], 50.00th=[  347], 60.00th=[  363],
     | 70.00th=[  379], 80.00th=[  408], 90.00th=[  461], 95.00th=[  515],
     | 99.00th=[ 1045], 99.50th=[ 2040], 99.90th=[ 4555], 99.95th=[ 7504],
     | 99.99th=[11338]
   bw (  KiB/s): min= 8120, max=11424, per=100.00%, avg=10294.70, stdev=1062.70, samples=20
   iops        : min= 2030, max= 2856, avg=2573.60, stdev=265.66, samples=20
  lat (usec)   : 250=0.10%, 500=93.91%, 750=4.57%, 1000=0.39%
  lat (msec)   : 2=0.52%, 4=0.40%, 10=0.10%, 20=0.01%
  cpu          : usr=2.56%, sys=2.42%, ctx=25728, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,25728,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1213MiB/s (1272MB/s), 1213MiB/s-1213MiB/s (1272MB/s-1272MB/s), io=11.8GiB (12.7GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.0MiB/s (10.5MB/s), 10.0MiB/s-10.0MiB/s (10.5MB/s-10.5MB/s), io=101MiB (105MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/66209, sectors=0/1542288, merge=0/100131, ticks=0/9773, in_queue=9781, util=36.28%
```
