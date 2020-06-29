整体渲染过程

![process](https://img-blog.csdnimg.cn/20200629191935751.png)


MTLDevice代表GPU设备，提供创建缓存、纹理等的接口；

MTLCommandQueue 用于组织命令缓冲区以供GPU执行的队列。

MTLCommandBuffer 一个容器，用于存储编码的命令以供GPU执行。

MTLCommandEncoder 将GPU命令写入命令​​缓冲区的编码器。

![command encoder](https://img-blog.csdnimg.cn/2020062919201513.png)

CommandQueue、CommandBuffer、CommandEncoder的关系

![queue buffer encoder](https://img-blog.csdnimg.cn/20200629192049545.png)


顶点渲染过程

![process](https://img-blog.csdnimg.cn/20200629192101996.png)


MTLLibrary Metal着色器功能的集合。

![library](https://img-blog.csdnimg.cn/20200629192143959.png)


MTLRenderPipelineState图形渲染管道状态，耗性能操作不宜频繁调用

![render-pipeline-state](https://img-blog.csdnimg.cn/20200629192158644.png)


MTLRenderPipelineDescriptor是渲染管道的描述符，可以设置顶点处理函数、片元处理函数、输出颜色格式等；

