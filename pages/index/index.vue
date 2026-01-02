<template>
	<view class="home-container">
		<CustomNav>
			<template #default="slotProps">
				<view class="slot-container">
					<!-- 左侧标题 -->
					<view class="nav-left" :style="{ height: slotProps.menuHeight + 'rpx' }">我是前端</view>

					<!-- 右侧搜索框 -->
					<view class="nav-search">
						<input
							class="nav-search-input"
							:style="inputStyle(slotProps.menuHeight)"
							type="text"
							placeholder="请搜索"
							placeholder-class="placClass"
						/>
					</view>
				</view>
			</template>
		</CustomNav>

		<view class="content">
			<image class="logo" src="/static/logo.png" />
			<text class="title">{{ title }}</text>
		</view>
	</view>
</template>

<script setup>
import { ref } from 'vue';

const title = ref('Hello');

/**
 * 计算输入框样式
 */
const inputStyle = (menuHeight) => ({
	height: `${menuHeight}rpx`
});
</script>

<style scoped lang="scss">
.home-container {
	width: 100%;
	min-height: 100vh;

	.content {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		padding-top: 200rpx;

		.logo {
			width: 200rpx;
			height: 200rpx;
			margin-bottom: 50rpx;
		}

		.title {
			font-size: 36rpx;
			color: #8f8f94;
		}
	}

	// 插槽容器
	.slot-container {
		display: flex;
		align-items: center;
		flex: 1;
		width: 100%;

		// 左侧标题
		.nav-left {
			display: flex;
			align-items: center;
			font-size: 32rpx;
			font-weight: 600;
			color: var(--nav-text-color);
			margin-right: 20rpx;
			white-space: nowrap;
			line-height: 1;
			flex-shrink: 0;
		}

		// 右侧搜索框
		.nav-search {
			display: flex;
			align-items: center;
			flex: 1;
			margin-right: var(--menu-right-space-rpx);

			.nav-search-input {
				border-radius: 15rpx;
				padding: 0 30rpx;
				background-color: var(--nav-input-bg);
				box-sizing: border-box;
				font-size: 26rpx;
				color: rgba(255, 255, 255, 0.9);
				border: 1px solid rgba(255, 255, 255, 0.15);
				flex: 1;
				min-width: 0;
			}

			.placClass {
				font-size: 26rpx;
				color: var(--nav-input-placeholder);
			}
		}
	}
}
</style>
