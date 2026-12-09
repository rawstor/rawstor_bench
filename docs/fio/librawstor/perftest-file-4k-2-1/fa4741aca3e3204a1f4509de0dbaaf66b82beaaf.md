[&lt; back](..)

# perftest-file-4k-2-1

2026-12-09 16:48:59

refs/heads/add/mds-membership-records

[fa4741a](https://github.com/rawstor/librawstor/commit/fa4741aca3e3204a1f4509de0dbaaf66b82beaaf)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17170: Wed Dec  9 16:48:24 2026
  read: IOPS=420k, BW=1642MiB/s (1722MB/s)(16.0GiB/10001msec)
    slat (nsec): min=280, max=43802, avg=343.00, stdev=217.31
    clat (nsec): min=3346, max=124092, avg=4187.48, stdev=838.54
     lat (nsec): min=3687, max=124422, avg=4530.48, stdev=883.15
    clat percentiles (nsec):
     |  1.00th=[ 3760],  5.00th=[ 3856], 10.00th=[ 3888], 20.00th=[ 3952],
     | 30.00th=[ 3984], 40.00th=[ 4048], 50.00th=[ 4080], 60.00th=[ 4128],
     | 70.00th=[ 4192], 80.00th=[ 4256], 90.00th=[ 4384], 95.00th=[ 4512],
     | 99.00th=[ 6432], 99.50th=[ 8096], 99.90th=[14784], 99.95th=[19328],
     | 99.99th=[24448]
   bw (  MiB/s): min= 1549, max= 1672, per=100.00%, avg=1643.03, stdev=29.91, samples=20
   iops        : min=396648, max=428176, avg=420615.80, stdev=7658.08, samples=20
  lat (usec)   : 4=31.14%, 10=68.41%, 20=0.41%, 50=0.04%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=38.55%, sys=61.43%, ctx=178, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4204056,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17176: Wed Dec  9 16:48:24 2026
  write: IOPS=4660, BW=18.2MiB/s (19.1MB/s)(182MiB/10001msec); 0 zone resets
    slat (nsec): min=511, max=35035, avg=2486.05, stdev=1311.10
    clat (usec): min=233, max=12651, avg=425.19, stdev=310.72
     lat (usec): min=235, max=12655, avg=427.68, stdev=310.67
    clat percentiles (usec):
     |  1.00th=[  265],  5.00th=[  281], 10.00th=[  293], 20.00th=[  318],
     | 30.00th=[  334], 40.00th=[  355], 50.00th=[  375], 60.00th=[  396],
     | 70.00th=[  429], 80.00th=[  486], 90.00th=[  586], 95.00th=[  660],
     | 99.00th=[  922], 99.50th=[ 1614], 99.90th=[ 4948], 99.95th=[ 7308],
     | 99.99th=[ 9503]
   bw (  KiB/s): min=17088, max=19735, per=100.00%, avg=18650.85, stdev=642.63, samples=20
   iops        : min= 4272, max= 4933, avg=4662.60, stdev=160.63, samples=20
  lat (usec)   : 250=0.15%, 500=81.53%, 750=15.96%, 1000=1.56%
  lat (msec)   : 2=0.34%, 4=0.33%, 10=0.12%, 20=0.01%
  cpu          : usr=3.86%, sys=4.71%, ctx=49022, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,46607,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1642MiB/s (1722MB/s), 1642MiB/s-1642MiB/s (1722MB/s-1722MB/s), io=16.0GiB (17.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=18.2MiB/s (19.1MB/s), 18.2MiB/s-18.2MiB/s (19.1MB/s-19.1MB/s), io=182MiB (191MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/112175, sectors=8/2543128, merge=0/182824, ticks=1/14905, in_queue=14905, util=34.36%
```
