<template>
  <div class="container">
    <div class="registration modal-container">
      <div class="modal-content">
        <img class="logo" style="width: 6vw; left: 3vw; top:2vw" src="/ITunes_Festival_logo.png" alt="FESTIVAL">
        <h1 class="form-title">Регистрация на фестиваль</h1>
        <form name="regForm" @submit.prevent="submit">
          <!-- Поле ФИО -->
          <div class="form-group">
            <label class="input-label">ФИО <span class="required">*</span></label>
            <input 
              class="form-input" 
              type="text" 
              placeholder="Иванов Иван Иванович" 
              v-model="form.fullName" 
              @input="handleFieldChange('fullName')"
              @blur="validateFullName"
              :class="{ 'error-border': errors.fullName && touched.fullName }"
              required
            >
            <div class="error-message" v-if="errors.fullName && touched.fullName">
              {{ errors.fullName }}
            </div>
          </div>

          <!-- Поле Email -->
          <div class="form-group">
            <label class="input-label">Email <span class="required">*</span></label>
            <input 
              class="form-input" 
              type="email" 
              placeholder="example@mail.com" 
              v-model="form.email" 
              @input="handleFieldChange('email')"
              @blur="validateEmail"
              :class="{ 'error-border': errors.email && touched.email }"
              required
            >
            <div class="error-message" v-if="errors.email && touched.email">
              {{ errors.email }}
            </div>
          </div>

          <!-- Поле Телефон -->
          <div class="form-group">
            <label class="input-label">Номер телефона <span class="required">*</span></label>
            <input 
              class="form-input" 
              type="tel" 
              placeholder="+7 (999) 999-99-99" 
              v-model="form.phone" 
              @input="handleFieldChange('phone')"
              @blur="formatAndValidatePhone"
              :class="{ 'error-border': errors.phone && touched.phone }"
              required
            >
            <div class="error-message" v-if="errors.phone && touched.phone">
              {{ errors.phone }}
            </div>
          </div>

          <!-- Поле Дата рождения -->
          <div class="form-group">
            <label class="input-label">Дата рождения <span class="required">*</span></label>
            <input 
              class="form-input" 
              type="text" 
              placeholder="ДД.ММ.ГГГГ" 
              v-model="form.birthDate" 
              @input="handleFieldChange('birthDate')"
              @blur="validateBirthDate"
              :class="{ 'error-border': errors.birthDate && touched.birthDate }"
              required
            >
            <div class="error-message" v-if="errors.birthDate && touched.birthDate">
              {{ errors.birthDate }}
            </div>
          </div>

          <!-- Кнопка отправки -->
          <button class="submit-btn" type="submit">
            {{'Зарегистрироваться'}}
          </button>
        </form>
      </div>
    </div>
    <img class="logo" style="width: 6vw; right: 3vw; bottom: 2vw" src="/ITunes_Festival_logo2.png" alt="FESTIVAL">
  </div>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
  fullName: '',
  email: '',
  phone: '',
  birthDate: ''
})

const errors = ref({
  fullName: '',
  email: '',
  phone: '',
  birthDate: ''
})

const touched = ref({
  fullName: false,
  email: false,
  phone: false,
  birthDate: false
})

const isSubmitting = ref(false)
const RegUsers = ref([])
const loadUsers = () => {
  RegUsers.value.push(localStorage.getItem("Registrated users"))
} 
loadUsers()

// Валидация ФИО
const validateFullName = () => {
  const value = form.value.fullName.trim()
  
  if (!value) {
    errors.value.fullName = 'Обязательное поле'
    return false
  }
  
  if (value.length < 3) {
    errors.value.fullName = 'Минимум 3 символа'
    return false
  }
  
  if (!/^[а-яА-ЯёЁ\s-]+$/.test(value)) {
    errors.value.fullName = 'Только кириллица, пробелы и дефисы'
    return false
  }
  
  errors.value.fullName = ''
  return true
}

// Валидация email
const validateEmail = () => {
  const value = form.value.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  
  if (!value) {
    errors.value.email = 'Обязательное поле'
    return false
  }
  
  if (!emailRegex.test(value)) {
    errors.value.email = 'Некорректный email'
    return false
  }
  
  // Дополнительная проверка домена
  const domain = value.split('@')[1]
  if (!/^[a-z0-9.-]+\.[a-z]{2,}$/i.test(domain)) {
    errors.value.email = 'Некорректный домен'
    return false
  }
  
  errors.value.email = ''
  return true
}

// Форматирование и валидация телефона
const formatAndValidatePhone = () => {
  let phone = form.value.phone.replace(/\D/g, '')
  
  // Форматирование
  if (phone.length > 0) {
    phone = phone.match(/(\d{0,1})(\d{0,3})(\d{0,3})(\d{0,2})(\d{0,2})/)
    form.value.phone = '+7' 
      + (phone[2] ? ' (' + phone[2] : '') 
      + (phone[3] ? ') ' + phone[3] : '') 
      + (phone[4] ? '-' + phone[4] : '') 
      + (phone[5] ? '-' + phone[5] : '')
  }
  
  // Валидация
  if (!form.value.phone) {
    errors.value.phone = 'Обязательное поле'
    return false
  }
  
  const cleanPhone = form.value.phone.replace(/\D/g, '')
  if (cleanPhone.length !== 11) {
    errors.value.phone = 'Номер должен содержать 11 цифр'
    return false
  }
  
  if (!/^\+7 \(\d{3}\) \d{3}-\d{2}-\d{2}$/.test(form.value.phone)) {
    errors.value.phone = 'Формат: +7 (XXX) XXX-XX-XX'
    return false
  }
  
  errors.value.phone = ''
  return true
}

