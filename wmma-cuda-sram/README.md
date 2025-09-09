# 说明

目录`wmma-cuda-sram`下的内容为对目录`wmma-cuda`下的kernel gemm使用SRAM进行优化，原始的`gemm`函数直接从GDRAM中向NRAM中拷贝数据，修改后的`gemm_sram`函数首先将多个数据片段从GDRAM拷贝到SRAM，然后从SRAM中拷贝数据到NRAM，减少数据拷贝所用的时间。

由于直接将数据从GDRAM拷贝到SRAM会出现全0的问题，因此实际拷贝时首先将数据从GDRAM拷贝到LDRAM，再从LDRAM拷贝到SRAM，相关问题可以参见链接https://forum.cambricon.com/index.php?m=content&c=index&a=show&catid=155&id=729

测试方法和`wmma-cuda`下一样，命令如下：
```shell
cd wmma-cuda-sram
make
make run
```

执行时间对比如下：

| 尺寸M-N-K                | gemm执行时间（毫秒）   | gemm_sram执行时间（毫秒） | 加速比 |
|-------------------------|-----------|---|--|
| 256-256-256             | 50.4935    | 33.9923 |1.48544 |
| 512-512-512             | 434.89    | 201.769 | 2.15539 | 
| 1024-1024-1024          | 3735.3    | 1342.35 |2.78266 | 
| 4096-4096-4096          | 227272    | 82475 |2.75565 | 
