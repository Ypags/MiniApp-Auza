<template>
	<div class="home-view">
		<h1>Добро пожаловать!</h1>
		<p>Выберите действие:</p>

		<div class="button-group">
			<button @click="goToRequest" class="btn btn-primary btn-large">Создать заявку</button>

			<button @click="goToQuestion" class="btn btn-secondary btn-large">Задать вопрос</button>
		</div>
	</div>
</template>

<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()

const goToRequest = () => {
	router.push('/request')
}

const goToQuestion = () => {
	router.push('/question')
}
</script>
