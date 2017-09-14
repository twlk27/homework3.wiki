* 含义：Least Recently Used
* 问题定义： [LRU Cache - LeetCode](https://leetcode.com/problems/lru-cache/description/)

## 原理
1） 利用 hashMap 和 双向列表

	* hashMap，按 <k, v> 存放数据，查找效率是 O(1)
	* 双向列表
		* 每个节点存 {k, prev, next} 信息
		* HEAD 和 TAIL 指向头尾两个节点
		* HEAD 是最近访问的k, TAIL是很久没访问的k

2） 效率分析
1. 如果新增一条记录k，则将其插在列表头部
	* 由于有 HEAD 引用，所以 插入操作是 O(1)
2. 如果读取一条记录k，则将其移动到列表头部
	* 移动就是 查找 + 删除 + 新增 操作
	* 查找 k 所在节点的操作是 O(n) 
	* 链表的删除操作是 O(1)
	* 新增操作是 O(1)
3. 如果数据区溢出，则删除列表尾部的数据
	* 由于有 TAIL 引用，所以 删除操作是 O(1)

3）优化 链表的查询操作 O(n) -> O(1)
* 如果访问的节点90%是最近的，那么 查询操作就很短，只需遍历链表的头几个节点
* 或者将 双向链表的结构 改为 hashMap， 直接将查询操作优化为O(1)，如图

![925ff923-4fd5-414b-ba29-31155e0ba8db](https://user-images.githubusercontent.com/28777611/30442097-fce9d428-99ad-11e7-931c-352f9fd9b087.png)