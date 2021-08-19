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

Benchmark                 (product)      (transformation)   Mode  Cnt     Score     Error  Units
CipherBenchmarks.encrypt        JDK     AES/CBC/NoPadding  thrpt   10  1046.432 ± 108.471  ops/s
CipherBenchmarks.encrypt        JDK  AES/CBC/PKCS5Padding  thrpt   10   929.322 ±  67.566  ops/s
CipherBenchmarks.encrypt        JDK     AES/CTR/NoPadding  thrpt   10  3647.718 ±   6.711  ops/s
CipherBenchmarks.encrypt        JDK     AES/ECB/NoPadding  thrpt   10  2072.889 ± 188.716  ops/s
CipherBenchmarks.encrypt        JDK  AES/ECB/PKCS5Padding  thrpt   10  1659.708 ±   4.619  ops/s
CipherBenchmarks.encrypt        JDK     AES/GCM/NoPadding  thrpt   10  2090.169 ±   3.907  ops/s
CipherBenchmarks.encrypt        JDK              ChaCha20  thrpt   10   359.184 ±   0.273  ops/s
CipherBenchmarks.encrypt        JDK     ChaCha20-Poly1305  thrpt   10   219.916 ±   0.346  ops/s
CipherBenchmarks.encrypt         BC     AES/CBC/NoPadding  thrpt   10   126.589 ±   0.299  ops/s
CipherBenchmarks.encrypt         BC  AES/CBC/PKCS5Padding  thrpt   10   126.739 ±   0.367  ops/s
CipherBenchmarks.encrypt         BC     AES/CTR/NoPadding  thrpt   10   121.541 ±   0.283  ops/s
CipherBenchmarks.encrypt         BC     AES/ECB/NoPadding  thrpt   10   146.946 ±   0.283  ops/s
CipherBenchmarks.encrypt         BC  AES/ECB/PKCS5Padding  thrpt   10   146.695 ±   0.322  ops/s
CipherBenchmarks.encrypt         BC     AES/GCM/NoPadding  thrpt   10    87.718 ±   2.356  ops/s
CipherBenchmarks.encrypt         BC              ChaCha20  thrpt   10   157.326 ±   1.382  ops/s
CipherBenchmarks.encrypt         BC     ChaCha20-Poly1305  thrpt   10   118.508 ±   0.557  ops/s

Benchmark                 (product)      (transformation)   Mode  Cnt     Score     Error  Units
CipherBenchmarks.decrypt        JDK     AES/CBC/NoPadding  thrpt   10  4774.100 ±  55.859  ops/s
CipherBenchmarks.decrypt        JDK  AES/CBC/PKCS5Padding  thrpt   10  3201.585 ±  74.293  ops/s
CipherBenchmarks.decrypt        JDK     AES/CTR/NoPadding  thrpt   10  3590.212 ±  33.905  ops/s
CipherBenchmarks.decrypt        JDK     AES/ECB/NoPadding  thrpt   10  1931.083 ±  39.350  ops/s
CipherBenchmarks.decrypt        JDK  AES/ECB/PKCS5Padding  thrpt   10  1601.369 ±  20.709  ops/s
CipherBenchmarks.decrypt        JDK     AES/GCM/NoPadding  thrpt   10  2068.764 ±  11.655  ops/s
CipherBenchmarks.decrypt        JDK              ChaCha20  thrpt   10   363.543 ±  10.042  ops/s
CipherBenchmarks.decrypt        JDK     ChaCha20-Poly1305  thrpt   10   219.278 ±   3.015  ops/s
CipherBenchmarks.decrypt         BC     AES/CBC/NoPadding  thrpt   10   134.758 ±   0.387  ops/s
CipherBenchmarks.decrypt         BC  AES/CBC/PKCS5Padding  thrpt   10   132.933 ±   0.753  ops/s
CipherBenchmarks.decrypt         BC     AES/CTR/NoPadding  thrpt   10   121.696 ±   0.298  ops/s
CipherBenchmarks.decrypt         BC     AES/ECB/NoPadding  thrpt   10   158.990 ±   0.703  ops/s
CipherBenchmarks.decrypt         BC  AES/ECB/PKCS5Padding  thrpt   10   156.712 ±   0.431  ops/s
CipherBenchmarks.decrypt         BC     AES/GCM/NoPadding  thrpt   10    70.528 ±   2.859  ops/s
CipherBenchmarks.decrypt         BC              ChaCha20  thrpt   10   153.886 ±   0.184  ops/s
CipherBenchmarks.decrypt         BC     ChaCha20-Poly1305  thrpt   10    99.776 ±   0.741  ops/s

