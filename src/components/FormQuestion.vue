<template>
	<form @submit.prevent="handleSubmit" class="form">
		<div class="form-group">
			<label for="question">Ваш вопрос</label>
			<textarea id="question" v-model="formData.question" required placeholder="Задайте ваш вопрос..." rows="8"></textarea>
		</div>

		<button type="submit" class="btn btn-primary">Отправить</button>
	</form>
</template>

<script setup>
import { reactive } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const formData = reactive({
	question: '',
})

const handleSubmit = () => {
	// Сохраняем данные в localStorage для передачи в ResultView
	localStorage.setItem('questionData', JSON.stringify(formData))
	localStorage.setItem('dataType', 'question')
	router.push('/result')
}
</script>
