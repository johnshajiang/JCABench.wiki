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

# AES Encryption
Benchmark              (provider)      (transformation)   Mode  Cnt     Score     Error  Units
AesBenchmarks.encrypt      SunJCE     AES/CBC/NoPadding  thrpt   10  1078.157 ±   2.560  ops/s
AesBenchmarks.encrypt      SunJCE  AES/CBC/PKCS5Padding  thrpt   10   942.953 ±   0.861  ops/s
AesBenchmarks.encrypt      SunJCE     AES/CTR/NoPadding  thrpt   10  3643.799 ±  17.162  ops/s
AesBenchmarks.encrypt      SunJCE     AES/ECB/NoPadding  thrpt   10  2061.362 ± 189.129  ops/s
AesBenchmarks.encrypt      SunJCE  AES/ECB/PKCS5Padding  thrpt   10  1651.741 ±  26.210  ops/s
AesBenchmarks.encrypt      SunJCE     AES/GCM/NoPadding  thrpt   10  2024.267 ±   4.121  ops/s
AesBenchmarks.encrypt          BC     AES/CBC/NoPadding  thrpt   10   126.405 ±   0.202  ops/s
AesBenchmarks.encrypt          BC  AES/CBC/PKCS5Padding  thrpt   10   126.810 ±   0.225  ops/s
AesBenchmarks.encrypt          BC     AES/CTR/NoPadding  thrpt   10   122.065 ±   0.426  ops/s
AesBenchmarks.encrypt          BC     AES/ECB/NoPadding  thrpt   10   146.514 ±   1.134  ops/s
AesBenchmarks.encrypt          BC  AES/ECB/PKCS5Padding  thrpt   10   146.879 ±   0.391  ops/s
AesBenchmarks.encrypt          BC     AES/GCM/NoPadding  thrpt   10    88.161 ±   0.239  ops/s

# AES Decryption
Benchmark              (provider)      (transformation)   Mode  Cnt     Score     Error  Units
AesBenchmarks.decrypt      SunJCE     AES/CBC/NoPadding  thrpt   10  4890.997 ±  25.511  ops/s
AesBenchmarks.decrypt      SunJCE  AES/CBC/PKCS5Padding  thrpt   10  3280.387 ±   9.410  ops/s
AesBenchmarks.decrypt      SunJCE     AES/CTR/NoPadding  thrpt   10  3645.572 ±   9.471  ops/s
AesBenchmarks.decrypt      SunJCE     AES/ECB/NoPadding  thrpt   10  2075.918 ± 213.507  ops/s
AesBenchmarks.decrypt      SunJCE  AES/ECB/PKCS5Padding  thrpt   10  1614.964 ±  35.569  ops/s
AesBenchmarks.decrypt      SunJCE     AES/GCM/NoPadding  thrpt   10  2083.330 ±   7.184  ops/s
AesBenchmarks.decrypt          BC     AES/CBC/NoPadding  thrpt   10   135.384 ±   0.259  ops/s
AesBenchmarks.decrypt          BC  AES/CBC/PKCS5Padding  thrpt   10   133.024 ±   0.550  ops/s
AesBenchmarks.decrypt          BC     AES/CTR/NoPadding  thrpt   10   121.898 ±   0.192  ops/s
AesBenchmarks.decrypt          BC     AES/ECB/NoPadding  thrpt   10   159.483 ±   0.295  ops/s
AesBenchmarks.decrypt          BC  AES/ECB/PKCS5Padding  thrpt   10   157.296 ±   0.491  ops/s
AesBenchmarks.decrypt          BC     AES/GCM/NoPadding  thrpt   10    66.974 ±   2.362  ops/s

# ChaCha20 Encryption
Benchmark                         (algorithm)  (provider)   Mode  Cnt    Score   Error  Units
ChaCha20Benchmarks.encrypt           ChaCha20      SunJCE  thrpt   10  364.264 ± 8.864  ops/s
ChaCha20Benchmarks.encrypt           ChaCha20          BC  thrpt   10  156.046 ± 0.434  ops/s
ChaCha20Benchmarks.encrypt  ChaCha20-Poly1305      SunJCE  thrpt   10  219.863 ± 0.309  ops/s
ChaCha20Benchmarks.encrypt  ChaCha20-Poly1305          BC  thrpt   10  117.792 ± 0.713  ops/s

