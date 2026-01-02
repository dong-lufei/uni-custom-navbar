<script setup>
import { onLaunch } from '@dcloudio/uni-app';

/**
 * 应用启动时初始化导航栏配置
 * 计算状态栏、胶囊按钮等相关尺寸并存储到全局
 */
onLaunch(() => {
	initNavConfig();
});

/**
 * 初始化导航栏配置
 * 获取系统窗口信息和胶囊按钮信息，计算导航栏各部分尺寸
 */
const initNavConfig = () => {
	// 获取窗口信息和胶囊按钮信息
	const windowInfo = uni.getWindowInfo();
	const menuButtonInfo = uni.getMenuButtonBoundingClientRect();

	const { statusBarHeight, screenWidth, windowHeight } = windowInfo;
	const { top: menuTop, height: menuHeight, width: menuWidth, left: menuLeft } = menuButtonInfo;

	// 导航内容区域高度 = 胶囊高度 + (胶囊上边界 - 状态栏高度) × 2
	// 这样包含胶囊按钮的上下边距,让内容更合理适配
	const navContentHeight = menuHeight + (menuTop - statusBarHeight) * 2;

	// 导航栏总高度 = 状态栏高度 + 导航内容高度
	const navTotalHeight = statusBarHeight + navContentHeight;

	// 胶囊区域右侧空间 = 屏幕宽度 - 胶囊左边距
	const menuRightSpace = screenWidth - menuLeft;

	const navConfig = {
		statusBarHeight,      // 状态栏高度
		navContentHeight,     // 导航内容高度（含上下边距）
		menuHeight,           // 胶囊原始高度（用于input和标题）
		menuRightSpace,       // 胶囊区域右侧空间（用于nav-search的margin-right）
		navTotalHeight,       // 导航栏总高度
		menuTop,              // 胶囊顶部位置
		menuWidth,            // 胶囊宽度
		menuLeft,             // 胶囊左边距
		screenWidth,
		windowHeight
	};

	// 存储到本地，全局使用
	uni.setStorageSync('navConfig', navConfig);
};
</script>

<style>
/* 全局主题样式变量 */
page {
	/* 状态栏背景：紫蓝横向渐变 */
	--status-bar-bg-gradient: linear-gradient(90deg, #667eea 0%, #764ba2 100%);

	/* 导航栏背景：紫蓝粉立体渐变 */
	--nav-bg-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);

	/* 导航栏文字颜色 */
	--nav-text-color: #ffffff;

	/* 输入框背景：半透明白色 */
	--nav-input-bg: rgba(255, 255, 255, 0.25);

	/* 输入框占位符颜色 */
	--nav-input-placeholder: rgba(255, 255, 255, 0.6);
}
</style>
