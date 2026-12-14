[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-14 08:40:09

refs/heads/add/mds-writer-takeover

[6acb614](https://github.com/rawstor/librawstor/commit/6acb614d14acba07c5ec3c1d6bcf9ca17ac39bfb)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17009: Mon Dec 14 08:37:11 2026
  read: IOPS=16.6k, BW=64.7MiB/s (67.9MB/s)(648MiB/10001msec)
    slat (nsec): min=1713, max=33230, avg=2701.30, stdev=1071.69
    clat (usec): min=44, max=516, avg=57.00, stdev= 9.66
     lat (usec): min=46, max=519, avg=59.70, stdev=10.28
    clat percentiles (usec):
     |  1.00th=[   46],  5.00th=[   47], 10.00th=[   47], 20.00th=[   48],
     | 30.00th=[   49], 40.00th=[   51], 50.00th=[   56], 60.00th=[   61],
     | 70.00th=[   63], 80.00th=[   65], 90.00th=[   69], 95.00th=[   74],
     | 99.00th=[   86], 99.50th=[   89], 99.90th=[   98], 99.95th=[  104],
     | 99.99th=[  130]
   bw (  KiB/s): min=57408, max=78132, per=100.00%, avg=66333.60, stdev=6155.65, samples=20
   iops        : min=14352, max=19533, avg=16583.35, stdev=1538.94, samples=20
  lat (usec)   : 50=36.55%, 100=63.38%, 250=0.07%, 750=0.01%
  cpu          : usr=17.35%, sys=25.01%, ctx=165772, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=165763,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17012: Mon Dec 14 08:37:11 2026
  write: IOPS=1871, BW=7486KiB/s (7666kB/s)(73.1MiB/10001msec); 0 zone resets
    slat (nsec): min=3055, max=45519, avg=5700.54, stdev=1816.32
    clat (usec): min=244, max=233793, avg=527.40, stdev=3544.41
     lat (usec): min=249, max=233798, avg=533.10, stdev=3544.40
    clat percentiles (usec):
     |  1.00th=[   265],  5.00th=[   281], 10.00th=[   293], 20.00th=[   314],
     | 30.00th=[   330], 40.00th=[   338], 50.00th=[   351], 60.00th=[   363],
     | 70.00th=[   375], 80.00th=[   392], 90.00th=[   429], 95.00th=[   490],
     | 99.00th=[  2180], 99.50th=[  7439], 99.90th=[ 31851], 99.95th=[ 65274],
     | 99.99th=[233833]
   bw (  KiB/s): min=  624, max=10928, per=100.00%, avg=7489.65, stdev=2693.45, samples=20
   iops        : min=  156, max= 2732, avg=1872.35, stdev=673.35, samples=20
  lat (usec)   : 250=0.04%, 500=95.18%, 750=2.44%, 1000=0.61%
  lat (msec)   : 2=0.70%, 4=0.27%, 10=0.41%, 20=0.20%, 50=0.10%
  lat (msec)   : 100=0.04%, 250=0.02%
  cpu          : usr=3.43%, sys=3.32%, ctx=18719, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,18717,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=64.7MiB/s (67.9MB/s), 64.7MiB/s-64.7MiB/s (67.9MB/s-67.9MB/s), io=648MiB (679MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=7486KiB/s (7666kB/s), 7486KiB/s-7486KiB/s (7666kB/s-7666kB/s), io=73.1MiB (76.7MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/51802, sectors=16/1243216, merge=0/77959, ticks=2/22126, in_queue=22129, util=37.51%
```
