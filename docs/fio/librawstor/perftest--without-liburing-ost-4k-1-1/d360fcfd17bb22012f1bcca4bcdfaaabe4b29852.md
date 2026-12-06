[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-06 21:57:51

refs/heads/docs/migration-membership

[d360fcf](https://github.com/rawstor/librawstor/commit/d360fcfd17bb22012f1bcca4bcdfaaabe4b29852)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17182: Sun Dec  6 21:57:05 2026
  read: IOPS=25.8k, BW=101MiB/s (106MB/s)(1007MiB/10001msec)
    slat (nsec): min=987, max=24863, avg=1324.82, stdev=721.34
    clat (usec): min=19, max=1163, avg=37.22, stdev=15.56
     lat (usec): min=21, max=1165, avg=38.54, stdev=15.58
    clat percentiles (usec):
     |  1.00th=[   21],  5.00th=[   21], 10.00th=[   22], 20.00th=[   22],
     | 30.00th=[   23], 40.00th=[   28], 50.00th=[   45], 60.00th=[   46],
     | 70.00th=[   47], 80.00th=[   48], 90.00th=[   53], 95.00th=[   56],
     | 99.00th=[   67], 99.50th=[   71], 99.90th=[  120], 99.95th=[  251],
     | 99.99th=[  355]
   bw (  KiB/s): min=77024, max=164264, per=100.00%, avg=103198.00, stdev=19231.74, samples=20
   iops        : min=19256, max=41066, avg=25799.45, stdev=4807.93, samples=20
  lat (usec)   : 20=0.01%, 50=85.93%, 100=13.95%, 250=0.06%, 500=0.05%
  lat (usec)   : 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=16.43%, sys=24.88%, ctx=257878, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=257877,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17183: Sun Dec  6 21:57:05 2026
  write: IOPS=4692, BW=18.3MiB/s (19.2MB/s)(183MiB/10001msec); 0 zone resets
    slat (nsec): min=1795, max=42567, avg=3280.95, stdev=1663.47
    clat (usec): min=149, max=1559, avg=209.33, stdev=37.70
     lat (usec): min=152, max=1571, avg=212.61, stdev=37.76
    clat percentiles (usec):
     |  1.00th=[  172],  5.00th=[  180], 10.00th=[  182], 20.00th=[  188],
     | 30.00th=[  194], 40.00th=[  198], 50.00th=[  202], 60.00th=[  208],
     | 70.00th=[  217], 80.00th=[  227], 90.00th=[  239], 95.00th=[  251],
     | 99.00th=[  338], 99.50th=[  437], 99.90th=[  603], 99.95th=[  693],
     | 99.99th=[ 1004]
   bw (  KiB/s): min=16561, max=19936, per=100.00%, avg=18776.50, stdev=982.40, samples=20
   iops        : min= 4140, max= 4984, avg=4694.00, stdev=245.60, samples=20
  lat (usec)   : 250=94.91%, 500=4.78%, 750=0.27%, 1000=0.02%
  lat (msec)   : 2=0.01%
  cpu          : usr=4.89%, sys=5.06%, ctx=46932, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,46925,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=101MiB/s (106MB/s), 101MiB/s-101MiB/s (106MB/s-106MB/s), io=1007MiB (1056MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=18.3MiB/s (19.2MB/s), 18.3MiB/s-18.3MiB/s (19.2MB/s-19.2MB/s), io=183MiB (192MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/331348, sectors=0/2650784, merge=0/0, ticks=0/67274, in_queue=67274, util=25.20%, aggrios=0/104801, aggsectors=0/1578172, aggrmerge=0/92470, aggrticks=0/3927, aggrin_queue=3927, aggrutil=22.77%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/209602, sectors=0/3156344, merge=0/184941, ticks=0/7855, in_queue=7854, util=22.77%
```
