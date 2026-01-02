<template>
	<view class="custom-nav">
		<!-- 状态栏区域 -->
		<view class="status-bar" :style="{ height: statusBarHeight + 'rpx' }"></view>

		<!-- 导航内容区域 -->
		<view class="nav-content" :style="{ height: navContentHeight + 'rpx', '--menu-right-space-rpx': menuRightSpace + 'rpx' }">
			<!-- 默认插槽：自定义导航栏内容 -->
			<slot name="default" :menuHeight="menuHeight" :menuRightSpace="menuRightSpace"></slot>
		</view>
	</view>
</template>

<script setup>
import { ref } from 'vue';

// 导航栏配置参数
const statusBarHeight = ref(0); // 状态栏高度
const navContentHeight = ref(0); // 导航内容高度（含上下边距）
const menuHeight = ref(0); // 胶囊原始高度
const menuTop = ref(0); // 胶囊顶部位置
const menuLeft = ref(0); // 胶囊左边距
const menuRightSpace = ref(0); // 胶囊区域右侧空间

// 组件挂载时加载导航栏配置
const navConfig = uni.getStorageSync('navConfig');
if (navConfig) {
	// 将 px 转换为 rpx (设计稿宽度 750rpx)
	const ratio = 750 / (navConfig.screenWidth || 375);

	statusBarHeight.value = Math.round(navConfig.statusBarHeight * ratio);
	navContentHeight.value = Math.round(navConfig.navContentHeight * ratio);
	menuHeight.value = Math.round(navConfig.menuHeight * ratio);
	menuTop.value = Math.round(navConfig.menuTop * ratio);
	menuLeft.value = Math.round(navConfig.menuLeft * ratio);
	menuRightSpace.value = Math.round(navConfig.menuRightSpace * ratio);
}
</script>

<style scoped lang="scss">
.custom-nav {
	// 状态栏
	.status-bar {
		background: var(--status-bar-bg-gradient, transparent);
	}

	// 导航内容区域
	.nav-content {
		background: var(--nav-bg-gradient);
		display: flex;
		justify-content: flex-start;
		align-items: center;
		width: 100%;
		padding: 0 20rpx;
		box-sizing: border-box;
	}
}
</style>
