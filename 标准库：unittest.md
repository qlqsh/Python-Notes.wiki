单元测试库。

# 常用方法
* `self.assertEqual()` 测试相等。
* `self.assertIsNotNone()` 测试内容是否是 None 。
* `setUp(self):...` 每个测试的开始都会运行一次。
* `tearDown(self):...` 每个测试的结束都会运行一次。
* `setUpClass(self):...` 仅在类的初始化阶段运行一次。
