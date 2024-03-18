# 前提
* Godot4基础-节点 场景概念
* VSCode
* C#基础语法

# 实现效果
![image](https://github.com/zhuyeaini9/godot/assets/37789892/18a0b0f2-d30f-4603-b83d-65ced009fb4c)

# 步骤
1. NInventoryPanel 基础面板
2. NInventory 背包UI
3. NItem 简单物品
4. NInventoryPanel 处理鼠标点击事件 物品拖放
   * 监听gui事件
   * 存放当前拖动的物品到特定Group
   * 改变当前拖动物品的ZIndex，以便显示在前面
   * 物品到新位置
5. NInventoryPanel 交换物品
6. 物品整理
7. 背包分页
8. NWeaponInventoryPanel 只接受武器类型的物品
9. 物品属性文本定制显示

# 代码
https://gitee.com/yezhuhong/godot

# 其他
有问题可在评论区留言，也可加V:zhuyeaini9 进群讨论。




