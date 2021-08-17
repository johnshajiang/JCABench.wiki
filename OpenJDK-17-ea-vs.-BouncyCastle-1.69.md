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

# AES - Encryption
Benchmark              (provider)      (transformation)   Mode  Cnt     Score     Error  Units
AesBenchmarks.encrypt         JDK     AES/CBC/NoPadding  thrpt   10  1068.228 ±   2.654  ops/s
AesBenchmarks.encrypt         JDK  AES/CBC/PKCS5Padding  thrpt   10   931.091 ±   6.027  ops/s
AesBenchmarks.encrypt         JDK     AES/CTR/NoPadding  thrpt   10  3584.561 ±   9.003  ops/s
AesBenchmarks.encrypt         JDK     AES/ECB/NoPadding  thrpt   10  2026.439 ± 188.979  ops/s
AesBenchmarks.encrypt         JDK  AES/ECB/PKCS5Padding  thrpt   10  1635.712 ±  18.736  ops/s
AesBenchmarks.encrypt         JDK     AES/GCM/NoPadding  thrpt   10  1992.905 ±   4.380  ops/s
AesBenchmarks.encrypt          BC     AES/CBC/NoPadding  thrpt   10   113.100 ±  18.360  ops/s
AesBenchmarks.encrypt          BC  AES/CBC/PKCS5Padding  thrpt   10   121.079 ±   6.224  ops/s
AesBenchmarks.encrypt          BC     AES/CTR/NoPadding  thrpt   10   120.497 ±   0.621  ops/s
AesBenchmarks.encrypt          BC     AES/ECB/NoPadding  thrpt   10   144.503 ±   1.050  ops/s
AesBenchmarks.encrypt          BC  AES/ECB/PKCS5Padding  thrpt   10   144.557 ±   0.477  ops/s
AesBenchmarks.encrypt          BC     AES/GCM/NoPadding  thrpt   10    86.394 ±   0.746  ops/s

# AES - Decryption
Benchmark              (provider)      (transformation)   Mode  Cnt     Score     Error  Units
AesBenchmarks.decrypt         JDK     AES/CBC/NoPadding  thrpt   10  4733.504 ±  27.353  ops/s
AesBenchmarks.decrypt         JDK  AES/CBC/PKCS5Padding  thrpt   10  3153.042 ±  19.805  ops/s
AesBenchmarks.decrypt         JDK     AES/CTR/NoPadding  thrpt   10  3574.053 ±  15.568  ops/s
AesBenchmarks.decrypt         JDK     AES/ECB/NoPadding  thrpt   10  2022.050 ± 209.012  ops/s
AesBenchmarks.decrypt         JDK  AES/ECB/PKCS5Padding  thrpt   10  1621.921 ±  37.780  ops/s
AesBenchmarks.decrypt         JDK     AES/GCM/NoPadding  thrpt   10  2049.644 ±  16.618  ops/s
AesBenchmarks.decrypt          BC     AES/CBC/NoPadding  thrpt   10   133.228 ±   0.407  ops/s
AesBenchmarks.decrypt          BC  AES/CBC/PKCS5Padding  thrpt   10   130.861 ±   1.478  ops/s
AesBenchmarks.decrypt          BC     AES/CTR/NoPadding  thrpt   10   119.916 ±   0.649  ops/s
AesBenchmarks.decrypt          BC     AES/ECB/NoPadding  thrpt   10   156.945 ±   0.469  ops/s
AesBenchmarks.decrypt          BC  AES/ECB/PKCS5Padding  thrpt   10   154.404 ±   0.776  ops/s
AesBenchmarks.decrypt          BC     AES/GCM/NoPadding  thrpt   10    74.644 ±  10.531  ops/s

# ChaCha20 - Encryption
Benchmark                         (algorithm)  (provider)   Mode  Cnt    Score   Error  Units
ChaCha20Benchmarks.encrypt           ChaCha20         JDK  thrpt   10  353.598 ± 0.739  ops/s
ChaCha20Benchmarks.encrypt           ChaCha20          BC  thrpt   10  154.990 ± 1.535  ops/s
ChaCha20Benchmarks.encrypt  ChaCha20-Poly1305         JDK  thrpt   10  216.369 ± 1.320  ops/s
ChaCha20Benchmarks.encrypt  ChaCha20-Poly1305          BC  thrpt   10  115.908 ± 0.771  ops/s

