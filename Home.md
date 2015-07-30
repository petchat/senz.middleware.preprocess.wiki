Welcome to the senz.middleware.preprocess wiki!

项目功能
-------
数据预处理，主要有三个步骤：
1. log -> raw senz
2. raw senz -> refined senz
3. prob senzlist -> multi senzlist

各步骤说明
---------
### log2rawsenz

从原始log数据中提炼senz数据。

### raw2refine

对senz进行规整。主要是按时间窗划分格子，补全空漏的格子。

### prob2multi

根据输入的带概率的senzlist，选出最可能的（目前是概率最大）senzlist