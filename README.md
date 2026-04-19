# 3D RoPE Example
以Diffsynth中wan_video中dit的输入q,k,v为例，具体解释3D RoPE的计算过程。

不涉及相关理论，主要聚焦于计算时position_embedding张量的变化过程。

## 输入
以1.3B的wan_video_dit微调为例，假设输入video为25帧，分辨率576x1024。

input: (B, 3, 25, 576, 1024)

wan_vae: (B, 3, 1 + (F-1)//4, H//8, W//8) -> (B, C, _f, _h//2, _w//2): (B, C, 7, 64, 128)

patch size (1, 2, 2): (B, C, _f, _h//2, _w//2) -> (B, c, f, h, w): (B, 1536, 7, 36, 64)

rearrange: (B, (f*h*w), c) -> (B, 16128, 1536)

(B, 16128, 1536)是示例中模拟q,k的输入形状(RoPE中v不参与apply_rope操作)。

## 参考资料
感谢各位大神的分享，让我能够理解3D RoPE的计算过程。

[Transformer升级之路：1、Sinusoidal位置编码追根溯源](https://spaces.ac.cn/archives/8231)

[Transformer升级之路：2、博采众长的旋转式位置编码](https://spaces.ac.cn/archives/8265)

[从浅到深入门旋转位置编码](https://zhuanlan.zhihu.com/p/13023539180/)

[Wan2.1视频3D RoPE代码解析](https://zhuanlan.zhihu.com/p/1913531575980787412)

[diffsynth官方代码](https://github.com/modelscope/DiffSynth-Studio)