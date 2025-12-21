# Fan Con

这是一个新创建的项目。

## 项目结构

- `src/` - 源代码目录
- `tests/` - 测试文件目录
- `docs/` - 文档目录

## 开始使用

1. 克隆仓库
2. 安装依赖
3. 运行项目

## 许可证

MIT

📁 主要文件中的函数

  src/config.py - 预定义波形函数

  - 8个数学函数：simple_wave, radial_wave, gaussian_wave_packet, standing_wave, spiral_wave, interference_pattern, soliton, your_function

  src/dynamic_surface.py - 动态表面类 DynamicSurface

  - 10个方法：evaluate_surface, get_time_series_at_point, plot_surface_at_time, plot_time_series, interactive_surface_with_slider, create_animation等

  src/point_analyzer.py - 点分析器类 PointAnalyzer

  - 7个方法：add_point, analyze_points, plot_multiple_points, plot_heatmap, create_composite_plot, export_data等

  dynamic_surface_grid.py - 动态表面网格类 DynamicSurfaceGrid

  - 12个函数：包括多种数学函数（波纹、干涉、高斯脉冲、线性/径向梯度、螺旋波等）
  - 6个方法：calculate_z_values, get_point_time_series, plot_surface, animate_surface等   

  src/main.py - 主程序

  - 4个函数：analyze_your_function, interactive_mode, demo_mode, main

  src/interactive_demo.py - 交互演示

  - 2个函数：demo_interactive_slider, complex_wave_surface

  其他演示文件

  - gradient_examples.py - 4个函数
  - demo_all_functions.py - 3个函数
  - grid_example.py - 2个函数

  这些函数主要涵盖了：
  1. 数学函数 - 生成各种波形和动态表面
  2. 可视化功能 - 绘制3D表面、时间序列、动画
  3. 分析工具 - 点分析、梯度分析
  4. 交互功能 - 滑块控制、实时更新