// Валидация даты рождения
const validateBirthDate = () => {
  const value = form.value.birthDate.trim()
  
  if (!value) {
    errors.value.birthDate = 'Обязательное поле'
    return false
  }
  
  // Проверка формата
  if (!/^\d{2}\.\d{2}\.\d{4}$/.test(value)) {
    errors.value.birthDate = 'Формат: ДД.ММ.ГГГГ'
    return false
  }
  
  // Разбор даты
  const [day, month, year] = value.split('.').map(Number)
  const date = new Date(year, month - 1, day)
  
  // Проверка корректности даты
  if (
    date.getFullYear() !== year ||
    date.getMonth() !== month - 1 ||
    date.getDate() !== day
  ) {
    errors.value.birthDate = 'Некорректная дата'
    return false
  }
  
  // Проверка возраста (минимум 12 лет)
  const today = new Date()
  const minAgeDate = new Date(
    today.getFullYear() - 12,
    today.getMonth(),
    today.getDate()
  )
  
  if (date > minAgeDate) {
    errors.value.birthDate = 'Минимальный возраст - 12 лет'
    return false
  }
  
  // Проверка на будущую дату
  if (date > today) {
    errors.value.birthDate = 'Дата не может быть в будущем'
    return false
  }
  
  errors.value.birthDate = ''
  return true
}

// Общая валидация формы
const validateForm = () => {
  const isNameValid = validateFullName()
  const isEmailValid = validateEmail()
  const isPhoneValid = formatAndValidatePhone()
  const isBirthDateValid = validateBirthDate()
  
  return isNameValid && isEmailValid && isPhoneValid && isBirthDateValid
}

// Обработчик отправки формы
const submit = async () => {
  // Помечаем все поля как "тронутые" для показа ошибок
  Object.keys(touched.value).forEach(key => {
    touched.value[key] = true
  })
  
  if (!validateForm()) {
    console.log('Форма содержит ошибки')
    return
  }

  isSubmitting.value = true
  
  try {
    console.log('Форма валидна, отправка:', form.value)
    // Здесь можно добавить вызов API
    form.value.id = Date.now()
    RegUsers.value.push(JSON.stringify(form.value))
    localStorage.setItem('Registrated users', RegUsers.value)
    
    // Показываем сообщение об успехе
    alert('Регистрация прошла успешно!')
    
    // Сбрасываем форму
    resetForm()
  } catch (error) {
    console.error('Ошибка регистрации:', error)
    alert('Произошла ошибка при регистрации')
  } finally {
    isSubmitting.value = false
    //window.location.href = ".."
  }
}

// Обработчики изменения полей
const handleFieldChange = (field) => {
  touched.value[field] = true
  switch (field) {
    case 'fullName': validateFullName(); break
    case 'email': validateEmail(); break
    case 'phone': formatAndValidatePhone(); break
    case 'birthDate': validateBirthDate(); break
  }
}

// Сброс формы
const resetForm = () => {
  form.value = {
    fullName: '',
    email: '',
    phone: '',
    birthDate: ''
  }
  errors.value = {
    fullName: '',
    email: '',
    phone: '',
    birthDate: ''
  }
  touched.value = {
    fullName: false,
    email: false,
    phone: false,
    birthDate: false
  }
}
</script>

<style scoped>
@import '@/assets/main.css';
.container {
  font-family: 'Arial', sans-serif;
  background:
  linear-gradient(-20deg, #220a27, #0ebddc, #8a06aa,  #8a06aa, #4f145e, #1f0f23);
}

.logo {
  position: absolute;
}

.modal-container {
  max-width: 65vw;
  height: 100vh;
  margin: 0;
  padding: 30px;
  background: #ffffff;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  border-right: 20px solid #0057FF;
  box-shadow: 0px 0px 20px 5px rgb(32, 3, 3);;
}

.modal-content {
  width: 35vw;
  margin-top: 2vw;
  align-self: stretch;
  justify-self: center;
}

.form-title {
  font-size: 24px;
  color: #333;
  font-weight: 500;
  margin-bottom: 30px;
  text-align: center;
}

.form-group {
  margin-bottom: 25px;
}

.input-label {
  display: block;
  margin-bottom: 8px;
  font-size: 14px;
  color: #555;
}

.required {
  color: #ff4d4f;
}

.form-input {
  width: 100%;
  padding: 12px 15px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 16px;
  transition: border-color 0.3s;
}

.form-input:focus {
  border-color: #0057FF;
  border-width: 3px;
  outline: none;
}

.error-message {
  color: #ff4d4f;
  font-size: 15px;
  margin-top: 5px;
  height: 18px;
}

.submit-btn {
  width: 100%;
  padding: 15px;
  background-color: #0057FF;
  color: white;
  border: none;
  border-radius: 2vw;
  font-size: 16px;
  cursor: pointer;
  transition: background-color 0.3s;
  margin-top: 20px;
}

.submit-btn:hover {
  background-color: #0000ff;
}

/* Адаптивность */
@media (max-width: 600px) {
  .modal-container {
    padding: 20px;
    margin: 20px;
  }
  
  .form-title {
    font-size: 20px;
  }
  
  .form-input {
    padding: 10px 12px;
  }
  
  .submit-btn {
    padding: 12px;
  }
}
</style>