# ChaCha20 - Decryption
Benchmark                         (algorithm)  (provider)   Mode  Cnt    Score   Error  Units
ChaCha20Benchmarks.decrypt           ChaCha20         JDK  thrpt   10  352.760 ± 1.419  ops/s
ChaCha20Benchmarks.decrypt           ChaCha20          BC  thrpt   10  151.825 ± 0.196  ops/s
ChaCha20Benchmarks.decrypt  ChaCha20-Poly1305         JDK  thrpt   10  214.975 ± 0.653  ops/s
ChaCha20Benchmarks.decrypt  ChaCha20-Poly1305          BC  thrpt   10   97.491 ± 1.243  ops/s

# Key Pair Generation
Benchmark                        (algorithm)  (provider)   Mode  Cnt      Score     Error  Units
KeyPairGenBenchmarks.keyPairGen           DH         JDK  thrpt   10    466.065 ±   1.343  ops/s
KeyPairGenBenchmarks.keyPairGen           DH          BC  thrpt   10    955.053 ±   2.511  ops/s
KeyPairGenBenchmarks.keyPairGen           EC         JDK  thrpt   10   1482.415 ±   1.623  ops/s
KeyPairGenBenchmarks.keyPairGen           EC          BC  thrpt   10   6499.713 ±  47.077  ops/s
KeyPairGenBenchmarks.keyPairGen        EdDSA         JDK  thrpt   10   2287.258 ±  21.183  ops/s
KeyPairGenBenchmarks.keyPairGen        EdDSA          BC  thrpt   10  14721.341 ± 105.854  ops/s
KeyPairGenBenchmarks.keyPairGen          RSA         JDK  thrpt   10      7.890 ±   0.511  ops/s
KeyPairGenBenchmarks.keyPairGen          RSA          BC  thrpt   10      4.578 ±   0.498  ops/s
KeyPairGenBenchmarks.keyPairGen   RSASSA-PSS         JDK  thrpt   10      7.747 ±   0.667  ops/s
KeyPairGenBenchmarks.keyPairGen   RSASSA-PSS          BC  thrpt   10      4.663 ±   0.819  ops/s

# Key Exchange
Benchmark              (algorithm)  (product)   Mode  Cnt     Score     Error  Units
KeyExBenchmarks.keyEx           DH        JDK  thrpt   10   511.325 ±   7.802  ops/s
KeyExBenchmarks.keyEx           DH         BC  thrpt   10   504.251 ±   2.117  ops/s
KeyExBenchmarks.keyEx         ECDH        JDK  thrpt   10   784.503 ±   4.863  ops/s
KeyExBenchmarks.keyEx         ECDH         BC  thrpt   10  4175.378 ±  43.304  ops/s
KeyExBenchmarks.keyEx          XDH        JDK  thrpt   10  5044.892 ±  25.212  ops/s
KeyExBenchmarks.keyEx          XDH         BC  thrpt   10  9365.432 ± 220.854  ops/s

