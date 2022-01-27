```
# CPU: AMD EPYC 7K62 48-Core Processor
# OS: CentOS Linux release 7.2 (Final)
#
# JMH version: 1.34
# VM version: JDK 17.0.1, OpenJDK 64-Bit Server VM, 17.0.1+12
# VM options: -server -Xms1024M -Xmx1024M
# Blackhole mode: compiler (auto-detected, use -Djmh.blackhole.autoDetect=false to disable)
# Warmup: 5 iterations, 10 s each
# Measurement: 5 iterations, 10 s each
# Timeout: 10 min per iteration
# Threads: 1 thread, will synchronize iterations
# Benchmark mode: Throughput, ops/time

Benchmark                 (product)      (transformation)   Mode  Cnt     Score     Error  Units
CipherBenchmarks.encrypt        JDK     AES/CBC/NoPadding  thrpt   10  1056.453 ±  77.846  ops/s
CipherBenchmarks.encrypt        JDK  AES/CBC/PKCS5Padding  thrpt   10   908.712 ± 114.344  ops/s
CipherBenchmarks.encrypt        JDK     AES/CTR/NoPadding  thrpt   10  3599.629 ±  18.210  ops/s
CipherBenchmarks.encrypt        JDK     AES/ECB/NoPadding  thrpt   10  2048.572 ± 153.136  ops/s
CipherBenchmarks.encrypt        JDK  AES/ECB/PKCS5Padding  thrpt   10  1645.950 ±   5.619  ops/s
CipherBenchmarks.encrypt        JDK     AES/GCM/NoPadding  thrpt   10  2215.618 ±   3.416  ops/s
CipherBenchmarks.encrypt        JDK              ChaCha20  thrpt   10   351.172 ±   9.290  ops/s
CipherBenchmarks.encrypt        JDK     ChaCha20-Poly1305  thrpt   10   216.596 ±   0.335  ops/s
CipherBenchmarks.encrypt         BC     AES/CBC/NoPadding  thrpt   10   126.795 ±   0.236  ops/s
CipherBenchmarks.encrypt         BC  AES/CBC/PKCS5Padding  thrpt   10   127.030 ±   0.462  ops/s
CipherBenchmarks.encrypt         BC     AES/CTR/NoPadding  thrpt   10   122.264 ±   0.329  ops/s
CipherBenchmarks.encrypt         BC     AES/ECB/NoPadding  thrpt   10   148.384 ±   0.371  ops/s
CipherBenchmarks.encrypt         BC  AES/ECB/PKCS5Padding  thrpt   10   148.412 ±   0.637  ops/s
CipherBenchmarks.encrypt         BC     AES/GCM/NoPadding  thrpt   10    89.176 ±   0.318  ops/s
CipherBenchmarks.encrypt         BC              ChaCha20  thrpt   10   155.763 ±   0.551  ops/s
CipherBenchmarks.encrypt         BC     ChaCha20-Poly1305  thrpt   10   117.319 ±   1.067  ops/s

Benchmark                 (product)      (transformation)   Mode  Cnt     Score     Error  Units
CipherBenchmarks.decrypt        JDK     AES/CBC/NoPadding  thrpt   10  4781.344 ±  45.742  ops/s
CipherBenchmarks.decrypt        JDK  AES/CBC/PKCS5Padding  thrpt   10  3094.297 ±  22.959  ops/s
CipherBenchmarks.decrypt        JDK     AES/CTR/NoPadding  thrpt   10  3569.788 ±   8.923  ops/s
CipherBenchmarks.decrypt        JDK     AES/ECB/NoPadding  thrpt   10  1968.889 ± 148.291  ops/s
CipherBenchmarks.decrypt        JDK  AES/ECB/PKCS5Padding  thrpt   10  1536.555 ±   8.340  ops/s
CipherBenchmarks.decrypt        JDK     AES/GCM/NoPadding  thrpt   10  2198.574 ±   6.763  ops/s
CipherBenchmarks.decrypt        JDK              ChaCha20  thrpt   10   358.535 ±   1.399  ops/s
CipherBenchmarks.decrypt        JDK     ChaCha20-Poly1305  thrpt   10   214.106 ±   0.363  ops/s
CipherBenchmarks.decrypt         BC     AES/CBC/NoPadding  thrpt   10   132.474 ±   0.215  ops/s
CipherBenchmarks.decrypt         BC  AES/CBC/PKCS5Padding  thrpt   10   130.773 ±   0.551  ops/s
CipherBenchmarks.decrypt         BC     AES/CTR/NoPadding  thrpt   10   122.705 ±   0.170  ops/s
CipherBenchmarks.decrypt         BC     AES/ECB/NoPadding  thrpt   10   158.058 ±   0.304  ops/s
CipherBenchmarks.decrypt         BC  AES/ECB/PKCS5Padding  thrpt   10   155.698 ±   0.253  ops/s
CipherBenchmarks.decrypt         BC     AES/GCM/NoPadding  thrpt   10    76.578 ±   1.965  ops/s
CipherBenchmarks.decrypt         BC              ChaCha20  thrpt   10   152.456 ±   0.335  ops/s
CipherBenchmarks.decrypt         BC     ChaCha20-Poly1305  thrpt   10    97.595 ±   1.176  ops/s

Benchmark                        (algorithm)  (product)   Mode  Cnt      Score     Error  Units
KeyPairGenBenchmarks.keyPairGen           DH        JDK  thrpt   10    458.221 ±   3.259  ops/s
KeyPairGenBenchmarks.keyPairGen           DH         BC  thrpt   10    936.704 ±   3.010  ops/s
KeyPairGenBenchmarks.keyPairGen           EC        JDK  thrpt   10   1472.004 ±   2.014  ops/s
KeyPairGenBenchmarks.keyPairGen           EC         BC  thrpt   10   6543.461 ± 213.008  ops/s
KeyPairGenBenchmarks.keyPairGen        EdDSA        JDK  thrpt   10   2281.611 ±  11.896  ops/s
KeyPairGenBenchmarks.keyPairGen        EdDSA         BC  thrpt   10  14924.698 ± 107.562  ops/s
KeyPairGenBenchmarks.keyPairGen          RSA        JDK  thrpt   10      7.831 ±   0.888  ops/s
KeyPairGenBenchmarks.keyPairGen          RSA         BC  thrpt   10      4.493 ±   0.598  ops/s
KeyPairGenBenchmarks.keyPairGen   RSASSA-PSS        JDK  thrpt   10      7.871 ±   0.887  ops/s
KeyPairGenBenchmarks.keyPairGen   RSASSA-PSS         BC  thrpt   10      4.657 ±   0.806  ops/s

Benchmark              (algorithm)  (product)   Mode  Cnt     Score    Error  Units
KeyExBenchmarks.keyEx           DH        JDK  thrpt   10   505.107 ±  1.627  ops/s
KeyExBenchmarks.keyEx           DH         BC  thrpt   10   504.827 ±  1.026  ops/s
KeyExBenchmarks.keyEx         ECDH        JDK  thrpt   10   787.088 ±  1.909  ops/s
KeyExBenchmarks.keyEx         ECDH         BC  thrpt   10  4170.245 ± 43.338  ops/s
KeyExBenchmarks.keyEx          XDH        JDK  thrpt   10  5042.724 ± 62.556  ops/s
KeyExBenchmarks.keyEx          XDH         BC  thrpt   10  9496.810 ± 67.163  ops/s

Benchmark                (algorithm)  (product)   Mode  Cnt     Score   Error  Units
DigestBenchmarks.digest        SHA-1        JDK  thrpt   10  1636.920 ± 3.162  ops/s
DigestBenchmarks.digest        SHA-1         BC  thrpt   10   227.372 ± 0.545  ops/s
DigestBenchmarks.digest      SHA-224        JDK  thrpt   10  1533.290 ± 3.900  ops/s
DigestBenchmarks.digest      SHA-224         BC  thrpt   10   146.951 ± 0.221  ops/s
DigestBenchmarks.digest      SHA-256        JDK  thrpt   10  1532.356 ± 4.408  ops/s
DigestBenchmarks.digest      SHA-256         BC  thrpt   10   157.560 ± 1.645  ops/s
DigestBenchmarks.digest      SHA-384        JDK  thrpt   10   582.524 ± 1.581  ops/s
DigestBenchmarks.digest      SHA-384         BC  thrpt   10   239.900 ± 0.455  ops/s
DigestBenchmarks.digest  SHA-512/224        JDK  thrpt   10   582.629 ± 1.234  ops/s
DigestBenchmarks.digest  SHA-512/224         BC  thrpt   10   240.216 ± 0.398  ops/s
DigestBenchmarks.digest  SHA-512/256        JDK  thrpt   10   581.062 ± 5.248  ops/s
DigestBenchmarks.digest  SHA-512/256         BC  thrpt   10   239.886 ± 0.444  ops/s
DigestBenchmarks.digest     SHA3-224        JDK  thrpt   10   196.741 ± 1.827  ops/s
DigestBenchmarks.digest     SHA3-224         BC  thrpt   10   245.984 ± 5.917  ops/s
DigestBenchmarks.digest     SHA3-256        JDK  thrpt   10   187.548 ± 0.258  ops/s
DigestBenchmarks.digest     SHA3-256         BC  thrpt   10   235.998 ± 2.263  ops/s
DigestBenchmarks.digest     SHA3-384        JDK  thrpt   10   145.785 ± 0.134  ops/s
DigestBenchmarks.digest     SHA3-384         BC  thrpt   10   185.023 ± 1.052  ops/s
DigestBenchmarks.digest     SHA3-512        JDK  thrpt   10   101.294 ± 1.722  ops/s
DigestBenchmarks.digest     SHA3-512         BC  thrpt   10   129.485 ± 3.364  ops/s

Benchmark             (algorithm)  (provider)   Mode  Cnt     Score   Error  Units
MacBenchmarks.mac        HmacSHA1         JDK  thrpt   10  1631.495 ± 3.649  ops/s
MacBenchmarks.mac        HmacSHA1          BC  thrpt   10   234.500 ± 0.801  ops/s
MacBenchmarks.mac      HmacSHA224         JDK  thrpt   10  1530.148 ± 2.099  ops/s
MacBenchmarks.mac      HmacSHA224          BC  thrpt   10   147.288 ± 0.153  ops/s
MacBenchmarks.mac      HmacSHA256         JDK  thrpt   10  1531.338 ± 3.748  ops/s
MacBenchmarks.mac      HmacSHA256          BC  thrpt   10   159.178 ± 0.304  ops/s
MacBenchmarks.mac      HmacSHA384         JDK  thrpt   10   582.474 ± 1.098  ops/s
MacBenchmarks.mac      HmacSHA384          BC  thrpt   10   239.969 ± 0.199  ops/s
MacBenchmarks.mac  HmacSHA512/224         JDK  thrpt   10   582.654 ± 0.841  ops/s
MacBenchmarks.mac  HmacSHA512/224          BC  thrpt   10   239.852 ± 0.239  ops/s
MacBenchmarks.mac  HmacSHA512/256         JDK  thrpt   10   582.601 ± 0.354  ops/s
MacBenchmarks.mac  HmacSHA512/256          BC  thrpt   10   239.870 ± 0.481  ops/s
MacBenchmarks.mac    HmacSHA3-224         JDK  thrpt   10   197.382 ± 0.163  ops/s
MacBenchmarks.mac    HmacSHA3-224          BC  thrpt   10   251.733 ± 0.242  ops/s
MacBenchmarks.mac    HmacSHA3-256         JDK  thrpt   10   187.585 ± 0.415  ops/s
MacBenchmarks.mac    HmacSHA3-256          BC  thrpt   10   235.042 ± 5.688  ops/s
MacBenchmarks.mac    HmacSHA3-384         JDK  thrpt   10   145.667 ± 0.253  ops/s
MacBenchmarks.mac    HmacSHA3-384          BC  thrpt   10   183.667 ± 4.675  ops/s
MacBenchmarks.mac    HmacSHA3-512         JDK  thrpt   10   102.796 ± 0.199  ops/s
MacBenchmarks.mac    HmacSHA3-512          BC  thrpt   10   130.003 ± 3.502  ops/s

Benchmark                         (algorithm)  (product)   Mode  Cnt     Score    Error  Units
SignatureBenchmarks.sign        SHA1withECDSA        JDK  thrpt   10   735.978 ±  1.483  ops/s
SignatureBenchmarks.sign        SHA1withECDSA         BC  thrpt   10   224.993 ±  1.862  ops/s
SignatureBenchmarks.sign      SHA256withECDSA        JDK  thrpt   10   717.166 ±  1.242  ops/s
SignatureBenchmarks.sign      SHA256withECDSA         BC  thrpt   10   155.201 ±  0.087  ops/s
SignatureBenchmarks.sign    SHA3-256withECDSA        JDK  thrpt   10   164.235 ±  0.614  ops/s
SignatureBenchmarks.sign    SHA3-256withECDSA         BC  thrpt   10   228.252 ±  0.463  ops/s
SignatureBenchmarks.sign                EdDSA        JDK  thrpt   10   219.969 ±  2.979  ops/s
SignatureBenchmarks.sign                EdDSA         BC  thrpt   10   117.571 ±  0.253  ops/s
SignatureBenchmarks.sign          SHA1withRSA        JDK  thrpt   10   551.149 ±  0.988  ops/s
SignatureBenchmarks.sign          SHA1withRSA         BC  thrpt   10   168.388 ±  1.893  ops/s
SignatureBenchmarks.sign        SHA256withRSA        JDK  thrpt   10   537.940 ±  0.876  ops/s
SignatureBenchmarks.sign        SHA256withRSA         BC  thrpt   10   127.172 ±  0.520  ops/s
SignatureBenchmarks.sign      SHA3-256withRSA        JDK  thrpt   10   152.852 ±  0.584  ops/s
SignatureBenchmarks.sign      SHA3-256withRSA         BC  thrpt   10   168.697 ±  5.028  ops/s
SignatureBenchmarks.sign           RSASSA-PSS        JDK  thrpt   10   532.996 ±  1.774  ops/s
SignatureBenchmarks.sign           RSASSA-PSS         BC  thrpt   10   125.080 ±  0.147  ops/s

Benchmark                         (algorithm)  (product)   Mode  Cnt     Score    Error  Units
SignatureBenchmarks.verify      SHA1withECDSA        JDK  thrpt   10   494.217 ± 21.773  ops/s
SignatureBenchmarks.verify      SHA1withECDSA         BC  thrpt   10   226.596 ±  3.694  ops/s
SignatureBenchmarks.verify    SHA256withECDSA        JDK  thrpt   10   481.357 ± 20.398  ops/s
SignatureBenchmarks.verify    SHA256withECDSA         BC  thrpt   10   156.461 ±  0.144  ops/s
SignatureBenchmarks.verify  SHA3-256withECDSA        JDK  thrpt   10   148.407 ±  2.133  ops/s
SignatureBenchmarks.verify  SHA3-256withECDSA         BC  thrpt   10   227.450 ±  5.090  ops/s
SignatureBenchmarks.verify              EdDSA        JDK  thrpt   10   366.658 ±  3.646  ops/s
SignatureBenchmarks.verify              EdDSA         BC  thrpt   10   225.473 ±  0.610  ops/s
SignatureBenchmarks.verify        SHA1withRSA        JDK  thrpt   10  1512.812 ±  1.419  ops/s
SignatureBenchmarks.verify        SHA1withRSA         BC  thrpt   10   231.284 ±  1.550  ops/s
SignatureBenchmarks.verify      SHA256withRSA        JDK  thrpt   10  1426.034 ±  1.072  ops/s
SignatureBenchmarks.verify      SHA256withRSA         BC  thrpt   10   157.914 ±  0.235  ops/s
SignatureBenchmarks.verify    SHA3-256withRSA        JDK  thrpt   10   186.067 ±  0.259  ops/s
SignatureBenchmarks.verify    SHA3-256withRSA         BC  thrpt   10   230.736 ±  5.803  ops/s
SignatureBenchmarks.verify         RSASSA-PSS        JDK  thrpt   10  1429.555 ±  1.438  ops/s
SignatureBenchmarks.verify         RSASSA-PSS         BC  thrpt   10   153.917 ±  9.324  ops/s
```