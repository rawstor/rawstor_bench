[&lt; back](..)

# perftest-file-4k-1-1

2026-12-26 20:57:23

refs/heads/add/register-user-data

[9fa94a3](https://github.com/rawstor/librawstor/commit/9fa94a3a3b7eaa0937caaaf575afdc82e0e8ad91)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16996: Sat Dec 26 20:55:48 2026
  read: IOPS=326k, BW=1272MiB/s (1334MB/s)(12.4GiB/10001msec)
    slat (nsec): min=541, max=67005, avg=602.13, stdev=296.75
    clat (nsec): min=1853, max=75451, avg=2208.31, stdev=568.97
     lat (nsec): min=2434, max=76032, avg=2810.44, stdev=659.04
    clat percentiles (nsec):
     |  1.00th=[ 1992],  5.00th=[ 2040], 10.00th=[ 2064], 20.00th=[ 2096],
     | 30.00th=[ 2128], 40.00th=[ 2160], 50.00th=[ 2160], 60.00th=[ 2160],
     | 70.00th=[ 2192], 80.00th=[ 2224], 90.00th=[ 2288], 95.00th=[ 2416],
     | 99.00th=[ 3024], 99.50th=[ 3632], 99.90th=[11200], 99.95th=[15808],
     | 99.99th=[19328]
   bw (  MiB/s): min= 1225, max= 1286, per=100.00%, avg=1272.61, stdev=14.09, samples=20
   iops        : min=313796, max=329316, avg=325789.00, stdev=3607.38, samples=20
  lat (usec)   : 2=1.00%, 4=98.65%, 10=0.12%, 20=0.22%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=45.43%, sys=54.55%, ctx=167, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3256514,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17000: Sat Dec 26 20:55:48 2026
  write: IOPS=3051, BW=11.9MiB/s (12.5MB/s)(119MiB/10001msec); 0 zone resets
    slat (nsec): min=1423, max=24846, avg=2492.06, stdev=928.32
    clat (usec): min=231, max=10058, avg=323.89, stdev=108.02
     lat (usec): min=233, max=10061, avg=326.38, stdev=108.04
    clat percentiles (usec):
     |  1.00th=[  245],  5.00th=[  258], 10.00th=[  265], 20.00th=[  277],
     | 30.00th=[  293], 40.00th=[  310], 50.00th=[  318], 60.00th=[  326],
     | 70.00th=[  338], 80.00th=[  351], 90.00th=[  375], 95.00th=[  404],
     | 99.00th=[  545], 99.50th=[  635], 99.90th=[ 1139], 99.95th=[ 1319],
     | 99.99th=[ 4228]
   bw (  KiB/s): min=11470, max=12656, per=100.00%, avg=12211.15, stdev=319.88, samples=20
   iops        : min= 2867, max= 3164, avg=3052.75, stdev=80.02, samples=20
  lat (usec)   : 250=2.15%, 500=96.27%, 750=1.29%, 1000=0.14%
  lat (msec)   : 2=0.12%, 4=0.01%, 10=0.01%, 20=0.01%
  cpu          : usr=2.45%, sys=2.82%, ctx=30520, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,30520,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1272MiB/s (1334MB/s), 1272MiB/s-1272MiB/s (1334MB/s-1334MB/s), io=12.4GiB (13.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.9MiB/s (12.5MB/s), 11.9MiB/s-11.9MiB/s (12.5MB/s-12.5MB/s), io=119MiB (125MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/77761, sectors=0/1810696, merge=0/117508, ticks=0/9302, in_queue=9303, util=34.55%
```