# ChaCha20 Decryption
Benchmark                         (algorithm)  (provider)   Mode  Cnt    Score   Error  Units
ChaCha20Benchmarks.decrypt           ChaCha20      SunJCE  thrpt   10  357.844 ± 0.838  ops/s
ChaCha20Benchmarks.decrypt           ChaCha20          BC  thrpt   10  153.877 ± 0.254  ops/s
ChaCha20Benchmarks.decrypt  ChaCha20-Poly1305      SunJCE  thrpt   10  220.484 ± 3.285  ops/s
ChaCha20Benchmarks.decrypt  ChaCha20-Poly1305          BC  thrpt   10  101.940 ± 0.517  ops/s

# Message Digest
Benchmark                (algorithm)  (provider)   Mode  Cnt     Score    Error  Units
DigestBenchmarks.digest        SHA-1         SUN  thrpt   10  1643.938 ±  0.361  ops/s
DigestBenchmarks.digest        SHA-1          BC  thrpt   10   226.004 ±  0.331  ops/s
DigestBenchmarks.digest      SHA-224         SUN  thrpt   10  1541.202 ±  1.078  ops/s
DigestBenchmarks.digest      SHA-224          BC  thrpt   10   147.569 ±  0.058  ops/s
DigestBenchmarks.digest      SHA-256         SUN  thrpt   10  1541.739 ±  0.931  ops/s
DigestBenchmarks.digest      SHA-256          BC  thrpt   10   158.592 ±  0.191  ops/s
DigestBenchmarks.digest      SHA-384         SUN  thrpt   10   587.543 ±  0.681  ops/s
DigestBenchmarks.digest      SHA-384          BC  thrpt   10   248.183 ±  3.542  ops/s
DigestBenchmarks.digest  SHA-512/224         SUN  thrpt   10   587.107 ±  0.693  ops/s
DigestBenchmarks.digest  SHA-512/224          BC  thrpt   10   249.732 ±  0.252  ops/s
DigestBenchmarks.digest  SHA-512/256         SUN  thrpt   10   580.825 ± 13.026  ops/s
DigestBenchmarks.digest  SHA-512/256          BC  thrpt   10   249.766 ±  0.214  ops/s
DigestBenchmarks.digest     SHA3-224         SUN  thrpt   10   200.677 ±  0.457  ops/s
DigestBenchmarks.digest     SHA3-224          BC  thrpt   10    75.401 ±  4.765  ops/s
DigestBenchmarks.digest     SHA3-256         SUN  thrpt   10   190.731 ±  0.529  ops/s
DigestBenchmarks.digest     SHA3-256          BC  thrpt   10    71.990 ±  4.330  ops/s
DigestBenchmarks.digest     SHA3-384         SUN  thrpt   10   147.952 ±  0.330  ops/s
DigestBenchmarks.digest     SHA3-384          BC  thrpt   10    52.857 ±  0.976  ops/s
DigestBenchmarks.digest     SHA3-512         SUN  thrpt   10   103.757 ±  0.265  ops/s
DigestBenchmarks.digest     SHA3-512          BC  thrpt   10    36.807 ±  0.392  ops/s

