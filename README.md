## 低空道路车辆行人目标检测数据集（9类）
|项目|详情|
| ---- | ---- |
|任务类型|目标检测|
|图片总量|1129张|
|类别总数|9类|

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/c9d0991d5e6240bc892b1379bbc26f2c.png)
|类别索引|识别类别名称|
| ---- | ---- |
|0|卡车|
|1|公交车|
|2|自行车|
|3|摩托车|
|4|行人|
|5|轿车|
|6|自动三轮车|
|7|电动三轮车|
|8|其他道路目标|

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/82ff4ad128364d8f90a45c2d83a5dbb4.png)
### 数据集简介
低空道路车辆行人目标检测数据集，包含1129张航拍道路实拍图像，共9类道路交通目标。采用高空俯视视角采集，覆盖乡村道路、林间小路等多种户外路况场景，包含各类机动车、非机动车与行人目标。适合低空交通巡检、无人机道路目标识别、智能交通视觉算法训练。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9a4d08de04794590988e0667631ba7a7.png)

### YOLO配置文件（纯中文类别）
```yaml
path: ./dataset
train: images/train
val: images/val
test: images/test

names:
  0: 卡车
  1: 公交车
  2: 自行车
  3: 摩托车
  4: 行人
  5: 轿车
  6: 自动三轮车
  7: 电动三轮车
  8: 其他道路目标
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/5c343c4b56b74388acece209de0eb4c7.png)
### YOLO训练代码示例
```python
from ultralytics import YOLO

# 加载模型
model = YOLO("yolo11n.pt")

# 开始训练
results = model.train(
    data="dataset.yaml",
    epochs=200,
    imgsz=640,
    batch=16,
    device=0
)
```
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/4f4a09a0b2a246fb98ec07e21d20c6c1.png)

#航拍交通目标检测 #无人机道路巡检 #YOLO目标检测 #低空感知数据集 #计算机视觉数据集
