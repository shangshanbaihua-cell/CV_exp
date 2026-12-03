# 实验六：Inception网络

## 实验目的：
利用预训练的 Inception-v3 模型，通过迁移学习完成 Fashion-MNIST 十分类实验，掌握 Inception 模块的多尺度并行结构与预训练模型微调的方法。

## 实验内容：
### Inception网络

代码展示：
<img width="2560" height="1516" alt="image" src="https://github.com/user-attachments/assets/7877be16-8a60-45f5-ae8c-e8da5eaf29f7" />
<img width="2560" height="1516" alt="image" src="https://github.com/user-attachments/assets/7c3f4997-1e66-4a1d-aee9-e30207496f6c" />
<img width="2560" height="1516" alt="image" src="https://github.com/user-attachments/assets/16a713c3-5c7e-4ba0-99e2-a6cfcf2ac9d2" />
<img width="2560" height="1516" alt="image" src="https://github.com/user-attachments/assets/1b288b33-1ac2-4f09-8464-a16bb91a868b" />
<img width="2560" height="1516" alt="image" src="https://github.com/user-attachments/assets/b7e1dbfe-3ab3-43cc-8dff-da9d51f7a325" />
<img width="2560" height="1516" alt="image" src="https://github.com/user-attachments/assets/cfd18d4b-a568-417a-828d-7d231609bb70" />



结果展示：
<img width="2560" height="1516" alt="image" src="https://github.com/user-attachments/assets/52bd9ed2-8d47-4382-9e64-5f8d97ec9830" />



## 实验小结：
<p style="text-indent: 2em;">本次实验在 Fashion-MNIST 上通过迁移学习实现十分类。预训练的 Inception-v3 只把最后的 fc 层替换成 10 类输出，而输入要先从 28×28 灰度图 Resize(299) 并复制成三通道，才能送入网络；即使只取 1/100 的数据训练 10 轮，准确率也能到 78% 左右，这正是迁移学习省时省力的体现。Inception 模块用 1×1、3×3、5×5 卷积并行提取不同尺度的特征再拼接，并在每个分支前用 1×1 卷积降维控制计算量，这是我这次理解最深的部
</p>