# Message Authentication Code
Benchmark             (algorithm)  (provider)   Mode  Cnt     Score   Error  Units
MacBenchmarks.mac        HmacSHA1         JDK  thrpt   10  1615.185 ± 2.090  ops/s
MacBenchmarks.mac        HmacSHA1          BC  thrpt   10   230.305 ± 0.294  ops/s
MacBenchmarks.mac      HmacSHA224         JDK  thrpt   10  1513.436 ± 1.932  ops/s
MacBenchmarks.mac      HmacSHA224          BC  thrpt   10   145.683 ± 0.766  ops/s
MacBenchmarks.mac      HmacSHA256         JDK  thrpt   10  1513.473 ± 1.290  ops/s
MacBenchmarks.mac      HmacSHA256          BC  thrpt   10   156.992 ± 0.389  ops/s
MacBenchmarks.mac      HmacSHA384         JDK  thrpt   10   574.985 ± 3.073  ops/s
MacBenchmarks.mac      HmacSHA384          BC  thrpt   10   245.188 ± 0.373  ops/s
MacBenchmarks.mac  HmacSHA512/224         JDK  thrpt   10   576.595 ± 0.731  ops/s
MacBenchmarks.mac  HmacSHA512/224          BC  thrpt   10   245.258 ± 0.569  ops/s
MacBenchmarks.mac  HmacSHA512/256         JDK  thrpt   10   575.385 ± 1.370  ops/s
MacBenchmarks.mac  HmacSHA512/256          BC  thrpt   10   245.050 ± 0.394  ops/s
MacBenchmarks.mac    HmacSHA3-224         JDK  thrpt   10   196.143 ± 1.036  ops/s
MacBenchmarks.mac    HmacSHA3-224          BC  thrpt   10    77.278 ± 0.564  ops/s
MacBenchmarks.mac    HmacSHA3-256         JDK  thrpt   10   186.087 ± 2.454  ops/s
MacBenchmarks.mac    HmacSHA3-256          BC  thrpt   10    73.621 ± 0.614  ops/s
MacBenchmarks.mac    HmacSHA3-384         JDK  thrpt   10   145.427 ± 0.323  ops/s
MacBenchmarks.mac    HmacSHA3-384          BC  thrpt   10    55.822 ± 1.151  ops/s
MacBenchmarks.mac    HmacSHA3-512         JDK  thrpt   10   101.488 ± 0.269  ops/s
MacBenchmarks.mac    HmacSHA3-512          BC  thrpt   10    39.223 ± 0.601  ops/s

# Message Digest
Benchmark                (algorithm)  (provider)   Mode  Cnt     Score    Error  Units
DigestBenchmarks.digest        SHA-1         JDK  thrpt   10  1617.138 ± 1.506  ops/s
DigestBenchmarks.digest        SHA-1          BC  thrpt   10   222.476 ± 0.489  ops/s
DigestBenchmarks.digest      SHA-224         JDK  thrpt   10  1516.658 ± 1.218  ops/s
DigestBenchmarks.digest      SHA-224          BC  thrpt   10   145.266 ± 0.224  ops/s
DigestBenchmarks.digest      SHA-256         JDK  thrpt   10  1516.110 ± 1.962  ops/s
DigestBenchmarks.digest      SHA-256          BC  thrpt   10   155.760 ± 0.329  ops/s
DigestBenchmarks.digest      SHA-384         JDK  thrpt   10   577.014 ± 1.360  ops/s
DigestBenchmarks.digest      SHA-384          BC  thrpt   10   245.863 ± 0.542  ops/s
DigestBenchmarks.digest  SHA-512/224         JDK  thrpt   10   576.566 ± 1.580  ops/s
DigestBenchmarks.digest  SHA-512/224          BC  thrpt   10   246.494 ± 1.636  ops/s
DigestBenchmarks.digest  SHA-512/256         JDK  thrpt   10   580.750 ± 1.092  ops/s
DigestBenchmarks.digest  SHA-512/256          BC  thrpt   10   246.460 ± 0.631  ops/s
DigestBenchmarks.digest     SHA3-224         JDK  thrpt   10   195.981 ± 3.463  ops/s
DigestBenchmarks.digest     SHA3-224          BC  thrpt   10    77.583 ± 1.946  ops/s
DigestBenchmarks.digest     SHA3-256         JDK  thrpt   10   184.413 ± 4.490  ops/s
DigestBenchmarks.digest     SHA3-256          BC  thrpt   10    69.798 ± 4.061  ops/s
DigestBenchmarks.digest     SHA3-384         JDK  thrpt   10   146.154 ± 1.085  ops/s
DigestBenchmarks.digest     SHA3-384          BC  thrpt   10    53.284 ± 5.732  ops/s
DigestBenchmarks.digest     SHA3-512         JDK  thrpt   10   100.418 ± 0.405  ops/s
DigestBenchmarks.digest     SHA3-512          BC  thrpt   10    36.706 ± 0.291  ops/s

