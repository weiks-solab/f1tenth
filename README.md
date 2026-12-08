# F1TENTH ROS 2

F1TENTH autonomous racing project focusing on localization,
trajectory planning, sensor fusion, and autonomous overtaking.

## ROS 2 Humble 實車超車節點

分支提供五個即時執行節點、同步至 `f1tenth_benchmarks` `9b24294` 的超車規劃與加權成本選路核心、前車等速位置輸入模式（`point_fixed_speed`）、Jetson 運行提速設定、兩套離線地圖資產與既有 Pure Pursuit 的局部軌跡模式。車上建置、啟動參數、架構圖、topic 欄位、驗證數據與待確認的接線列在[實車超車技術說明](src/overtaking_ros2/README.md)。

## SLAM 與 Pure Pursuit 架構圖

<img width="2004" height="3328" alt="ROS 2 SLAM 與 Pure Pursuit 架構圖" src="https://github.com/user-attachments/assets/bff2e467-73cd-40f3-934f-911c4f6d9f83" />