# Message Authentication Code
Benchmark             (algorithm)  (provider)   Mode  Cnt     Score   Error  Units
MacBenchmarks.mac        HmacSHA1      SunJCE  thrpt   10  1642.145 ± 0.360  ops/s
MacBenchmarks.mac        HmacSHA1          BC  thrpt   10   234.092 ± 0.216  ops/s
MacBenchmarks.mac      HmacSHA224      SunJCE  thrpt   10  1539.230 ± 0.474  ops/s
MacBenchmarks.mac      HmacSHA224          BC  thrpt   10   148.309 ± 0.146  ops/s
MacBenchmarks.mac      HmacSHA256      SunJCE  thrpt   10  1540.273 ± 0.304  ops/s
MacBenchmarks.mac      HmacSHA256          BC  thrpt   10   159.942 ± 0.128  ops/s
MacBenchmarks.mac      HmacSHA384      SunJCE  thrpt   10   587.072 ± 1.111  ops/s
MacBenchmarks.mac      HmacSHA384          BC  thrpt   10   249.721 ± 0.244  ops/s
MacBenchmarks.mac  HmacSHA512/224      SunJCE  thrpt   10   587.166 ± 0.854  ops/s
MacBenchmarks.mac  HmacSHA512/224          BC  thrpt   10   249.612 ± 0.326  ops/s
MacBenchmarks.mac  HmacSHA512/256      SunJCE  thrpt   10   586.856 ± 0.532  ops/s
MacBenchmarks.mac  HmacSHA512/256          BC  thrpt   10   249.530 ± 0.289  ops/s
MacBenchmarks.mac    HmacSHA3-224      SunJCE  thrpt   10   200.483 ± 0.349  ops/s
MacBenchmarks.mac    HmacSHA3-224          BC  thrpt   10    76.576 ± 6.444  ops/s
MacBenchmarks.mac    HmacSHA3-256      SunJCE  thrpt   10   190.963 ± 0.422  ops/s
MacBenchmarks.mac    HmacSHA3-256          BC  thrpt   10    71.412 ± 4.237  ops/s
MacBenchmarks.mac    HmacSHA3-384      SunJCE  thrpt   10   148.136 ± 0.103  ops/s
MacBenchmarks.mac    HmacSHA3-384          BC  thrpt   10    53.200 ± 0.210  ops/s
MacBenchmarks.mac    HmacSHA3-512      SunJCE  thrpt   10   103.777 ± 0.205  ops/s
MacBenchmarks.mac    HmacSHA3-512          BC  thrpt   10    38.519 ± 2.262  ops/s

# Key Pair Generation
Benchmark                          (algorithm)  (provider)   Mode  Cnt      Score     Error  Units
KeyPairGenBenchmarks.keyPairGen  DiffieHellman         JDK  thrpt   10    473.257 ±   3.919  ops/s
KeyPairGenBenchmarks.keyPairGen  DiffieHellman          BC  thrpt   10    967.493 ±   1.768  ops/s
KeyPairGenBenchmarks.keyPairGen             EC         JDK  thrpt   10   1500.782 ±  13.323  ops/s
KeyPairGenBenchmarks.keyPairGen             EC          BC  thrpt   10   6522.141 ± 291.502  ops/s
KeyPairGenBenchmarks.keyPairGen          EdDSA         JDK  thrpt   10   2329.036 ±   4.913  ops/s
KeyPairGenBenchmarks.keyPairGen          EdDSA          BC  thrpt   10  14763.788 ± 101.935  ops/s
KeyPairGenBenchmarks.keyPairGen            RSA         JDK  thrpt   10      7.675 ±   0.507  ops/s
KeyPairGenBenchmarks.keyPairGen            RSA          BC  thrpt   10      4.643 ±   1.028  ops/s
KeyPairGenBenchmarks.keyPairGen     RSASSA-PSS         JDK  thrpt   10      7.858 ±   0.706  ops/s
KeyPairGenBenchmarks.keyPairGen     RSASSA-PSS          BC  thrpt   10      4.717 ±   0.742  ops/s

# Key Exchange
Benchmark              (algorithm)  (provider)   Mode  Cnt     Score     Error  Units
KeyExBenchmarks.keyEx           DH         JDK  thrpt   10   524.828 ±   2.810  ops/s
KeyExBenchmarks.keyEx           DH          BC  thrpt   10   518.015 ±   2.339  ops/s
KeyExBenchmarks.keyEx         ECDH         JDK  thrpt   10   799.940 ±   1.282  ops/s
KeyExBenchmarks.keyEx         ECDH          BC  thrpt   10  4252.455 ±  30.119  ops/s
KeyExBenchmarks.keyEx          XDH         JDK  thrpt   10  5321.563 ±  96.341  ops/s
KeyExBenchmarks.keyEx          XDH          BC  thrpt   10  9469.071 ± 130.057  ops/s

