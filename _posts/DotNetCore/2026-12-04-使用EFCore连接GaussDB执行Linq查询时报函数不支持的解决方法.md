---
layout: post
title: 使用EFCore连接GaussDB执行Linq查询时报函数不支持的解决方法
categories: DotNetCore
tags: [DotNetCore, GaussDB, PostgreSql, EFCore, ABP]
---

### 问题

使用EFCore连接GaussDB数据库，执行查询时，报错如下：

```json
{
    "code": 500,
    "msg": "服务器内部错误！",
    "data": null,
    "error": {
        "Code": null,
        "Message": "服务器内部错误！",
        "Details": null,
        "Data": {
            "Severity": "ERROR",
            "InvariantSeverity": "ERROR",
            "SqlState": "42883",
            "MessageText": "function array_position(character varying[], unknown) does not exist",
            "Hint": "No function matches the given name and argument types. You might need to add explicit type casts.",
            "Position": 194,
            "ColumnName": "0",
            "DataTypeName": "BACKEND"
        },
        "ValidationErrors": null
    }
}
```

对应的代码类似如下：

```c#
var names = new string[] { "zhangsan", "lisi", };
var query_detail = await GetOrdDtlQuery(input.IsHistory);
query_detail = query_detail
    .WhereIf(names.Length > 0, x => names.Contains(x.Name));
var detailIds = await AsyncExecuter.ToListAsync(query_detail.Select(x => x.Id).Distinct());
```



### 解决方案

添加服务时，使用 `UseRedshift`方法进行配置：

```c#
Configure<AbpDbContextOptions>(options =>
{
    options.UseMySQL<StorageDbContext>();
    options.UseNpgsql<HistoryStorageDbContext>(options =>
    {
        options.UseRedshift(true);
    });
});
```



### 参考资料

1. [C#使用PostgreSQL及其衍生产品GaussDB时（Npgsql.EntityFrameworkCore.PostgreSQL）过程中的几个问题 - 没有星星的夏季 - 博客园](https://www.cnblogs.com/shanfeng1000/p/18171685)
