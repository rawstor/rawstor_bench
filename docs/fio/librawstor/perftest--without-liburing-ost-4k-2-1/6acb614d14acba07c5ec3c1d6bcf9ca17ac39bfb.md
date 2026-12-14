[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-14 08:40:09

refs/heads/add/mds-writer-takeover

[6acb614](https://github.com/rawstor/librawstor/commit/6acb614d14acba07c5ec3c1d6bcf9ca17ac39bfb)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16990: Mon Dec 14 08:38:34 2026
  read: IOPS=49.6k, BW=194MiB/s (203MB/s)(1938MiB/10001msec)
    slat (nsec): min=320, max=62625, avg=1357.11, stdev=490.18
    clat (usec): min=20, max=2099, avg=38.73, stdev= 7.98
     lat (usec): min=21, max=2100, avg=40.09, stdev= 8.01
    clat percentiles (usec):
     |  1.00th=[   24],  5.00th=[   30], 10.00th=[   32], 20.00th=[   35],
     | 30.00th=[   37], 40.00th=[   38], 50.00th=[   39], 60.00th=[   40],
     | 70.00th=[   42], 80.00th=[   43], 90.00th=[   46], 95.00th=[   49],
     | 99.00th=[   56], 99.50th=[   59], 99.90th=[   68], 99.95th=[   72],
     | 99.99th=[  102]
   bw (  KiB/s): min=187008, max=203952, per=100.00%, avg=198555.90, stdev=4892.19, samples=20
   iops        : min=46752, max=50988, avg=49638.85, stdev=1223.04, samples=20
  lat (usec)   : 50=96.75%, 100=3.24%, 250=0.01%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=26.89%, sys=49.18%, ctx=251055, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=496218,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16994: Mon Dec 14 08:38:34 2026
  write: IOPS=4982, BW=19.5MiB/s (20.4MB/s)(195MiB/10001msec); 0 zone resets
    slat (nsec): min=450, max=115303, avg=2378.11, stdev=1329.69
    clat (usec): min=223, max=18521, avg=398.64, stdev=214.23
     lat (usec): min=226, max=18524, avg=401.02, stdev=214.26
    clat percentiles (usec):
     |  1.00th=[  245],  5.00th=[  260], 10.00th=[  269], 20.00th=[  293],
     | 30.00th=[  314], 40.00th=[  334], 50.00th=[  359], 60.00th=[  383],
     | 70.00th=[  449], 80.00th=[  515], 90.00th=[  553], 95.00th=[  594],
     | 99.00th=[  791], 99.50th=[  938], 99.90th=[ 2114], 99.95th=[ 3163],
     | 99.99th=[ 8586]
   bw (  KiB/s): min=16792, max=21136, per=100.00%, avg=19935.85, stdev=971.80, samples=20
   iops        : min= 4198, max= 5284, avg=4983.95, stdev=242.97, samples=20
  lat (usec)   : 250=1.91%, 500=75.42%, 750=21.49%, 1000=0.77%
  lat (msec)   : 2=0.29%, 4=0.09%, 10=0.02%, 20=0.01%
  cpu          : usr=3.15%, sys=6.70%, ctx=41773, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,49833,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=194MiB/s (203MB/s), 194MiB/s-194MiB/s (203MB/s-203MB/s), io=1938MiB (2033MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=19.5MiB/s (20.4MB/s), 19.5MiB/s-19.5MiB/s (20.4MB/s-20.4MB/s), io=195MiB (204MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/115864, sectors=8/2505240, merge=0/170451, ticks=2/25092, in_queue=25093, util=38.22%
```
