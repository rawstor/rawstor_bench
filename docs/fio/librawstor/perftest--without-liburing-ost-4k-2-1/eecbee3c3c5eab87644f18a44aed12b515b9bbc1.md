[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-27 01:00:33

refs/heads/fix/reconstruct-versions

[eecbee3](https://github.com/rawstor/librawstor/commit/eecbee3c3c5eab87644f18a44aed12b515b9bbc1)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16987: Sun Dec 27 00:47:52 2026
  read: IOPS=18.1k, BW=70.9MiB/s (74.3MB/s)(709MiB/10001msec)
    slat (nsec): min=821, max=450274, avg=7021.52, stdev=2859.81
    clat (usec): min=41, max=3499, avg=101.81, stdev=29.74
     lat (usec): min=46, max=3506, avg=108.83, stdev=29.81
    clat percentiles (usec):
     |  1.00th=[   58],  5.00th=[   75], 10.00th=[   81], 20.00th=[   88],
     | 30.00th=[   93], 40.00th=[   96], 50.00th=[   99], 60.00th=[  103],
     | 70.00th=[  109], 80.00th=[  116], 90.00th=[  125], 95.00th=[  135],
     | 99.00th=[  161], 99.50th=[  174], 99.90th=[  204], 99.95th=[  247],
     | 99.99th=[ 1090]
   bw (  KiB/s): min=69952, max=77058, per=100.00%, avg=72631.25, stdev=2010.09, samples=20
   iops        : min=17488, max=19264, avg=18157.70, stdev=502.47, samples=20
  lat (usec)   : 50=0.36%, 100=52.52%, 250=47.08%, 500=0.02%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=41.20%, sys=40.14%, ctx=73965, majf=0, minf=46
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=181503,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16993: Sun Dec 27 00:47:52 2026
  write: IOPS=3913, BW=15.3MiB/s (16.0MB/s)(153MiB/10001msec); 0 zone resets
    slat (nsec): min=1102, max=53089, avg=11907.48, stdev=4197.07
    clat (usec): min=356, max=2504, avg=497.16, stdev=85.04
     lat (usec): min=366, max=2519, avg=509.07, stdev=85.16
    clat percentiles (usec):
     |  1.00th=[  396],  5.00th=[  416], 10.00th=[  429], 20.00th=[  449],
     | 30.00th=[  465], 40.00th=[  478], 50.00th=[  490], 60.00th=[  502],
     | 70.00th=[  515], 80.00th=[  529], 90.00th=[  562], 95.00th=[  594],
     | 99.00th=[  717], 99.50th=[  799], 99.90th=[ 1729], 99.95th=[ 1991],
     | 99.99th=[ 2343]
   bw (  KiB/s): min=15366, max=15871, per=100.00%, avg=15659.40, stdev=132.78, samples=20
   iops        : min= 3841, max= 3967, avg=3914.75, stdev=33.20, samples=20
  lat (usec)   : 500=59.41%, 750=39.86%, 1000=0.47%
  lat (msec)   : 2=0.22%, 4=0.05%
  cpu          : usr=12.42%, sys=13.85%, ctx=36458, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,39139,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=70.9MiB/s (74.3MB/s), 70.9MiB/s-70.9MiB/s (74.3MB/s-74.3MB/s), io=709MiB (743MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=15.3MiB/s (16.0MB/s), 15.3MiB/s-15.3MiB/s (16.0MB/s-16.0MB/s), io=153MiB (160MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/98007, sectors=0/2266728, merge=0/155169, ticks=0/12235, in_queue=12236, util=29.48%
```
