<template>
  <div class="wrapper">
    <!-- LEFT PANEL -->
    <div class="left">
      <div class="content">
        <div class="logo">
          <div class="icon">🤖</div>
          <span>BotFlow</span>
        </div>

        <h1>
          Deploy AI assistants that convert visitors into customers
        </h1>

        <p>
          Create intelligent chatbots for your website in minutes. Capture leads,
          answer questions, and provide 24/7 support.
        </p>

        <div class="stats">
          <div>
            <h3>10K+</h3>
            <span>Active Bots</span>
          </div>
          <div>
            <h3>5M+</h3>
            <span>Conversations</span>
          </div>
          <div>
            <h3>98%</h3>
            <span>Satisfaction</span>
          </div>
        </div>
      </div>
    </div>

    <!-- RIGHT PANEL -->
    <div class="right">
      <div class="card">
        <h2>Welcome back</h2>
        <p class="subtitle">
          Enter your credentials to access your dashboard
        </p>

        <form @submit.prevent="handleLogin">
          <div class="field">
            <label>Email</label>
            <input v-model="email" type="email" placeholder="name@company.com" />
          </div>

          <div class="field">
            <label>Password</label>
            <input v-model="password" type="password" placeholder="Enter your password" />
          </div>

          <button class="btn">→ Sign in</button>
        </form>

        <p class="footer">
          Don't have an account? <a href="#">Sign up</a>
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const email = ref('')
const password = ref('')

const handleLogin = () => {
  console.log(email.value, password.value)
}


</script>

<style scoped>


</style>
