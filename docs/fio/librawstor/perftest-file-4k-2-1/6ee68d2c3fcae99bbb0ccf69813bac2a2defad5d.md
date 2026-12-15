[&lt; back](..)

# perftest-file-4k-2-1

2026-12-15 15:25:46

refs/heads/add/reconstruct-membership

[6ee68d2](https://github.com/rawstor/librawstor/commit/6ee68d2c3fcae99bbb0ccf69813bac2a2defad5d)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16898: Tue Dec 15 15:24:36 2026
  read: IOPS=420k, BW=1639MiB/s (1719MB/s)(16.0GiB/10001msec)
    slat (nsec): min=310, max=40040, avg=417.49, stdev=202.40
    clat (nsec): min=3215, max=94941, avg=4158.85, stdev=661.05
     lat (nsec): min=3636, max=95302, avg=4576.34, stdev=694.26
    clat percentiles (nsec):
     |  1.00th=[ 3696],  5.00th=[ 3824], 10.00th=[ 3888], 20.00th=[ 3952],
     | 30.00th=[ 4016], 40.00th=[ 4080], 50.00th=[ 4128], 60.00th=[ 4128],
     | 70.00th=[ 4192], 80.00th=[ 4256], 90.00th=[ 4320], 95.00th=[ 4448],
     | 99.00th=[ 5024], 99.50th=[ 6432], 99.90th=[13504], 99.95th=[15808],
     | 99.99th=[19840]
   bw (  MiB/s): min= 1633, max= 1645, per=100.00%, avg=1640.32, stdev= 3.82, samples=20
   iops        : min=418284, max=421284, avg=419921.30, stdev=977.42, samples=20
  lat (usec)   : 4=26.35%, 10=73.23%, 20=0.41%, 50=0.01%, 100=0.01%
  cpu          : usr=37.41%, sys=62.57%, ctx=69, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4196920,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16900: Tue Dec 15 15:24:36 2026
  write: IOPS=5208, BW=20.3MiB/s (21.3MB/s)(203MiB/10001msec); 0 zone resets
    slat (nsec): min=441, max=16405, avg=1421.93, stdev=717.37
    clat (usec): min=179, max=251109, avg=381.84, stdev=2331.33
     lat (usec): min=181, max=251110, avg=383.26, stdev=2331.34
    clat percentiles (usec):
     |  1.00th=[   202],  5.00th=[   215], 10.00th=[   223], 20.00th=[   251],
     | 30.00th=[   273], 40.00th=[   285], 50.00th=[   302], 60.00th=[   322],
     | 70.00th=[   351], 80.00th=[   396], 90.00th=[   482], 95.00th=[   562],
     | 99.00th=[   930], 99.50th=[  1156], 99.90th=[  5866], 99.95th=[ 15401],
     | 99.99th=[132645]
   bw (  KiB/s): min=10536, max=25128, per=100.00%, avg=20843.95, stdev=4336.71, samples=20
   iops        : min= 2634, max= 6282, avg=5210.85, stdev=1084.15, samples=20
  lat (usec)   : 250=19.94%, 500=71.39%, 750=6.81%, 1000=1.08%
  lat (msec)   : 2=0.55%, 4=0.10%, 10=0.06%, 20=0.05%, 50=0.01%
  lat (msec)   : 100=0.02%, 250=0.01%, 500=0.01%
  cpu          : usr=2.53%, sys=3.75%, ctx=54449, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,52089,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1639MiB/s (1719MB/s), 1639MiB/s-1639MiB/s (1719MB/s-1719MB/s), io=16.0GiB (17.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=20.3MiB/s (21.3MB/s), 20.3MiB/s-20.3MiB/s (21.3MB/s-21.3MB/s), io=203MiB (213MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/119737, sectors=8/2580976, merge=0/176480, ticks=5/25660, in_queue=25665, util=40.41%
```
