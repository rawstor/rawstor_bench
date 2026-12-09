[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-09 16:49:00

refs/heads/add/mds-membership-records

[fa4741a](https://github.com/rawstor/librawstor/commit/fa4741aca3e3204a1f4509de0dbaaf66b82beaaf)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16841: Wed Dec  9 16:48:26 2026
  read: IOPS=40.5k, BW=158MiB/s (166MB/s)(1581MiB/10001msec)
    slat (nsec): min=412, max=85955, avg=2202.40, stdev=848.68
    clat (usec): min=19, max=1382, avg=46.92, stdev=10.58
     lat (usec): min=20, max=1382, avg=49.13, stdev=10.55
    clat percentiles (usec):
     |  1.00th=[   23],  5.00th=[   30], 10.00th=[   39], 20.00th=[   42],
     | 30.00th=[   43], 40.00th=[   44], 50.00th=[   46], 60.00th=[   48],
     | 70.00th=[   49], 80.00th=[   53], 90.00th=[   60], 95.00th=[   65],
     | 99.00th=[   76], 99.50th=[   81], 99.90th=[   98], 99.95th=[  114],
     | 99.99th=[  178]
   bw (  KiB/s): min=147294, max=180928, per=100.00%, avg=161932.35, stdev=7718.93, samples=20
   iops        : min=36823, max=45232, avg=40482.95, stdev=1929.71, samples=20
  lat (usec)   : 20=0.01%, 50=73.21%, 100=26.70%, 250=0.08%, 500=0.01%
  lat (usec)   : 750=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=35.48%, sys=33.17%, ctx=193405, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=404613,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16844: Wed Dec  9 16:48:26 2026
  write: IOPS=3107, BW=12.1MiB/s (12.7MB/s)(121MiB/10001msec); 0 zone resets
    slat (nsec): min=876, max=45379, avg=5308.60, stdev=2829.39
    clat (usec): min=364, max=19132, avg=637.42, stdev=214.26
     lat (usec): min=369, max=19135, avg=642.73, stdev=214.07
    clat percentiles (usec):
     |  1.00th=[  424],  5.00th=[  461], 10.00th=[  486], 20.00th=[  519],
     | 30.00th=[  545], 40.00th=[  570], 50.00th=[  603], 60.00th=[  627],
     | 70.00th=[  668], 80.00th=[  725], 90.00th=[  857], 95.00th=[  955],
     | 99.00th=[ 1123], 99.50th=[ 1188], 99.90th=[ 1434], 99.95th=[ 1729],
     | 99.99th=[ 2900]
   bw (  KiB/s): min=12000, max=12888, per=100.00%, avg=12437.30, stdev=275.54, samples=20
   iops        : min= 3000, max= 3222, avg=3109.30, stdev=68.86, samples=20
  lat (usec)   : 500=14.03%, 750=68.28%, 1000=14.38%
  lat (msec)   : 2=3.27%, 4=0.04%, 20=0.01%
  cpu          : usr=5.53%, sys=4.50%, ctx=28787, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,31082,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=158MiB/s (166MB/s), 158MiB/s-158MiB/s (166MB/s-166MB/s), io=1581MiB (1657MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.1MiB/s (12.7MB/s), 12.1MiB/s-12.1MiB/s (12.7MB/s-12.7MB/s), io=121MiB (127MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/76178, sectors=16/1756472, merge=0/120788, ticks=1/22443, in_queue=22491, util=35.52%
```
