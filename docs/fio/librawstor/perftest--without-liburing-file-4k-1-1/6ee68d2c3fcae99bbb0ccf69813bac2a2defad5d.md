[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-15 15:25:45

refs/heads/add/reconstruct-membership

[6ee68d2](https://github.com/rawstor/librawstor/commit/6ee68d2c3fcae99bbb0ccf69813bac2a2defad5d)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17201: Tue Dec 15 15:25:16 2026
  read: IOPS=298k, BW=1163MiB/s (1219MB/s)(11.4GiB/10001msec)
    slat (nsec): min=470, max=44282, avg=588.93, stdev=279.47
    clat (nsec): min=1753, max=85399, avg=2520.14, stdev=617.70
     lat (nsec): min=2264, max=85960, avg=3109.07, stdev=701.71
    clat percentiles (nsec):
     |  1.00th=[ 2008],  5.00th=[ 2064], 10.00th=[ 2096], 20.00th=[ 2192],
     | 30.00th=[ 2448], 40.00th=[ 2512], 50.00th=[ 2544], 60.00th=[ 2576],
     | 70.00th=[ 2608], 80.00th=[ 2640], 90.00th=[ 2736], 95.00th=[ 2800],
     | 99.00th=[ 3504], 99.50th=[ 4128], 99.90th=[11840], 99.95th=[13376],
     | 99.99th=[19840]
   bw (  MiB/s): min= 1121, max= 1181, per=100.00%, avg=1163.19, stdev=13.94, samples=20
   iops        : min=287220, max=302386, avg=297777.35, stdev=3568.09, samples=20
  lat (usec)   : 2=0.94%, 4=98.51%, 10=0.30%, 20=0.24%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=56.49%, sys=43.49%, ctx=57, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2976333,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17203: Tue Dec 15 15:25:16 2026
  write: IOPS=3161, BW=12.3MiB/s (12.9MB/s)(123MiB/10001msec); 0 zone resets
    slat (nsec): min=1432, max=24867, avg=2623.90, stdev=1035.85
    clat (usec): min=224, max=12800, avg=312.31, stdev=158.80
     lat (usec): min=226, max=12803, avg=314.93, stdev=158.81
    clat percentiles (usec):
     |  1.00th=[  237],  5.00th=[  247], 10.00th=[  253], 20.00th=[  265],
     | 30.00th=[  277], 40.00th=[  293], 50.00th=[  306], 60.00th=[  314],
     | 70.00th=[  326], 80.00th=[  343], 90.00th=[  367], 95.00th=[  392],
     | 99.00th=[  537], 99.50th=[  619], 99.90th=[ 1172], 99.95th=[ 1729],
     | 99.99th=[11338]
   bw (  KiB/s): min=11687, max=13154, per=100.00%, avg=12649.40, stdev=383.64, samples=20
   iops        : min= 2921, max= 3288, avg=3162.25, stdev=95.95, samples=20
  lat (usec)   : 250=7.12%, 500=91.49%, 750=1.16%, 1000=0.10%
  lat (msec)   : 2=0.09%, 4=0.03%, 20=0.01%
  cpu          : usr=3.29%, sys=11.53%, ctx=63528, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,31614,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1163MiB/s (1219MB/s), 1163MiB/s-1163MiB/s (1219MB/s-1219MB/s), io=11.4GiB (12.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.3MiB/s (12.9MB/s), 12.3MiB/s-12.3MiB/s (12.9MB/s-12.9MB/s), io=123MiB (129MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/80192, sectors=0/1821952, merge=0/121130, ticks=0/9684, in_queue=9684, util=36.29%
```
