[&lt; back](..)

# perftest-file-4k-2-1

2026-12-16 14:06:03

refs/heads/rawlogstore/02-primitives

[2ab9eb9](https://github.com/rawstor/librawstor/commit/2ab9eb97df7dfacf948c2054f9bcedb3f3ddc269)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17245: Wed Dec 16 14:03:26 2026
  read: IOPS=508k, BW=1982MiB/s (2079MB/s)(19.4GiB/10001msec)
    slat (nsec): min=290, max=70747, avg=371.97, stdev=180.29
    clat (nsec): min=2634, max=101594, avg=3425.59, stdev=630.47
     lat (nsec): min=3014, max=101935, avg=3797.56, stdev=659.18
    clat percentiles (nsec):
     |  1.00th=[ 2960],  5.00th=[ 3088], 10.00th=[ 3120], 20.00th=[ 3216],
     | 30.00th=[ 3280], 40.00th=[ 3312], 50.00th=[ 3376], 60.00th=[ 3440],
     | 70.00th=[ 3472], 80.00th=[ 3568], 90.00th=[ 3664], 95.00th=[ 3792],
     | 99.00th=[ 4320], 99.50th=[ 4896], 99.90th=[11328], 99.95th=[14528],
     | 99.99th=[19072]
   bw (  MiB/s): min= 1835, max= 2033, per=100.00%, avg=1983.66, stdev=46.13, samples=20
   iops        : min=469887, max=520460, avg=507818.05, stdev=11808.28, samples=20
  lat (usec)   : 4=97.97%, 10=1.69%, 20=0.33%, 50=0.01%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=39.05%, sys=60.93%, ctx=58, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5075516,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17250: Wed Dec 16 14:03:26 2026
  write: IOPS=5018, BW=19.6MiB/s (20.6MB/s)(196MiB/10001msec); 0 zone resets
    slat (nsec): min=321, max=68373, avg=711.93, stdev=570.44
    clat (usec): min=215, max=6442, avg=397.45, stdev=175.61
     lat (usec): min=215, max=6443, avg=398.16, stdev=175.61
    clat percentiles (usec):
     |  1.00th=[  235],  5.00th=[  251], 10.00th=[  265], 20.00th=[  285],
     | 30.00th=[  306], 40.00th=[  322], 50.00th=[  347], 60.00th=[  379],
     | 70.00th=[  416], 80.00th=[  478], 90.00th=[  586], 95.00th=[  685],
     | 99.00th=[ 1045], 99.50th=[ 1287], 99.90th=[ 1975], 99.95th=[ 2376],
     | 99.99th=[ 3097]
   bw (  KiB/s): min=18280, max=21728, per=100.00%, avg=20084.60, stdev=982.78, samples=20
   iops        : min= 4570, max= 5432, avg=5021.05, stdev=245.72, samples=20
  lat (usec)   : 250=4.47%, 500=78.07%, 750=14.11%, 1000=2.16%
  lat (msec)   : 2=1.10%, 4=0.09%, 10=0.01%
  cpu          : usr=1.38%, sys=2.87%, ctx=55700, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,50192,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1982MiB/s (2079MB/s), 1982MiB/s-1982MiB/s (2079MB/s-2079MB/s), io=19.4GiB (20.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=19.6MiB/s (20.6MB/s), 19.6MiB/s-19.6MiB/s (20.6MB/s-20.6MB/s), io=196MiB (206MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/117686, sectors=8/2658264, merge=0/188018, ticks=1/27789, in_queue=27792, util=40.73%
```
