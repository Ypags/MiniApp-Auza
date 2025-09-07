<template>
	<form @submit.prevent="handleSubmit" class="form">
		<div class="form-group">
			<label for="goal">Цель</label>
			<input id="goal" v-model="formData.goal" type="text" required placeholder="Опишите цель заявки" />
		</div>

		<div class="form-group">
			<label for="deadline">Срок</label>
			<input id="deadline" v-model="formData.deadline" type="text" required placeholder="Укажите срок выполнения" />
		</div>

		<div class="form-group">
			<label for="budget">Бюджет</label>
			<input id="budget" v-model="formData.budget" type="text" required placeholder="Укажите бюджет" />
		</div>

		<div class="form-group">
			<label for="contact">Контакт</label>
			<input id="contact" v-model="formData.contact" type="text" required placeholder="Ваш контакт для связи" />
		</div>

		<button type="submit" class="btn btn-primary">Отправить</button>
	</form>
</template>

<script setup>
import { reactive } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const formData = reactive({
	goal: '',
	deadline: '',
	budget: '',
	contact: '',
})

const handleSubmit = () => {
	// Сохраняем данные в localStorage для передачи в ResultView
	localStorage.setItem('requestData', JSON.stringify(formData))
	localStorage.setItem('dataType', 'request')
	router.push('/result')
}
</script>
