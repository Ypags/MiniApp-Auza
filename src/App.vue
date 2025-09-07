<template>
	<div id="app">
		<router-view />
	</div>
</template>

<script setup>
import { onMounted } from 'vue'

onMounted(() => {
	// Инициализация Telegram WebApp
	if (window.Telegram?.WebApp) {
		const tg = window.Telegram.WebApp
		tg.ready()
		tg.expand()

		// Настройка темы
		document.body.style.setProperty('--tg-theme-bg-color', tg.themeParams.bg_color || '#ffffff')
		document.body.style.setProperty('--tg-theme-text-color', tg.themeParams.text_color || '#000000')
		document.body.style.setProperty('--tg-theme-hint-color', tg.themeParams.hint_color || '#999999')
		document.body.style.setProperty('--tg-theme-button-color', tg.themeParams.button_color || '#2481cc')
		document.body.style.setProperty('--tg-theme-button-text-color', tg.themeParams.button_text_color || '#ffffff')
		document.body.style.setProperty('--tg-theme-secondary-bg-color', tg.themeParams.secondary_bg_color || '#f1f1f1')
	}
})
</script>
