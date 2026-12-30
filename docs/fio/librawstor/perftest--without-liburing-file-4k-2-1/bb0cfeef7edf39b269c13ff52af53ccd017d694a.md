[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-30 18:21:12

refs/heads/rawlogstore/06-space-accounting

[bb0cfee](https://github.com/rawstor/librawstor/commit/bb0cfeef7edf39b269c13ff52af53ccd017d694a)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=3183: Wed Dec 30 18:10:29 2026
  read: IOPS=368k, BW=1439MiB/s (1509MB/s)(14.1GiB/10001msec)
    slat (nsec): min=796, max=79703, avg=952.97, stdev=358.19
    clat (nsec): min=2927, max=105905, avg=4266.48, stdev=857.49
     lat (nsec): min=3867, max=106820, avg=5219.45, stdev=970.82
    clat percentiles (nsec):
     |  1.00th=[ 3792],  5.00th=[ 3888], 10.00th=[ 3952], 20.00th=[ 4048],
     | 30.00th=[ 4080], 40.00th=[ 4128], 50.00th=[ 4192], 60.00th=[ 4256],
     | 70.00th=[ 4320], 80.00th=[ 4384], 90.00th=[ 4448], 95.00th=[ 4576],
     | 99.00th=[ 5792], 99.50th=[10944], 99.90th=[16512], 99.95th=[19072],
     | 99.99th=[23936]
   bw (  MiB/s): min= 1387, max= 1466, per=100.00%, avg=1439.74, stdev=15.82, samples=20
   iops        : min=355112, max=375372, avg=368574.75, stdev=4049.28, samples=20
  lat (usec)   : 4=14.50%, 10=84.98%, 20=0.48%, 50=0.03%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=53.67%, sys=46.32%, ctx=123, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3683643,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=3195: Wed Dec 30 18:10:29 2026
  write: IOPS=3645, BW=14.2MiB/s (14.9MB/s)(142MiB/10001msec); 0 zone resets
    slat (nsec): min=1096, max=42414, avg=3767.60, stdev=2437.32
    clat (usec): min=332, max=6859, avg=543.79, stdev=131.80
     lat (usec): min=336, max=6866, avg=547.56, stdev=131.93
    clat percentiles (usec):
     |  1.00th=[  383],  5.00th=[  412], 10.00th=[  429], 20.00th=[  453],
     | 30.00th=[  474], 40.00th=[  494], 50.00th=[  523], 60.00th=[  553],
     | 70.00th=[  586], 80.00th=[  619], 90.00th=[  668], 95.00th=[  734],
     | 99.00th=[  881], 99.50th=[  955], 99.90th=[ 1762], 99.95th=[ 2180],
     | 99.99th=[ 4178]
   bw (  KiB/s): min=13675, max=15144, per=100.00%, avg=14589.20, stdev=325.15, samples=20
   iops        : min= 3418, max= 3786, avg=3647.25, stdev=81.39, samples=20
  lat (usec)   : 500=42.11%, 750=53.61%, 1000=3.90%
  lat (msec)   : 2=0.31%, 4=0.06%, 10=0.01%
  cpu          : usr=5.17%, sys=2.79%, ctx=34320, majf=0, minf=39
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,36460,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1439MiB/s (1509MB/s), 1439MiB/s-1439MiB/s (1509MB/s-1509MB/s), io=14.1GiB (15.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.2MiB/s (14.9MB/s), 14.2MiB/s-14.2MiB/s (14.9MB/s-14.9MB/s), io=142MiB (149MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/87563, sectors=8/1988352, merge=0/140186, ticks=0/24606, in_queue=24608, util=38.88%
```
