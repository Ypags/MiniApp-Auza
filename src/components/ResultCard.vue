<template>
	<div class="result-card">
		<h2 v-if="dataType === 'request'">Заявка отправлена</h2>
		<h2 v-else>Вопрос отправлен</h2>

		<div v-if="dataType === 'request'" class="result-content">
			<div class="result-item">
				<strong>Цель:</strong>
				<p>{{ data.goal }}</p>
			</div>
			<div class="result-item">
				<strong>Срок:</strong>
				<p>{{ data.deadline }}</p>
			</div>
			<div class="result-item">
				<strong>Бюджет:</strong>
				<p>{{ data.budget }}</p>
			</div>
			<div class="result-item">
				<strong>Контакт:</strong>
				<p>{{ data.contact }}</p>
			</div>
		</div>

		<div v-else class="result-content">
			<div class="result-item">
				<strong>Вопрос:</strong>
				<p>{{ data.question }}</p>
			</div>
		</div>

		<button @click="goHome" class="btn btn-secondary">Назад в меню</button>
	</div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const data = ref({})
const dataType = ref('')

onMounted(() => {
	dataType.value = localStorage.getItem('dataType') || ''

	if (dataType.value === 'request') {
		const requestData = localStorage.getItem('requestData')
		if (requestData) {
			data.value = JSON.parse(requestData)
		}
	} else if (dataType.value === 'question') {
		const questionData = localStorage.getItem('questionData')
		if (questionData) {
			data.value = JSON.parse(questionData)
		}
	}
})

const goHome = () => {
	// Очищаем данные из localStorage
	localStorage.removeItem('requestData')
	localStorage.removeItem('questionData')
	localStorage.removeItem('dataType')
	router.push('/')
}
</script>
