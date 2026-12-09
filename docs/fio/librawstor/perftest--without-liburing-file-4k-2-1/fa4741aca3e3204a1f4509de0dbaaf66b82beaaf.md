[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-09 16:48:59

refs/heads/add/mds-membership-records

[fa4741a](https://github.com/rawstor/librawstor/commit/fa4741aca3e3204a1f4509de0dbaaf66b82beaaf)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16986: Wed Dec  9 16:47:25 2026
  read: IOPS=526k, BW=2055MiB/s (2155MB/s)(20.1GiB/10001msec)
    slat (nsec): min=160, max=315818, avg=247.39, stdev=440.00
    clat (nsec): min=1772, max=323721, avg=3414.00, stdev=1832.34
     lat (nsec): min=1993, max=334347, avg=3661.39, stdev=1888.01
    clat percentiles (nsec):
     |  1.00th=[ 2040],  5.00th=[ 2256], 10.00th=[ 2448], 20.00th=[ 2832],
     | 30.00th=[ 3056], 40.00th=[ 3152], 50.00th=[ 3248], 60.00th=[ 3344],
     | 70.00th=[ 3440], 80.00th=[ 3600], 90.00th=[ 4704], 95.00th=[ 5408],
     | 99.00th=[ 5856], 99.50th=[ 7200], 99.90th=[15936], 99.95th=[26240],
     | 99.99th=[85504]
   bw (  MiB/s): min= 1882, max= 2125, per=100.00%, avg=2056.23, stdev=62.85, samples=20
   iops        : min=482020, max=544054, avg=526395.85, stdev=16090.35, samples=20
  lat (usec)   : 2=0.45%, 4=87.04%, 10=12.10%, 20=0.33%, 50=0.05%
  lat (usec)   : 100=0.02%, 250=0.01%, 500=0.01%
  cpu          : usr=45.73%, sys=54.25%, ctx=82, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5261118,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16992: Wed Dec  9 16:47:25 2026
  write: IOPS=3146, BW=12.3MiB/s (12.9MB/s)(123MiB/10001msec); 0 zone resets
    slat (nsec): min=331, max=110158, avg=629.63, stdev=965.40
    clat (usec): min=201, max=194534, avg=634.75, stdev=1573.44
     lat (usec): min=202, max=194535, avg=635.38, stdev=1573.44
    clat percentiles (usec):
     |  1.00th=[  243],  5.00th=[  289], 10.00th=[  416], 20.00th=[  519],
     | 30.00th=[  545], 40.00th=[  562], 50.00th=[  586], 60.00th=[  611],
     | 70.00th=[  635], 80.00th=[  709], 90.00th=[  873], 95.00th=[  979],
     | 99.00th=[ 1369], 99.50th=[ 1598], 99.90th=[ 2474], 99.95th=[ 3294],
     | 99.99th=[15401]
   bw (  KiB/s): min= 7880, max=13472, per=100.00%, avg=12590.20, stdev=1203.95, samples=20
   iops        : min= 1970, max= 3368, avg=3147.45, stdev=300.98, samples=20
  lat (usec)   : 250=1.63%, 500=13.60%, 750=67.01%, 1000=13.39%
  lat (msec)   : 2=4.15%, 4=0.19%, 10=0.01%, 20=0.02%, 250=0.01%
  cpu          : usr=0.79%, sys=5.82%, ctx=63243, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,31464,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=2055MiB/s (2155MB/s), 2055MiB/s-2055MiB/s (2155MB/s-2155MB/s), io=20.1GiB (21.5GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.3MiB/s (12.9MB/s), 12.3MiB/s-12.3MiB/s (12.9MB/s-12.9MB/s), io=123MiB (129MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=0/80171, sectors=0/1796504, merge=0/120663, ticks=0/31201, in_queue=31202, util=42.67%
```