# Signature
Benchmark                         (algorithm)  (product)   Mode  Cnt     Score    Error  Units
SignatureBenchmarks.sign        SHA1withECDSA        JDK  thrpt   10   734.051 ?  5.627  ops/s
SignatureBenchmarks.sign        SHA1withECDSA         BC  thrpt   10   220.609 ?  1.992  ops/s
SignatureBenchmarks.sign      SHA256withECDSA        JDK  thrpt   10   714.690 ?  6.635  ops/s
SignatureBenchmarks.sign      SHA256withECDSA         BC  thrpt   10   154.009 ?  0.545  ops/s
SignatureBenchmarks.sign    SHA3-256withECDSA        JDK  thrpt   10   163.694 ?  0.988  ops/s
SignatureBenchmarks.sign    SHA3-256withECDSA         BC  thrpt   10    67.824 ?  1.356  ops/s
SignatureBenchmarks.sign                EdDSA        JDK  thrpt   10   221.688 ?  0.757  ops/s
SignatureBenchmarks.sign                EdDSA         BC  thrpt   10   119.782 ?  0.874  ops/s
SignatureBenchmarks.sign          SHA1withRSA        JDK  thrpt   10   549.960 ?  0.551  ops/s
SignatureBenchmarks.sign          SHA1withRSA         BC  thrpt   10   167.218 ?  0.715  ops/s
SignatureBenchmarks.sign        SHA256withRSA        JDK  thrpt   10   541.268 ?  2.356  ops/s
SignatureBenchmarks.sign        SHA256withRSA         BC  thrpt   10   125.321 ?  0.315  ops/s
SignatureBenchmarks.sign      SHA3-256withRSA        JDK  thrpt   10   152.907 ?  0.563  ops/s
SignatureBenchmarks.sign      SHA3-256withRSA         BC  thrpt   10    63.280 ?  4.092  ops/s
SignatureBenchmarks.sign           RSASSA-PSS        JDK  thrpt   10   532.439 ?  4.141  ops/s
SignatureBenchmarks.sign           RSASSA-PSS         BC  thrpt   10   123.519 ?  1.273  ops/s
SignatureBenchmarks.verify      SHA1withECDSA        JDK  thrpt   10   493.302 ? 21.132  ops/s
SignatureBenchmarks.verify      SHA1withECDSA         BC  thrpt   10   225.162 ?  1.086  ops/s
SignatureBenchmarks.verify    SHA256withECDSA        JDK  thrpt   10   497.698 ?  1.822  ops/s
SignatureBenchmarks.verify    SHA256withECDSA         BC  thrpt   10   153.867 ?  1.115  ops/s
SignatureBenchmarks.verify  SHA3-256withECDSA        JDK  thrpt   10   149.788 ?  0.861  ops/s
SignatureBenchmarks.verify  SHA3-256withECDSA         BC  thrpt   10    69.890 ?  3.383  ops/s
SignatureBenchmarks.verify              EdDSA        JDK  thrpt   10   364.883 ?  1.747  ops/s
SignatureBenchmarks.verify              EdDSA         BC  thrpt   10   225.336 ?  1.446  ops/s
SignatureBenchmarks.verify        SHA1withRSA        JDK  thrpt   10  1499.391 ?  5.774  ops/s
SignatureBenchmarks.verify        SHA1withRSA         BC  thrpt   10   227.726 ?  1.164  ops/s
SignatureBenchmarks.verify      SHA256withRSA        JDK  thrpt   10  1407.243 ?  7.592  ops/s
SignatureBenchmarks.verify      SHA256withRSA         BC  thrpt   10   153.599 ?  1.122  ops/s
SignatureBenchmarks.verify    SHA3-256withRSA        JDK  thrpt   10   184.761 ?  0.975  ops/s
SignatureBenchmarks.verify    SHA3-256withRSA         BC  thrpt   10    67.712 ?  0.509  ops/s
SignatureBenchmarks.verify         RSASSA-PSS        JDK  thrpt   10  1415.009 ?  8.502  ops/s
SignatureBenchmarks.verify         RSASSA-PSS         BC  thrpt   10   153.485 ?  0.880  ops/s
```