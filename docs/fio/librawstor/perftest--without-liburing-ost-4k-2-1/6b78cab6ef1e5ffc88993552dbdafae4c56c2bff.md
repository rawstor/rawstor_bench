[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-23 21:28:49

refs/heads/add/s3-gateway-design

[6b78cab](https://github.com/rawstor/librawstor/commit/6b78cab6ef1e5ffc88993552dbdafae4c56c2bff)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17238: Wed Dec 23 21:17:45 2026
  read: IOPS=46.5k, BW=182MiB/s (191MB/s)(1818MiB/10001msec)
    slat (nsec): min=480, max=83496, avg=1985.01, stdev=1258.98
    clat (usec): min=17, max=1229, avg=40.74, stdev=14.47
     lat (usec): min=19, max=1231, avg=42.72, stdev=14.48
    clat percentiles (usec):
     |  1.00th=[   21],  5.00th=[   23], 10.00th=[   25], 20.00th=[   28],
     | 30.00th=[   31], 40.00th=[   37], 50.00th=[   41], 60.00th=[   44],
     | 70.00th=[   50], 80.00th=[   53], 90.00th=[   57], 95.00th=[   62],
     | 99.00th=[   71], 99.50th=[   75], 99.90th=[   88], 99.95th=[   97],
     | 99.99th=[  249]
   bw (  KiB/s): min=169971, max=228120, per=100.00%, avg=186211.60, stdev=17012.69, samples=20
   iops        : min=42492, max=57030, avg=46552.80, stdev=4253.23, samples=20
  lat (usec)   : 20=0.58%, 50=69.36%, 100=30.01%, 250=0.04%, 500=0.01%
  lat (usec)   : 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=32.86%, sys=31.92%, ctx=232398, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=465351,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17245: Wed Dec 23 21:17:45 2026
  write: IOPS=7450, BW=29.1MiB/s (30.5MB/s)(291MiB/10001msec); 0 zone resets
    slat (nsec): min=734, max=42976, avg=4897.57, stdev=3471.39
    clat (usec): min=173, max=4419, avg=262.95, stdev=39.51
     lat (usec): min=179, max=4422, avg=267.84, stdev=39.93
    clat percentiles (usec):
     |  1.00th=[  204],  5.00th=[  217], 10.00th=[  225], 20.00th=[  237],
     | 30.00th=[  245], 40.00th=[  253], 50.00th=[  260], 60.00th=[  269],
     | 70.00th=[  277], 80.00th=[  289], 90.00th=[  302], 95.00th=[  314],
     | 99.00th=[  355], 99.50th=[  375], 99.90th=[  420], 99.95th=[  433],
     | 99.99th=[ 1303]
   bw (  KiB/s): min=29240, max=30352, per=100.00%, avg=29813.85, stdev=289.66, samples=20
   iops        : min= 7310, max= 7588, avg=7453.35, stdev=72.45, samples=20
  lat (usec)   : 250=37.13%, 500=62.86%, 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%, 10=0.01%
  cpu          : usr=10.34%, sys=7.15%, ctx=40543, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,74510,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=182MiB/s (191MB/s), 182MiB/s-182MiB/s (191MB/s-191MB/s), io=1818MiB (1906MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=29.1MiB/s (30.5MB/s), 29.1MiB/s-29.1MiB/s (30.5MB/s-30.5MB/s), io=291MiB (305MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/408644, sectors=0/3269152, merge=0/0, ticks=0/64406, in_queue=64406, util=26.58%, aggrios=0/113906, aggsectors=0/1856232, aggrmerge=0/118123, aggrticks=0/3972, aggrin_queue=3972, aggrutil=24.38%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/227812, sectors=0/3712464, merge=0/236246, ticks=0/7945, in_queue=7945, util=24.38%
```
