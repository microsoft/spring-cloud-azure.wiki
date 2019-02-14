### Requirement

Store user's jar into azure blob storage. These fat jars are often big with many duplicate libraries and classes.

### Design goal

1. Reduce network bandwidth
2. Minimize upload time
3. Speed up storing jar into azure blob storage

### Steps

1. Client Unzip jar. Calculate hash of file and directories which are considered as big. Similar algorithm as git.
2. Client send these hashes and sizes to blob service to do resource match.
3. Resource match response only contains files already existed.
4. Blob service might cache these frequently used files in JVM heap, as memory-mapped file or linux page cache.
5. Client rezip unmatched files and directories into a new jar.
6. Client send rezipped jar and metadata about matched file location to blob service.

### Trade-off

1. One global blob service or each namespace
   a. Global one has lower cache hit rate and cloud be bottleneck
   b. One for each namespace need to maintain one more service
2. Big files forwarded through gateway slow?
