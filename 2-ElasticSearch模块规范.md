### elasticsearch-api模块

**1、（必须）elasticsearch模块中的实体类、请求类、响应类、接口暴露类都需要定义到elasticsearch-api模块中。**

**2、（必须）elasticsearch-api模块不得依赖common、api模块。**

    说明：这会造成循环依赖，elasticsearch-api模块应当保持独立。

**3、（谨慎）非必须情况，禁止在elasticsearch-api模块中添加依赖，这会影响其他模块的构建效率。**

****

### elasticsearch模块