# Signature - Sign
Benchmark                         (algorithm)  (product)   Mode  Cnt     Score    Error  Units
SignatureBenchmarks.sign        SHA1withECDSA        JDK  thrpt   10   735.668 ±  1.168  ops/s
SignatureBenchmarks.sign        SHA1withECDSA         BC  thrpt   10   220.784 ±  0.377  ops/s
SignatureBenchmarks.sign      SHA256withECDSA        JDK  thrpt   10   713.406 ±  1.335  ops/s
SignatureBenchmarks.sign      SHA256withECDSA         BC  thrpt   10   153.114 ±  0.423  ops/s
SignatureBenchmarks.sign    SHA3-256withECDSA        JDK  thrpt   10   165.143 ±  0.336  ops/s
SignatureBenchmarks.sign    SHA3-256withECDSA         BC  thrpt   10    69.716 ±  4.368  ops/s
SignatureBenchmarks.sign                EdDSA        JDK  thrpt   10   220.720 ±  0.684  ops/s
SignatureBenchmarks.sign                EdDSA         BC  thrpt   10   119.443 ±  0.277  ops/s
SignatureBenchmarks.sign          SHA1withRSA        JDK  thrpt   10   550.177 ±  0.759  ops/s
SignatureBenchmarks.sign          SHA1withRSA         BC  thrpt   10   166.852 ±  3.269  ops/s
SignatureBenchmarks.sign        SHA256withRSA        JDK  thrpt   10   538.088 ±  1.131  ops/s
SignatureBenchmarks.sign        SHA256withRSA         BC  thrpt   10   124.850 ±  0.373  ops/s
SignatureBenchmarks.sign      SHA3-256withRSA        JDK  thrpt   10   152.817 ±  0.620  ops/s
SignatureBenchmarks.sign      SHA3-256withRSA         BC  thrpt   10    63.247 ±  2.852  ops/s
SignatureBenchmarks.sign           RSASSA-PSS        JDK  thrpt   10   533.372 ±  1.937  ops/s
SignatureBenchmarks.sign           RSASSA-PSS         BC  thrpt   10   123.562 ±  0.659  ops/s

# Signature - Verify
SignatureBenchmarks.verify      SHA1withECDSA        JDK  thrpt   10   507.718 ±  2.644  ops/s
SignatureBenchmarks.verify      SHA1withECDSA         BC  thrpt   10   224.511 ±  1.102  ops/s
SignatureBenchmarks.verify    SHA256withECDSA        JDK  thrpt   10   485.031 ± 20.149  ops/s
SignatureBenchmarks.verify    SHA256withECDSA         BC  thrpt   10   153.370 ±  1.886  ops/s
SignatureBenchmarks.verify  SHA3-256withECDSA        JDK  thrpt   10   147.228 ±  2.923  ops/s
SignatureBenchmarks.verify  SHA3-256withECDSA         BC  thrpt   10    68.016 ±  0.590  ops/s
SignatureBenchmarks.verify              EdDSA        JDK  thrpt   10   365.973 ±  0.551  ops/s
SignatureBenchmarks.verify              EdDSA         BC  thrpt   10   226.331 ±  0.481  ops/s
SignatureBenchmarks.verify        SHA1withRSA        JDK  thrpt   10  1502.019 ±  1.731  ops/s
SignatureBenchmarks.verify        SHA1withRSA         BC  thrpt   10   227.895 ±  0.498  ops/s
SignatureBenchmarks.verify      SHA256withRSA        JDK  thrpt   10  1413.733 ±  2.100  ops/s
SignatureBenchmarks.verify      SHA256withRSA         BC  thrpt   10   155.510 ±  0.460  ops/s
SignatureBenchmarks.verify    SHA3-256withRSA        JDK  thrpt   10   185.593 ±  0.326  ops/s
SignatureBenchmarks.verify    SHA3-256withRSA         BC  thrpt   10    68.083 ±  0.463  ops/s
SignatureBenchmarks.verify         RSASSA-PSS        JDK  thrpt   10  1419.310 ±  1.390  ops/s
SignatureBenchmarks.verify         RSASSA-PSS         BC  thrpt   10   154.962 ±  0.375  ops/s
```