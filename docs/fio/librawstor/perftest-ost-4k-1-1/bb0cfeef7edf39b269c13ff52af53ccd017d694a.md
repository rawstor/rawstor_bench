[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-30 18:21:12

refs/heads/rawlogstore/06-space-accounting

[bb0cfee](https://github.com/rawstor/librawstor/commit/bb0cfeef7edf39b269c13ff52af53ccd017d694a)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2589: Wed Dec 30 18:15:37 2026
  read: IOPS=10.6k, BW=41.5MiB/s (43.5MB/s)(415MiB/10001msec)
    slat (nsec): min=4889, max=56355, avg=6238.43, stdev=1812.67
    clat (usec): min=69, max=2012, avg=86.62, stdev=15.27
     lat (usec): min=74, max=2020, avg=92.86, stdev=16.17
    clat percentiles (usec):
     |  1.00th=[   72],  5.00th=[   73], 10.00th=[   75], 20.00th=[   76],
     | 30.00th=[   76], 40.00th=[   78], 50.00th=[   80], 60.00th=[   88],
     | 70.00th=[   98], 80.00th=[  100], 90.00th=[  103], 95.00th=[  110],
     | 99.00th=[  126], 99.50th=[  129], 99.90th=[  139], 99.95th=[  147],
     | 99.99th=[  172]
   bw (  KiB/s): min=35568, max=46800, per=100.00%, avg=42481.05, stdev=3498.85, samples=20
   iops        : min= 8892, max=11700, avg=10620.15, stdev=874.72, samples=20
  lat (usec)   : 100=81.33%, 250=18.66%, 500=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=22.20%, sys=28.93%, ctx=106163, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=106154,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2594: Wed Dec 30 18:15:37 2026
  write: IOPS=2059, BW=8240KiB/s (8437kB/s)(80.5MiB/10001msec); 0 zone resets
    slat (nsec): min=7945, max=52008, avg=10498.07, stdev=2491.88
    clat (usec): min=335, max=13518, avg=473.02, stdev=300.40
     lat (usec): min=345, max=13528, avg=483.52, stdev=300.43
    clat percentiles (usec):
     |  1.00th=[  355],  5.00th=[  371], 10.00th=[  383], 20.00th=[  404],
     | 30.00th=[  420], 40.00th=[  433], 50.00th=[  445], 60.00th=[  457],
     | 70.00th=[  474], 80.00th=[  498], 90.00th=[  537], 95.00th=[  594],
     | 99.00th=[  889], 99.50th=[ 1582], 99.90th=[ 5080], 99.95th=[ 6325],
     | 99.99th=[13173]
   bw (  KiB/s): min= 7720, max= 8888, per=100.00%, avg=8242.75, stdev=290.62, samples=20
   iops        : min= 1930, max= 2222, avg=2060.65, stdev=72.69, samples=20
  lat (usec)   : 500=81.39%, 750=17.06%, 1000=0.74%
  lat (msec)   : 2=0.52%, 4=0.16%, 10=0.10%, 20=0.03%
  cpu          : usr=6.36%, sys=6.00%, ctx=20610, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20601,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=41.5MiB/s (43.5MB/s), 41.5MiB/s-41.5MiB/s (43.5MB/s-43.5MB/s), io=415MiB (435MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8240KiB/s (8437kB/s), 8240KiB/s-8240KiB/s (8437kB/s-8437kB/s), io=80.5MiB (84.4MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/52857, sectors=24/1354344, merge=0/80657, ticks=0/7995, in_queue=7996, util=27.82%
```
