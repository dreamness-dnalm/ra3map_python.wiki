# Width / Height / Border
新建地图时, 会指定一些参数:  

这里的几个参数分别为:  
● playable width 可游玩区域宽度    
● playable height 可游玩区域高度  
● border
地图实际的宽度和高度:  
● width = playable width + 2 * border  
● height = playable height + 2 * border  
虽然新建地图的时候设定的是可游玩区域, 但在制图时, 需要考虑实际的宽高  

# 两种坐标系  
如建立了一个 可游玩区域200x300, 边界为20, 整体的宽高为240x340  
大部分情况  
将地图分割成240x340个正方形区域, 原点为左下角  
如坐标(20, 30), 这里的x, y都是整形, 从0开始,  
比如当前地图, x的取值范围是[0, 239], y的取值范围是[0, 339]  
单位对象(object)和路径点(waypoint)  
在此坐标系内, 将前者坐标系放大了10倍, 代表了地图中的具体某个位置, x.y可以为浮点型  
原点(0,0)为可游玩区域的左下角  
因此, 在本地图中, x的取值为[-200.0, 2200.0], y的取值为[-200.0, 3200.0]  
![image2](https://github.com/user-attachments/assets/7f1a43c5-0dd8-4995-bcc6-c0091586e854)

具体取值, 可以参考地编中的坐标来理解  
![image1](https://github.com/user-attachments/assets/a9f53643-eea2-4d18-ae29-c17d7c5d06ff)

