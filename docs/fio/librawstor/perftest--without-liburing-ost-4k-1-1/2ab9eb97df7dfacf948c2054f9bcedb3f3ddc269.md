[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-16 14:06:03

refs/heads/rawlogstore/02-primitives

[2ab9eb9](https://github.com/rawstor/librawstor/commit/2ab9eb97df7dfacf948c2054f9bcedb3f3ddc269)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17209: Wed Dec 16 13:57:47 2026
  read: IOPS=16.7k, BW=65.1MiB/s (68.2MB/s)(651MiB/10001msec)
    slat (nsec): min=1743, max=55302, avg=2750.91, stdev=1135.11
    clat (usec): min=43, max=644, avg=56.72, stdev=10.67
     lat (usec): min=45, max=649, avg=59.47, stdev=11.22
    clat percentiles (usec):
     |  1.00th=[   45],  5.00th=[   46], 10.00th=[   47], 20.00th=[   48],
     | 30.00th=[   49], 40.00th=[   50], 50.00th=[   54], 60.00th=[   61],
     | 70.00th=[   63], 80.00th=[   65], 90.00th=[   70], 95.00th=[   76],
     | 99.00th=[   89], 99.50th=[   94], 99.90th=[  119], 99.95th=[  133],
     | 99.99th=[  165]
   bw (  KiB/s): min=60840, max=73888, per=100.00%, avg=66685.00, stdev=3202.81, samples=20
   iops        : min=15210, max=18472, avg=16671.20, stdev=800.69, samples=20
  lat (usec)   : 50=39.39%, 100=60.33%, 250=0.27%, 500=0.01%, 750=0.01%
  cpu          : usr=17.66%, sys=25.75%, ctx=166637, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=166636,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17212: Wed Dec 16 13:57:47 2026
  write: IOPS=2485, BW=9943KiB/s (10.2MB/s)(97.1MiB/10001msec); 0 zone resets
    slat (nsec): min=3174, max=72299, avg=5925.23, stdev=1957.02
    clat (usec): min=237, max=48342, avg=395.20, stdev=752.99
     lat (usec): min=240, max=48348, avg=401.12, stdev=753.10
    clat percentiles (usec):
     |  1.00th=[  255],  5.00th=[  269], 10.00th=[  277], 20.00th=[  297],
     | 30.00th=[  314], 40.00th=[  326], 50.00th=[  338], 60.00th=[  351],
     | 70.00th=[  363], 80.00th=[  375], 90.00th=[  404], 95.00th=[  469],
     | 99.00th=[ 1778], 99.50th=[ 2507], 99.90th=[ 7308], 99.95th=[11469],
     | 99.99th=[42206]
   bw (  KiB/s): min= 5306, max=12032, per=100.00%, avg=9946.85, stdev=1883.48, samples=20
   iops        : min= 1326, max= 3008, avg=2486.65, stdev=470.91, samples=20
  lat (usec)   : 250=0.37%, 500=95.28%, 750=1.89%, 1000=0.49%
  lat (msec)   : 2=1.25%, 4=0.45%, 10=0.21%, 20=0.04%, 50=0.03%
  cpu          : usr=4.26%, sys=4.93%, ctx=24859, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,24859,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=65.1MiB/s (68.2MB/s), 65.1MiB/s-65.1MiB/s (68.2MB/s-68.2MB/s), io=651MiB (683MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9943KiB/s (10.2MB/s), 9943KiB/s-9943KiB/s (10.2MB/s-10.2MB/s), io=97.1MiB (102MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/65482, sectors=16/1525960, merge=0/98565, ticks=1/21463, in_queue=21465, util=32.98%
```
