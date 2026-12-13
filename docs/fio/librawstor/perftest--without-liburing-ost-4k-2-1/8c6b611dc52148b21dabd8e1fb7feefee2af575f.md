[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-13 22:57:02

refs/heads/add/mds-resize-operation

[8c6b611](https://github.com/rawstor/librawstor/commit/8c6b611dc52148b21dabd8e1fb7feefee2af575f)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17251: Sun Dec 13 22:55:37 2026
  read: IOPS=17.8k, BW=69.7MiB/s (73.0MB/s)(697MiB/10001msec)
    slat (nsec): min=641, max=41738, avg=5070.47, stdev=2293.94
    clat (usec): min=41, max=3430, avg=105.87, stdev=28.46
     lat (usec): min=44, max=3437, avg=110.94, stdev=28.75
    clat percentiles (usec):
     |  1.00th=[   62],  5.00th=[   78], 10.00th=[   84], 20.00th=[   90],
     | 30.00th=[   96], 40.00th=[  100], 50.00th=[  105], 60.00th=[  111],
     | 70.00th=[  115], 80.00th=[  121], 90.00th=[  129], 95.00th=[  137],
     | 99.00th=[  157], 99.50th=[  165], 99.90th=[  204], 99.95th=[  249],
     | 99.99th=[ 1106]
   bw (  KiB/s): min=64528, max=76120, per=100.00%, avg=71370.45, stdev=2893.78, samples=20
   iops        : min=16132, max=19030, avg=17842.55, stdev=723.46, samples=20
  lat (usec)   : 50=0.12%, 100=39.13%, 250=60.69%, 500=0.02%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=35.66%, sys=36.25%, ctx=95732, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=178355,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17256: Sun Dec 13 22:55:37 2026
  write: IOPS=3166, BW=12.4MiB/s (13.0MB/s)(124MiB/10001msec); 0 zone resets
    slat (nsec): min=921, max=72766, avg=9434.29, stdev=3758.81
    clat (usec): min=337, max=4999, avg=620.39, stdev=262.74
     lat (usec): min=346, max=5011, avg=629.82, stdev=262.52
    clat percentiles (usec):
     |  1.00th=[  383],  5.00th=[  408], 10.00th=[  429], 20.00th=[  457],
     | 30.00th=[  482], 40.00th=[  510], 50.00th=[  545], 60.00th=[  619],
     | 70.00th=[  717], 80.00th=[  775], 90.00th=[  840], 95.00th=[  898],
     | 99.00th=[ 1221], 99.50th=[ 2212], 99.90th=[ 3752], 99.95th=[ 4113],
     | 99.99th=[ 4817]
   bw (  KiB/s): min=11951, max=13200, per=100.00%, avg=12670.95, stdev=362.68, samples=20
   iops        : min= 2987, max= 3300, avg=3167.65, stdev=90.69, samples=20
  lat (usec)   : 500=36.20%, 750=39.75%, 1000=21.74%
  lat (msec)   : 2=1.72%, 4=0.54%, 10=0.06%
  cpu          : usr=8.53%, sys=9.18%, ctx=27173, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,31666,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=69.7MiB/s (73.0MB/s), 69.7MiB/s-69.7MiB/s (73.0MB/s-73.0MB/s), io=697MiB (731MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.4MiB/s (13.0MB/s), 12.4MiB/s-12.4MiB/s (13.0MB/s-13.0MB/s), io=124MiB (130MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/77289, sectors=8/1788392, merge=0/120799, ticks=3/11178, in_queue=11181, util=30.87%
```
