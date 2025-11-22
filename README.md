# big_screen
数据大屏可视化（高校就业率主题）

# 功能

便利性工具, 结构简单, 直接传数据就可以实现数据大屏

# 安装

```
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple flask
```

# 运行

```
cd big_screen;
python app.py;
```

* 高校就业率数据大屏（默认） http://127.0.0.1:5000/

* 4600 万企业数据大屏可视化 http://127.0.0.1:5000/corp

* 高校就业率数据大屏（/job 路由） http://127.0.0.1:5000/job

# 交互

* 鼠标移入柱状图/地图散点高亮
* 点击显示提示面板（左下角）含名称与就业率

# 示例

![image](https://github.com/TurboWay/imgstore/blob/master/bigscreen/corp.jpg)

# 使用

- 1、默认首页加载 `JobData`，可通过 `job.json` 按 `SourceDataDemo` 格式自定义高校就业率数据
- 2、也可以编辑 `data.py` 中的 `SourceData`/`JobData` 或新增类，并在 `app.py` 增加路由
- 3、运行 python app.py 查看数据变更后的效果

# 参考

> https://gitee.com/lvyeyou/DaShuJuZhiDaPingZhanShi
