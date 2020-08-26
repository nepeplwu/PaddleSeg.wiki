# 思考
## 配置文件使用什么类型的格式？
> * python
>
> **优点**：语法更强大，而且可以与代码无缝融合
>
> **缺点**：与旧版本不一致，与Clas、Det、OCR不一致
>
> * yaml
>
> **优点**：
>
> **缺点**：语法受限

## 如何配置一个模型
> * 通过一个名字配置，如`ocrnet_hrnetw18`
> **优点**：没有协议约束，可以实现任意组网，并且代码层次比较清晰（以mmseg为例子，查看一个网络结构需要对他们代码非常熟悉，并且多次跳转）
> **缺点**：当backbone大量增加时，具备很多的实现成本，用户无法快速尝试不同组合
>
> * 设置一套完整的协议，分离开`EncoderDecoder`、`Head`、Backbone
> **优点**：符合定义的结构可以快速拓展
> **缺点**：不够灵活

## loss的计算逻辑是否应该从模型中抽离

## 哪些参数应该放置在配置中，哪些不应该放
1. 影响模型效果的参数应该放在配置中，如`batch_size`、`iters`等，但允许在训练脚本中进行干预
2. 环境参数和训练配置不应该在配置中，如`num_workers`、`use_vdl`、`log_interval`、`save_dir`等等

<br>
<br>
<br>
<br>

# 基本思路
1. PaddleSeg支持Model/Dataset/Loss/Transform等组件，新增组件需要使用修饰器进行添加
2. 解析config文件时，当遇到dict类型的数据，以dict中的type关键字作为组件的名字进行查找，其他的关键字作为参数传递给组件
```python
@Model.add_component
class OCRNet(fluid.dygraph.Layer):
    def __init__(self, num_classes, pretrained=None, aux_loss_weight=0.4):
        ...
```

```
model = dict(
    type='OCRNet',
    pretrained='https://xxxxx'
    aux_loss_weight=0.5
)
```

<br>
<br>
<br>
<br>

# 示例
```python
batch_size = 2
iters = 40000

dataset = dict(
    type='CityScapes',
    dataset_root='dataset/cityscapes',
    train=dict(
        transforms=[
            dict(type='RandomHorizontalFlip', prob=0.5),
            dict(type='ResizeStepScaling', min_scale_factor=0.5, max_scale_factor=2.0, scale_step_size=0.25),
            dict(type='RandomPaddingCrop', crop_size=(1024, 512)),
            dict(type='Normalize')
        ]),
    val=dict(transforms=[
            dict(type='Normalize')
        ])
)

model = dict(
    type='ocrnet_hrnetw18',
    num_classes=19,
    pretraind='https://paddleseg.bj.bcebos.com/models/hrnetw18_imagenet.tar.gz',
    in_channels=270
)

optimizer = dict(
    type='sgd',
    learning_rate=dict(
        learning_rate=0.01,
        type='poly',
        power=0.9
)

loss = dict(
    type='CrossEntroyLoss',
)
```

<br>
<br>
<br>
<br>

# 使用方式

```python
python paddleseg/train.py --config xxxxxxxxxxx.py
```