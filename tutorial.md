> 教程 Tutorial

## 1. 简介 Introduction

## 2. 概念 Concept

- **零件 Element**：最基础的结构件。
  - **结构件（件）Piece**：组成外壳结构的零件。
    - **基础件 Basic Piece**：最基础的结构件。
      - [方块 Square Block](#)
      - 连接件 Connect Piece
        - [角连 Angle Connector](#)
        - [平连 Flat Connector](#)
        - [三连 Three Way Connector](#)
        - [四连 Four Way Connector](#)
      - [收片 End Piece](#)
    - **扩展块 Extend Block**：用来进行功能扩展的，基于方块的变化块。
      - [支撑件 Foothold](#)
      - [Micro USB](#)
    - **组合块 Combine Block**：在多个基础件、扩展块组合的基础之上，变化而形成的单体结构件。
      - [1602 液晶窗 1602 LCD window](#)
  - **标准板（板）Board**：大小遵循模数的电路板。
  - **模块（块）Module**：大小不遵循模数的电路板。
  - **单元 Unit**：结构件与模块、标准板的组合成的，具有特定功能的零件。
  - **面板 Panel**：大小遵循模数的板材，用作设备的面板等
  - **附件 Accessory**：其他零件，如：机内连接线等
- **套件 Kit**：可以组装成特定成品的零件以及云服务的组合。
- **成品 End Product**：组装完成的套件。

## 3. 最佳实践 Best Practice

## 4. 技巧 Skill

### 4.1. 固定 PCB

#### 4.1.1. 标准位置

#### 4.1.2. 多层

#### 4.1.3. 用三连固定标准板

#### 4.1.4. 紧贴

#### 4.1.5. 外露

### 4.2. 板与板的连接

- 连接件的脚距为 2.54mm。
- 板侧设置圆孔排座。
- 板与板之间通过 2.54mm 间距单芯硬排线连接。

### 4.3. 处理输出输入

#### 4.3.1. 扩展件

#### 4.3.2. 外露 PCB

#### 4.3.3. 适配板（电脑主板）

#### 4.3.4. 指示灯

#### 4.3.5. 触摸

## 5. 壳体加固

## 6. 标识 Identification

### 6.1. 型号 Model Number

- 结构件 piece：P-xx；
- 标准板 board：B-xx；
- 模块 module：M-xx；
- 单元 unit：U-xx；
- 面板 panel：N-xx；
- 附件 accessory：A-xx；
- `x` 为数字，位数按需要增加，但至少 2 位；
- `x` 不足 2 位时，左侧补 `0`，如：`A-01`、`P-02`；
- 型号中的字母不区分大小写；

### 6.2. 版本 Version

- 在型号后增加字母代表版本，如：`B-01A`；

## 7. FAQ
