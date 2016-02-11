Welcome to the bfs wiki!  
BlockMapping为每个block维护了两个结构incomplete_replica和replica  
前者用于存储正在写的replica（version为-1)，后者存储已经close的replica（version>0)  
1. 正在Pull的block，会插入ChunkserverManager，但不会插入incomplete_replica和replica  
2. 已经close的block，但版本不是最新的（其他副本close到了更新版本），又由于replica副本数不够，没有被删除  