Benchmark                        (algorithm)  (product)   Mode  Cnt      Score     Error  Units
KeyPairGenBenchmarks.keyPairGen           DH        JDK  thrpt   10    472.922 ±   6.291  ops/s
KeyPairGenBenchmarks.keyPairGen           DH         BC  thrpt   10    972.611 ±   1.523  ops/s
KeyPairGenBenchmarks.keyPairGen           EC        JDK  thrpt   10   1503.564 ±   2.160  ops/s
KeyPairGenBenchmarks.keyPairGen           EC         BC  thrpt   10   6733.545 ±  17.291  ops/s
KeyPairGenBenchmarks.keyPairGen        EdDSA        JDK  thrpt   10   2330.463 ±  11.016  ops/s
KeyPairGenBenchmarks.keyPairGen        EdDSA         BC  thrpt   10  14893.867 ± 119.458  ops/s
KeyPairGenBenchmarks.keyPairGen          RSA        JDK  thrpt   10      7.768 ±   1.051  ops/s
KeyPairGenBenchmarks.keyPairGen          RSA         BC  thrpt   10      4.912 ±   0.558  ops/s
KeyPairGenBenchmarks.keyPairGen   RSASSA-PSS        JDK  thrpt   10      7.535 ±   0.629  ops/s
KeyPairGenBenchmarks.keyPairGen   RSASSA-PSS         BC  thrpt   10      4.939 ±   0.868  ops/s

Benchmark              (algorithm)  (product)   Mode  Cnt     Score     Error  Units
KeyExBenchmarks.keyEx           DH        JDK  thrpt   10   527.259 ±   0.711  ops/s
KeyExBenchmarks.keyEx           DH         BC  thrpt   10   519.996 ±   7.219  ops/s
KeyExBenchmarks.keyEx         ECDH        JDK  thrpt   10   801.887 ±   2.589  ops/s
KeyExBenchmarks.keyEx         ECDH         BC  thrpt   10  4272.381 ±  79.055  ops/s
KeyExBenchmarks.keyEx          XDH        JDK  thrpt   10  5285.137 ± 110.829  ops/s
KeyExBenchmarks.keyEx          XDH         BC  thrpt   10  9499.289 ±  98.295  ops/s

