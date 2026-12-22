[&lt; back](..)

# perftest-file-4k-1-1

2026-12-22 16:28:26

refs/heads/main

[5cac128](https://github.com/rawstor/librawstor/commit/5cac128e114af036a8c42acbcac66ef94dac6aa0)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16705: Tue Dec 22 16:25:10 2026
  read: IOPS=434k, BW=1695MiB/s (1778MB/s)(16.6GiB/10001msec)
    slat (nsec): min=310, max=195206, avg=380.42, stdev=537.37
    clat (nsec): min=1382, max=302528, avg=1768.69, stdev=1384.42
     lat (nsec): min=1742, max=302898, avg=2149.12, stdev=1494.66
    clat percentiles (nsec):
     |  1.00th=[ 1544],  5.00th=[ 1576], 10.00th=[ 1592], 20.00th=[ 1624],
     | 30.00th=[ 1656], 40.00th=[ 1672], 50.00th=[ 1704], 60.00th=[ 1736],
     | 70.00th=[ 1768], 80.00th=[ 1816], 90.00th=[ 1880], 95.00th=[ 1960],
     | 99.00th=[ 2224], 99.50th=[ 2480], 99.90th=[10432], 99.95th=[20096],
     | 99.99th=[64768]
   bw (  MiB/s): min= 1441, max= 1761, per=100.00%, avg=1696.40, stdev=76.09, samples=20
   iops        : min=369086, max=450875, avg=434277.75, stdev=19479.69, samples=20
  lat (usec)   : 2=96.29%, 4=3.41%, 10=0.20%, 20=0.05%, 50=0.03%
  lat (usec)   : 100=0.01%, 250=0.01%, 500=0.01%
  cpu          : usr=37.95%, sys=62.03%, ctx=63, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4340565,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16710: Tue Dec 22 16:25:10 2026
  write: IOPS=3212, BW=12.5MiB/s (13.2MB/s)(126MiB/10001msec); 0 zone resets
    slat (nsec): min=360, max=53461, avg=620.31, stdev=544.53
    clat (usec): min=210, max=14943, avg=310.37, stdev=131.77
     lat (usec): min=211, max=14943, avg=310.99, stdev=131.81
    clat percentiles (usec):
     |  1.00th=[  231],  5.00th=[  243], 10.00th=[  251], 20.00th=[  265],
     | 30.00th=[  277], 40.00th=[  289], 50.00th=[  297], 60.00th=[  306],
     | 70.00th=[  314], 80.00th=[  326], 90.00th=[  347], 95.00th=[  383],
     | 99.00th=[  742], 99.50th=[ 1020], 99.90th=[ 1565], 99.95th=[ 1778],
     | 99.99th=[ 2606]
   bw (  KiB/s): min=11688, max=13792, per=100.00%, avg=12858.05, stdev=551.72, samples=20
   iops        : min= 2922, max= 3448, avg=3214.40, stdev=137.84, samples=20
  lat (usec)   : 250=9.20%, 500=88.60%, 750=1.22%, 1000=0.46%
  lat (msec)   : 2=0.50%, 4=0.02%, 10=0.01%, 20=0.01%
  cpu          : usr=0.60%, sys=1.86%, ctx=32134, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,32131,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1695MiB/s (1778MB/s), 1695MiB/s-1695MiB/s (1778MB/s-1778MB/s), io=16.6GiB (17.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.5MiB/s (13.2MB/s), 12.5MiB/s-12.5MiB/s (13.2MB/s-13.2MB/s), io=126MiB (132MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/82722, sectors=8/1891808, merge=0/124380, ticks=2/24486, in_queue=24488, util=40.21%
```
