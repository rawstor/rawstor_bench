[&lt; back](..)

# perftest-ost-4k-1-1

2026-11-28 15:17:39

refs/heads/ref/mds-database

[c42dca2](https://github.com/rawstor/librawstor/commit/c42dca22311ccdacf33ffbb8cdd12f5e770efb61)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16758: Sat Nov 28 15:16:46 2026
  read: IOPS=21.3k, BW=83.2MiB/s (87.3MB/s)(832MiB/10001msec)
    slat (nsec): min=1502, max=44798, avg=2185.53, stdev=888.81
    clat (usec): min=31, max=1999, avg=44.23, stdev= 9.76
     lat (usec): min=33, max=2002, avg=46.41, stdev=10.24
    clat percentiles (usec):
     |  1.00th=[   37],  5.00th=[   37], 10.00th=[   37], 20.00th=[   38],
     | 30.00th=[   38], 40.00th=[   39], 50.00th=[   41], 60.00th=[   46],
     | 70.00th=[   50], 80.00th=[   52], 90.00th=[   55], 95.00th=[   59],
     | 99.00th=[   72], 99.50th=[   75], 99.90th=[   84], 99.95th=[   89],
     | 99.99th=[  104]
   bw (  KiB/s): min=71799, max=99936, per=100.00%, avg=85283.55, stdev=6567.71, samples=20
   iops        : min=17949, max=24984, avg=21320.80, stdev=1642.03, samples=20
  lat (usec)   : 50=74.13%, 100=25.86%, 250=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=18.04%, sys=30.78%, ctx=213122, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=213117,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16760: Sat Nov 28 15:16:46 2026
  write: IOPS=2643, BW=10.3MiB/s (10.8MB/s)(103MiB/10001msec); 0 zone resets
    slat (nsec): min=3185, max=25548, avg=5953.90, stdev=1488.84
    clat (usec): min=242, max=26990, avg=371.08, stdev=489.18
     lat (usec): min=248, max=26996, avg=377.04, stdev=489.22
    clat percentiles (usec):
     |  1.00th=[  262],  5.00th=[  273], 10.00th=[  281], 20.00th=[  297],
     | 30.00th=[  314], 40.00th=[  326], 50.00th=[  334], 60.00th=[  343],
     | 70.00th=[  351], 80.00th=[  363], 90.00th=[  388], 95.00th=[  429],
     | 99.00th=[ 1074], 99.50th=[ 1991], 99.90th=[ 8160], 99.95th=[11600],
     | 99.99th=[15401]
   bw (  KiB/s): min= 9304, max=11480, per=100.00%, avg=10578.45, stdev=701.79, samples=20
   iops        : min= 2326, max= 2870, avg=2644.55, stdev=175.47, samples=20
  lat (usec)   : 250=0.05%, 500=97.22%, 750=1.23%, 1000=0.39%
  lat (msec)   : 2=0.60%, 4=0.20%, 10=0.22%, 20=0.07%, 50=0.01%
  cpu          : usr=4.38%, sys=5.09%, ctx=26439, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,26437,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=83.2MiB/s (87.3MB/s), 83.2MiB/s-83.2MiB/s (87.3MB/s-87.3MB/s), io=832MiB (873MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.3MiB/s (10.8MB/s), 10.3MiB/s-10.3MiB/s (10.8MB/s-10.8MB/s), io=103MiB (108MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/67142, sectors=8/1541184, merge=0/101098, ticks=1/18403, in_queue=18405, util=33.06%
```