Benchmark                (algorithm)  (product)   Mode  Cnt     Score   Error  Units
DigestBenchmarks.digest        SHA-1        JDK  thrpt   10  1643.108 ± 1.472  ops/s
DigestBenchmarks.digest        SHA-1         BC  thrpt   10   225.973 ± 0.478  ops/s
DigestBenchmarks.digest      SHA-224        JDK  thrpt   10  1541.052 ± 0.846  ops/s
DigestBenchmarks.digest      SHA-224         BC  thrpt   10   147.548 ± 0.206  ops/s
DigestBenchmarks.digest      SHA-256        JDK  thrpt   10  1541.895 ± 0.477  ops/s
DigestBenchmarks.digest      SHA-256         BC  thrpt   10   158.605 ± 0.153  ops/s
DigestBenchmarks.digest      SHA-384        JDK  thrpt   10   588.108 ± 0.245  ops/s
DigestBenchmarks.digest      SHA-384         BC  thrpt   10   249.951 ± 0.429  ops/s
DigestBenchmarks.digest  SHA-512/224        JDK  thrpt   10   587.426 ± 0.854  ops/s
DigestBenchmarks.digest  SHA-512/224         BC  thrpt   10   249.820 ± 0.277  ops/s
DigestBenchmarks.digest  SHA-512/256        JDK  thrpt   10   588.140 ± 0.527  ops/s
DigestBenchmarks.digest  SHA-512/256         BC  thrpt   10   249.944 ± 0.127  ops/s
DigestBenchmarks.digest     SHA3-224        JDK  thrpt   10   200.446 ± 0.353  ops/s
DigestBenchmarks.digest     SHA3-224         BC  thrpt   10    73.775 ± 0.545  ops/s
DigestBenchmarks.digest     SHA3-256        JDK  thrpt   10   191.029 ± 0.370  ops/s
DigestBenchmarks.digest     SHA3-256         BC  thrpt   10    72.441 ± 5.015  ops/s
DigestBenchmarks.digest     SHA3-384        JDK  thrpt   10   148.202 ± 0.439  ops/s
DigestBenchmarks.digest     SHA3-384         BC  thrpt   10    57.718 ± 0.553  ops/s
DigestBenchmarks.digest     SHA3-512        JDK  thrpt   10   103.190 ± 3.193  ops/s
DigestBenchmarks.digest     SHA3-512         BC  thrpt   10    39.766 ± 0.068  ops/s

Benchmark             (algorithm)  (provider)   Mode  Cnt     Score   Error  Units
MacBenchmarks.mac        HmacSHA1         JDK  thrpt   10  1644.171 ± 1.027  ops/s
MacBenchmarks.mac        HmacSHA1          BC  thrpt   10   234.135 ± 0.372  ops/s
MacBenchmarks.mac      HmacSHA224         JDK  thrpt   10  1541.516 ± 0.865  ops/s
MacBenchmarks.mac      HmacSHA224          BC  thrpt   10   148.509 ± 0.091  ops/s
MacBenchmarks.mac      HmacSHA256         JDK  thrpt   10  1541.578 ± 0.706  ops/s
MacBenchmarks.mac      HmacSHA256          BC  thrpt   10   159.946 ± 0.220  ops/s
MacBenchmarks.mac      HmacSHA384         JDK  thrpt   10   588.322 ± 0.448  ops/s
MacBenchmarks.mac      HmacSHA384          BC  thrpt   10   249.728 ± 0.190  ops/s
MacBenchmarks.mac  HmacSHA512/224         JDK  thrpt   10   588.095 ± 0.446  ops/s
MacBenchmarks.mac  HmacSHA512/224          BC  thrpt   10   249.755 ± 0.323  ops/s
MacBenchmarks.mac  HmacSHA512/256         JDK  thrpt   10   587.825 ± 0.732  ops/s
MacBenchmarks.mac  HmacSHA512/256          BC  thrpt   10   249.952 ± 0.328  ops/s
MacBenchmarks.mac    HmacSHA3-224         JDK  thrpt   10   200.895 ± 0.376  ops/s
MacBenchmarks.mac    HmacSHA3-224          BC  thrpt   10    76.100 ± 4.024  ops/s
MacBenchmarks.mac    HmacSHA3-256         JDK  thrpt   10   190.794 ± 0.303  ops/s
MacBenchmarks.mac    HmacSHA3-256          BC  thrpt   10    72.153 ± 4.366  ops/s
MacBenchmarks.mac    HmacSHA3-384         JDK  thrpt   10   148.303 ± 0.419  ops/s
MacBenchmarks.mac    HmacSHA3-384          BC  thrpt   10    57.630 ± 1.234  ops/s
MacBenchmarks.mac    HmacSHA3-512         JDK  thrpt   10   103.676 ± 0.170  ops/s
MacBenchmarks.mac    HmacSHA3-512          BC  thrpt   10    40.012 ± 0.054  ops/s

