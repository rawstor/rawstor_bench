[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-10 12:33:26

refs/heads/code-coverage-agent/fix-188633334-911583424-134481b2-0f96-4fd1-aefa-790962ba3f62

[c2927cd](https://github.com/rawstor/librawstor/commit/c2927cdfcaea03dec45c6b954eb6e9fb66dbfdf0)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17164: Thu Dec 10 12:31:49 2026
  read: IOPS=37.4k, BW=146MiB/s (153MB/s)(1460MiB/10001msec)
    slat (nsec): min=678, max=72604, avg=3144.27, stdev=1132.97
    clat (usec): min=23, max=603, avg=49.77, stdev=10.74
     lat (usec): min=25, max=605, avg=52.92, stdev=10.76
    clat percentiles (usec):
     |  1.00th=[   26],  5.00th=[   37], 10.00th=[   40], 20.00th=[   44],
     | 30.00th=[   45], 40.00th=[   46], 50.00th=[   48], 60.00th=[   50],
     | 70.00th=[   53], 80.00th=[   58], 90.00th=[   64], 95.00th=[   69],
     | 99.00th=[   82], 99.50th=[   87], 99.90th=[  105], 99.95th=[  117],
     | 99.99th=[  169]
   bw (  KiB/s): min=139110, max=155736, per=100.00%, avg=149606.75, stdev=5944.13, samples=20
   iops        : min=34777, max=38934, avg=37401.60, stdev=1486.04, samples=20
  lat (usec)   : 50=59.63%, 100=40.22%, 250=0.14%, 500=0.01%, 750=0.01%
  cpu          : usr=36.98%, sys=36.20%, ctx=164492, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=373846,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17168: Thu Dec 10 12:31:49 2026
  write: IOPS=4456, BW=17.4MiB/s (18.3MB/s)(174MiB/10001msec); 0 zone resets
    slat (nsec): min=1061, max=41017, avg=8008.14, stdev=3058.49
    clat (usec): min=251, max=5117, avg=439.23, stdev=158.79
     lat (usec): min=258, max=5124, avg=447.24, stdev=158.56
    clat percentiles (usec):
     |  1.00th=[  297],  5.00th=[  322], 10.00th=[  334], 20.00th=[  355],
     | 30.00th=[  375], 40.00th=[  388], 50.00th=[  408], 60.00th=[  424],
     | 70.00th=[  449], 80.00th=[  490], 90.00th=[  562], 95.00th=[  635],
     | 99.00th=[  979], 99.50th=[ 1319], 99.90th=[ 2245], 99.95th=[ 2638],
     | 99.99th=[ 4359]
   bw (  KiB/s): min=16945, max=18368, per=100.00%, avg=17833.80, stdev=439.83, samples=20
   iops        : min= 4236, max= 4592, avg=4458.40, stdev=109.97, samples=20
  lat (usec)   : 500=81.62%, 750=16.17%, 1000=1.26%
  lat (msec)   : 2=0.80%, 4=0.14%, 10=0.02%
  cpu          : usr=9.63%, sys=9.64%, ctx=41573, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,44568,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=146MiB/s (153MB/s), 146MiB/s-146MiB/s (153MB/s-153MB/s), io=1460MiB (1531MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=17.4MiB/s (18.3MB/s), 17.4MiB/s-17.4MiB/s (18.3MB/s-18.3MB/s), io=174MiB (183MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/111123, sectors=0/2399288, merge=0/165563, ticks=0/12287, in_queue=12287, util=29.47%
```
