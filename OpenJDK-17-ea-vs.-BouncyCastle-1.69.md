```
# CPU: AMD EPYC 7K62 48-Core Processor
# OS: CentOS Linux release 7.2 (Final)
#
# JMH version: 1.33
# VM version: JDK 17-ea, OpenJDK 64-Bit Server VM, 17-ea+10-723
# VM options: -server -Xms1024M -Xmx1024M
# Blackhole mode: full + dont-inline hint (default, use -Djmh.blackhole.autoDetect=true to auto-detect)
# Warmup: 5 iterations, 10 s each
# Measurement: 5 iterations, 10 s each
# Timeout: 10 min per iteration
# Threads: 1 thread, will synchronize iterations
# Benchmark mode: Throughput, ops/time

Benchmark              (provider)         (algorithm)   Mode  Cnt     Score     Error  Units
AesBenchmarks.decrypt    SunJCE     AES/CBC/NoPadding  thrpt   10  4945.068 ±  36.245  ops/s
AesBenchmarks.decrypt    SunJCE  AES/CBC/PKCS5Padding  thrpt   10  3288.993 ±   6.799  ops/s
AesBenchmarks.decrypt    SunJCE     AES/CTR/NoPadding  thrpt   10  3669.062 ±   8.769  ops/s
AesBenchmarks.decrypt    SunJCE     AES/ECB/NoPadding  thrpt   10  2106.711 ± 207.237  ops/s
AesBenchmarks.decrypt    SunJCE  AES/ECB/PKCS5Padding  thrpt   10  1675.592 ±   6.059  ops/s
AesBenchmarks.decrypt    SunJCE     AES/GCM/NoPadding  thrpt   10  2097.539 ±   6.509  ops/s
AesBenchmarks.decrypt        BC     AES/CBC/NoPadding  thrpt   10   135.209 ±   0.357  ops/s
AesBenchmarks.decrypt        BC  AES/CBC/PKCS5Padding  thrpt   10   133.502 ±   0.346  ops/s
AesBenchmarks.decrypt        BC     AES/CTR/NoPadding  thrpt   10   121.888 ±   0.133  ops/s
AesBenchmarks.decrypt        BC     AES/ECB/NoPadding  thrpt   10   159.524 ±   0.346  ops/s
AesBenchmarks.decrypt        BC  AES/ECB/PKCS5Padding  thrpt   10   157.262 ±   0.394  ops/s
AesBenchmarks.decrypt        BC     AES/GCM/NoPadding  thrpt   10    77.039 ±   9.260  ops/s
AesBenchmarks.encrypt    SunJCE     AES/CBC/NoPadding  thrpt   10  1081.170 ±   0.676  ops/s
AesBenchmarks.encrypt    SunJCE  AES/CBC/PKCS5Padding  thrpt   10   945.588 ±   1.777  ops/s
AesBenchmarks.encrypt    SunJCE     AES/CTR/NoPadding  thrpt   10  3656.661 ±   7.697  ops/s
AesBenchmarks.encrypt    SunJCE     AES/ECB/NoPadding  thrpt   10  2088.763 ± 179.104  ops/s
AesBenchmarks.encrypt    SunJCE  AES/ECB/PKCS5Padding  thrpt   10  1677.775 ±   5.297  ops/s
AesBenchmarks.encrypt    SunJCE     AES/GCM/NoPadding  thrpt   10  2028.363 ±   3.795  ops/s
AesBenchmarks.encrypt        BC     AES/CBC/NoPadding  thrpt   10   126.509 ±   0.242  ops/s
AesBenchmarks.encrypt        BC  AES/CBC/PKCS5Padding  thrpt   10   126.669 ±   0.498  ops/s
AesBenchmarks.encrypt        BC     AES/CTR/NoPadding  thrpt   10   122.059 ±   0.240  ops/s
AesBenchmarks.encrypt        BC     AES/ECB/NoPadding  thrpt   10   147.029 ±   0.320  ops/s
AesBenchmarks.encrypt        BC  AES/ECB/PKCS5Padding  thrpt   10   147.056 ±   0.236  ops/s
AesBenchmarks.encrypt        BC     AES/GCM/NoPadding  thrpt   10    87.950 ±   0.210  ops/s
DigestBenchmarks.digest     SUN                 SHA-1  thrpt   10  1641.550 ±   0.935  ops/s
DigestBenchmarks.digest      BC                 SHA-1  thrpt   10   225.557 ±   1.070  ops/s
DigestBenchmarks.digest     SUN               SHA-224  thrpt   10  1540.722 ±   0.483  ops/s
DigestBenchmarks.digest      BC               SHA-224  thrpt   10   147.484 ±   0.122  ops/s
DigestBenchmarks.digest     SUN               SHA-256  thrpt   10  1539.820 ±   0.450  ops/s
DigestBenchmarks.digest      BC               SHA-256  thrpt   10   158.315 ±   0.208  ops/s
DigestBenchmarks.digest     SUN               SHA-384  thrpt   10   587.829 ±   0.356  ops/s
DigestBenchmarks.digest      BC               SHA-384  thrpt   10   249.688 ±   0.181  ops/s
DigestBenchmarks.digest     SUN           SHA-512/224  thrpt   10   587.000 ±   0.990  ops/s
DigestBenchmarks.digest      BC           SHA-512/224  thrpt   10   249.684 ±   0.317  ops/s
DigestBenchmarks.digest     SUN           SHA-512/256  thrpt   10   586.348 ±   4.629  ops/s
DigestBenchmarks.digest      BC           SHA-512/256  thrpt   10   249.355 ±   1.263  ops/s
DigestBenchmarks.digest     SUN              SHA3-224  thrpt   10   198.973 ±   3.495  ops/s
DigestBenchmarks.digest      BC              SHA3-224  thrpt   10    76.385 ±   3.988  ops/s
DigestBenchmarks.digest     SUN              SHA3-256  thrpt   10   190.866 ±   0.499  ops/s
DigestBenchmarks.digest      BC              SHA3-256  thrpt   10    67.949 ±   1.027  ops/s
DigestBenchmarks.digest     SUN              SHA3-384  thrpt   10   146.831 ±   2.595  ops/s
DigestBenchmarks.digest      BC              SHA3-384  thrpt   10    53.032 ±   0.574  ops/s
DigestBenchmarks.digest     SUN              SHA3-512  thrpt   10   103.850 ±   0.074  ops/s
DigestBenchmarks.digest      BC              SHA3-512  thrpt   10    40.347 ±   0.694  ops/s
MacBenchmarks.mac        SunJCE              HmacSHA1  thrpt   10  1640.634 ±   0.403  ops/s
MacBenchmarks.mac            BC              HmacSHA1  thrpt   10   233.637 ±   1.064  ops/s
MacBenchmarks.mac        SunJCE            HmacSHA224  thrpt   10  1539.140 ±   0.319  ops/s
MacBenchmarks.mac            BC            HmacSHA224  thrpt   10   148.339 ±   0.134  ops/s
MacBenchmarks.mac        SunJCE            HmacSHA256  thrpt   10  1539.565 ±   1.585  ops/s
MacBenchmarks.mac            BC            HmacSHA256  thrpt   10   159.891 ±   0.114  ops/s
MacBenchmarks.mac        SunJCE            HmacSHA384  thrpt   10   587.292 ±   0.666  ops/s
MacBenchmarks.mac            BC            HmacSHA384  thrpt   10   249.132 ±   0.407  ops/s
MacBenchmarks.mac        SunJCE        HmacSHA512/224  thrpt   10   587.104 ±   0.522  ops/s
MacBenchmarks.mac            BC        HmacSHA512/224  thrpt   10   249.320 ±   0.489  ops/s
MacBenchmarks.mac        SunJCE        HmacSHA512/256  thrpt   10   586.748 ±   0.784  ops/s
MacBenchmarks.mac            BC        HmacSHA512/256  thrpt   10   249.549 ±   0.227  ops/s
MacBenchmarks.mac        SunJCE          HmacSHA3-224  thrpt   10   200.448 ±   0.201  ops/s
MacBenchmarks.mac            BC          HmacSHA3-224  thrpt   10    79.237 ±   0.287  ops/s
MacBenchmarks.mac        SunJCE          HmacSHA3-256  thrpt   10   190.901 ±   0.353  ops/s
MacBenchmarks.mac            BC          HmacSHA3-256  thrpt   10    75.176 ±   0.646  ops/s
MacBenchmarks.mac        SunJCE          HmacSHA3-384  thrpt   10   148.079 ±   0.353  ops/s
MacBenchmarks.mac            BC          HmacSHA3-384  thrpt   10    56.927 ±   0.363  ops/s
MacBenchmarks.mac        SunJCE          HmacSHA3-512  thrpt   10   103.694 ±   0.444  ops/s
MacBenchmarks.mac            BC          HmacSHA3-512  thrpt   10    40.578 ±   0.124  ops/s
```