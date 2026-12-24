[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-24 21:16:38

refs/heads/del/vhost-qemu

[b0b82ae](https://github.com/rawstor/librawstor/commit/b0b82ae705ecfa7bbaeddfdcdb6e938d1c7c9045)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16894: Thu Dec 24 21:15:43 2026
  read: IOPS=46.8k, BW=183MiB/s (192MB/s)(1828MiB/10001msec)
    slat (nsec): min=458, max=38951, avg=1967.22, stdev=1216.87
    clat (usec): min=17, max=2999, avg=40.52, stdev=15.63
     lat (usec): min=19, max=3001, avg=42.49, stdev=15.64
    clat percentiles (usec):
     |  1.00th=[   21],  5.00th=[   23], 10.00th=[   25], 20.00th=[   28],
     | 30.00th=[   31], 40.00th=[   37], 50.00th=[   40], 60.00th=[   44],
     | 70.00th=[   49], 80.00th=[   53], 90.00th=[   58], 95.00th=[   62],
     | 99.00th=[   72], 99.50th=[   76], 99.90th=[   89], 99.95th=[   96],
     | 99.99th=[  253]
   bw (  KiB/s): min=163576, max=230464, per=100.00%, avg=187222.80, stdev=16907.80, samples=20
   iops        : min=40894, max=57616, avg=46805.75, stdev=4226.89, samples=20
  lat (usec)   : 20=0.24%, 50=71.35%, 100=28.37%, 250=0.03%, 500=0.01%
  lat (usec)   : 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=33.41%, sys=31.62%, ctx=235472, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=467851,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16900: Thu Dec 24 21:15:43 2026
  write: IOPS=7533, BW=29.4MiB/s (30.9MB/s)(294MiB/10001msec); 0 zone resets
    slat (nsec): min=689, max=43868, avg=5090.68, stdev=3553.42
    clat (usec): min=148, max=6910, avg=259.74, stdev=51.12
     lat (usec): min=152, max=6913, avg=264.83, stdev=51.43
    clat percentiles (usec):
     |  1.00th=[  196],  5.00th=[  210], 10.00th=[  219], 20.00th=[  231],
     | 30.00th=[  241], 40.00th=[  249], 50.00th=[  258], 60.00th=[  265],
     | 70.00th=[  277], 80.00th=[  285], 90.00th=[  302], 95.00th=[  314],
     | 99.00th=[  355], 99.50th=[  375], 99.90th=[  429], 99.95th=[  490],
     | 99.99th=[ 1045]
   bw (  KiB/s): min=27912, max=31166, per=100.00%, avg=30149.15, stdev=765.42, samples=20
   iops        : min= 6978, max= 7791, avg=7537.25, stdev=191.31, samples=20
  lat (usec)   : 250=41.90%, 500=58.05%, 750=0.03%, 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%, 10=0.01%
  cpu          : usr=10.90%, sys=7.39%, ctx=42644, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,75342,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=183MiB/s (192MB/s), 183MiB/s-183MiB/s (192MB/s-192MB/s), io=1828MiB (1916MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=29.4MiB/s (30.9MB/s), 29.4MiB/s-29.4MiB/s (30.9MB/s-30.9MB/s), io=294MiB (309MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=65/396982, sectors=520/3175856, merge=0/0, ticks=829/95281, in_queue=96110, util=25.95%, aggrios=6/117336, aggsectors=260/1821496, aggrmerge=26/110351, aggrticks=32/3769, aggrin_queue=3801, aggrutil=23.04%
  nvme0n1: ios=13/0, sectors=520/0, merge=52/0, ticks=65/0, in_queue=66, util=0.26%
  nvme1n1: ios=0/234672, sectors=0/3642992, merge=0/220702, ticks=0/7538, in_queue=7537, util=23.04%
```