Benchmark                         (algorithm)  (product)   Mode  Cnt     Score   Error  Units
SignatureBenchmarks.sign        SHA1withECDSA        JDK  thrpt   10   748.126 ± 0.634  ops/s
SignatureBenchmarks.sign        SHA1withECDSA         BC  thrpt   10   224.634 ± 0.225  ops/s
SignatureBenchmarks.sign      SHA256withECDSA        JDK  thrpt   10   725.626 ± 1.863  ops/s
SignatureBenchmarks.sign      SHA256withECDSA         BC  thrpt   10   156.086 ± 0.326  ops/s
SignatureBenchmarks.sign    SHA3-256withECDSA        JDK  thrpt   10   167.552 ± 0.385  ops/s
SignatureBenchmarks.sign    SHA3-256withECDSA         BC  thrpt   10    74.564 ± 0.863  ops/s
SignatureBenchmarks.sign                EdDSA        JDK  thrpt   10   224.612 ± 0.985  ops/s
SignatureBenchmarks.sign                EdDSA         BC  thrpt   10   122.570 ± 0.646  ops/s
SignatureBenchmarks.sign          SHA1withRSA        JDK  thrpt   10   561.299 ± 4.403  ops/s
SignatureBenchmarks.sign          SHA1withRSA         BC  thrpt   10   169.910 ± 2.544  ops/s
SignatureBenchmarks.sign        SHA256withRSA        JDK  thrpt   10   547.189 ± 1.379  ops/s
SignatureBenchmarks.sign        SHA256withRSA         BC  thrpt   10   127.672 ± 0.148  ops/s
SignatureBenchmarks.sign      SHA3-256withRSA        JDK  thrpt   10   156.288 ± 0.243  ops/s
SignatureBenchmarks.sign      SHA3-256withRSA         BC  thrpt   10    62.012 ± 0.894  ops/s
SignatureBenchmarks.sign           RSASSA-PSS        JDK  thrpt   10   541.799 ± 0.902  ops/s
SignatureBenchmarks.sign           RSASSA-PSS         BC  thrpt   10   126.433 ± 0.270  ops/s

Benchmark                         (algorithm)  (product)   Mode  Cnt     Score   Error  Units
SignatureBenchmarks.verify      SHA1withECDSA        JDK  thrpt   10   517.657 ± 0.455  ops/s
SignatureBenchmarks.verify      SHA1withECDSA         BC  thrpt   10   228.874 ± 0.174  ops/s
SignatureBenchmarks.verify    SHA256withECDSA        JDK  thrpt   10   505.651 ± 2.481  ops/s
SignatureBenchmarks.verify    SHA256withECDSA         BC  thrpt   10   156.277 ± 1.552  ops/s
SignatureBenchmarks.verify  SHA3-256withECDSA        JDK  thrpt   10   151.715 ± 0.718  ops/s
SignatureBenchmarks.verify  SHA3-256withECDSA         BC  thrpt   10    68.553 ± 0.553  ops/s
SignatureBenchmarks.verify              EdDSA        JDK  thrpt   10   368.814 ± 1.204  ops/s
SignatureBenchmarks.verify              EdDSA         BC  thrpt   10   230.766 ± 1.019  ops/s
SignatureBenchmarks.verify        SHA1withRSA        JDK  thrpt   10  1528.091 ± 0.965  ops/s
SignatureBenchmarks.verify        SHA1withRSA         BC  thrpt   10   231.691 ± 0.337  ops/s
SignatureBenchmarks.verify      SHA256withRSA        JDK  thrpt   10  1439.799 ± 0.491  ops/s
SignatureBenchmarks.verify      SHA256withRSA         BC  thrpt   10   158.554 ± 0.223  ops/s
SignatureBenchmarks.verify    SHA3-256withRSA        JDK  thrpt   10   189.292 ± 0.389  ops/s
SignatureBenchmarks.verify    SHA3-256withRSA         BC  thrpt   10    74.731 ± 0.234  ops/s
SignatureBenchmarks.verify         RSASSA-PSS        JDK  thrpt   10  1443.734 ± 1.296  ops/s
SignatureBenchmarks.verify         RSASSA-PSS         BC  thrpt   10   157.165 ± 0.231  ops/s
```