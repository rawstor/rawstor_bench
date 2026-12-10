[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-10 21:57:15

refs/heads/ref/nil-account-owner

[d653dda](https://github.com/rawstor/librawstor/commit/d653dda0ddade0d34a195eeeb8713a1cd5cfbe88)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17189: Thu Dec 10 21:56:28 2026
  read: IOPS=39.8k, BW=156MiB/s (163MB/s)(1557MiB/10001msec)
    slat (nsec): min=514, max=66163, avg=2425.47, stdev=886.01
    clat (usec): min=20, max=429, avg=47.43, stdev= 9.44
     lat (usec): min=21, max=431, avg=49.86, stdev= 9.43
    clat percentiles (usec):
     |  1.00th=[   23],  5.00th=[   33], 10.00th=[   42], 20.00th=[   44],
     | 30.00th=[   44], 40.00th=[   45], 50.00th=[   46], 60.00th=[   48],
     | 70.00th=[   50], 80.00th=[   53], 90.00th=[   59], 95.00th=[   64],
     | 99.00th=[   75], 99.50th=[   79], 99.90th=[   94], 99.95th=[  104],
     | 99.99th=[  161]
   bw (  KiB/s): min=147624, max=171624, per=100.00%, avg=159478.80, stdev=5551.61, samples=20
   iops        : min=36906, max=42906, avg=39869.60, stdev=1387.93, samples=20
  lat (usec)   : 50=72.42%, 100=27.52%, 250=0.06%, 500=0.01%
  cpu          : usr=36.90%, sys=33.26%, ctx=189629, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=398474,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17194: Thu Dec 10 21:56:28 2026
  write: IOPS=3107, BW=12.1MiB/s (12.7MB/s)(121MiB/10001msec); 0 zone resets
    slat (nsec): min=1036, max=55391, avg=7099.97, stdev=3331.10
    clat (usec): min=379, max=5253, avg=635.19, stdev=137.02
     lat (usec): min=386, max=5261, avg=642.29, stdev=136.76
    clat percentiles (usec):
     |  1.00th=[  449],  5.00th=[  486], 10.00th=[  510], 20.00th=[  537],
     | 30.00th=[  562], 40.00th=[  578], 50.00th=[  603], 60.00th=[  627],
     | 70.00th=[  660], 80.00th=[  717], 90.00th=[  824], 95.00th=[  898],
     | 99.00th=[ 1037], 99.50th=[ 1090], 99.90th=[ 1303], 99.95th=[ 1713],
     | 99.99th=[ 3261]
   bw (  KiB/s): min=11783, max=12905, per=100.00%, avg=12437.25, stdev=364.89, samples=20
   iops        : min= 2945, max= 3226, avg=3109.25, stdev=91.27, samples=20
  lat (usec)   : 500=7.71%, 750=76.32%, 1000=14.41%
  lat (msec)   : 2=1.53%, 4=0.03%, 10=0.01%
  cpu          : usr=6.94%, sys=5.51%, ctx=29475, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,31080,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=156MiB/s (163MB/s), 156MiB/s-156MiB/s (163MB/s-163MB/s), io=1557MiB (1632MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.1MiB/s (12.7MB/s), 12.1MiB/s-12.1MiB/s (12.7MB/s-12.7MB/s), io=121MiB (127MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/76796, sectors=0/1708856, merge=0/114515, ticks=0/31478, in_queue=31480, util=36.85%
```
