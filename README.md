# traverler1
A NEW LEARNER IN COMPUTER SCIENCE,I WOULD LIKE  TO SHARE MY LEARNING PROGRESS HERE
import numpy as np
import matplotlib.pyplot as plt

# 参数
a = 1              # 振幅，花瓣大小
k = 5              # 花瓣数（如果k为整数，奇数为k瓣，偶数为2k瓣）
theta = np.linspace(0, 2 * np.pi, 1000)  # 角度范围

# 玫瑰曲线公式
r = a * np.cos(k * theta)

# 极坐标转换为笛卡尔坐标
x = r * np.cos(theta)
y = r * np.sin(theta)

# 绘制
plt.figure(figsize=(6, 6))
plt.plot(x, y, color='crimson', linewidth=2)
plt.title(f'开出{k}瓣玫瑰花')
plt.axis('equal')
plt.axis('off')
plt.show()
