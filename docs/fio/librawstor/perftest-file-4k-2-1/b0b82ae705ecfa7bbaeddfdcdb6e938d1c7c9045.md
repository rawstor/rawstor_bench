[&lt; back](..)

# perftest-file-4k-2-1

2026-12-24 21:16:38

refs/heads/del/vhost-qemu

[b0b82ae](https://github.com/rawstor/librawstor/commit/b0b82ae705ecfa7bbaeddfdcdb6e938d1c7c9045)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16687: Thu Dec 24 21:16:00 2026
  read: IOPS=528k, BW=2061MiB/s (2161MB/s)(20.1GiB/10001msec)
    slat (nsec): min=345, max=56919, avg=478.64, stdev=259.38
    clat (nsec): min=2342, max=95453, avg=3130.18, stdev=712.63
     lat (nsec): min=2742, max=96017, avg=3608.82, stdev=780.42
    clat percentiles (nsec):
     |  1.00th=[ 2672],  5.00th=[ 2768], 10.00th=[ 2832], 20.00th=[ 2928],
     | 30.00th=[ 2992], 40.00th=[ 3024], 50.00th=[ 3088], 60.00th=[ 3120],
     | 70.00th=[ 3184], 80.00th=[ 3248], 90.00th=[ 3312], 95.00th=[ 3408],
     | 99.00th=[ 4384], 99.50th=[ 5344], 99.90th=[13888], 99.95th=[15680],
     | 99.99th=[19072]
   bw (  MiB/s): min= 2027, max= 2099, per=100.00%, avg=2061.88, stdev=17.37, samples=20
   iops        : min=519024, max=537574, avg=527840.75, stdev=4446.39, samples=20
  lat (usec)   : 4=98.61%, 10=1.04%, 20=0.34%, 50=0.01%, 100=0.01%
  cpu          : usr=51.29%, sys=48.71%, ctx=65, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5276654,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16694: Thu Dec 24 21:16:00 2026
  write: IOPS=3551, BW=13.9MiB/s (14.5MB/s)(139MiB/10001msec); 0 zone resets
    slat (nsec): min=551, max=108697, avg=1903.45, stdev=2225.46
    clat (usec): min=259, max=18232, avg=560.14, stdev=238.12
     lat (usec): min=262, max=18233, avg=562.05, stdev=238.06
    clat percentiles (usec):
     |  1.00th=[  322],  5.00th=[  351], 10.00th=[  371], 20.00th=[  404],
     | 30.00th=[  437], 40.00th=[  478], 50.00th=[  519], 60.00th=[  562],
     | 70.00th=[  619], 80.00th=[  725], 90.00th=[  807], 95.00th=[  873],
     | 99.00th=[ 1012], 99.50th=[ 1106], 99.90th=[ 1844], 99.95th=[ 2835],
     | 99.99th=[ 6915]
   bw (  KiB/s): min=13000, max=14872, per=100.00%, avg=14212.50, stdev=466.89, samples=20
   iops        : min= 3250, max= 3718, avg=3553.10, stdev=116.77, samples=20
  lat (usec)   : 500=45.52%, 750=37.90%, 1000=15.40%
  lat (msec)   : 2=1.10%, 4=0.05%, 10=0.02%, 20=0.01%
  cpu          : usr=2.78%, sys=2.14%, ctx=34053, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,35522,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=2061MiB/s (2161MB/s), 2061MiB/s-2061MiB/s (2161MB/s-2161MB/s), io=20.1GiB (21.6GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=13.9MiB/s (14.5MB/s), 13.9MiB/s-13.9MiB/s (14.5MB/s-14.5MB/s), io=139MiB (146MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=21/84377, sectors=1104/1891312, merge=0/123893, ticks=6/21247, in_queue=21254, util=40.20%
```
