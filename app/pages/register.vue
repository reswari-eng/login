
<template>
  <div class="register-container">
    <h1>Create Account</h1>

    <form @submit.prevent="registerUser">

      <input 
        type="text"
        v-model="name"
        placeholder="Enter Full Name"
        required
      />

      <input 
        type="email"
        v-model="email"
        placeholder="Enter Email"
        required
      />

      <input 
        type="password"
        v-model="password"
        placeholder="Enter Password"
        required
      />

      <button type="submit">Register</button>
    </form>

    <p>
      Already have an account?
      <NuxtLink to="/login">Login Here</NuxtLink>
    </p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const name = ref('')
const email = ref('')
const password = ref('')

function registerUser() {
  if (!name.value || !email.value || !password.value) {
    alert("Please fill all fields")
    return
  }

  const cust=
  {
   name:name.value,
   email:email.value,
   password:password.value
  };
 localStorage.setItem("loggedUser", JSON.stringify(cust));
console.log( localStorage.getItem("loggedUser"));

  alert(`Registered Successfully!\nName: ${name.value}\nEmail: ${email.value}`)
}
</script>

<style scoped>
.register-container {
  max-width: 420px;
  margin: 80px auto;
  padding: 25px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
  border-radius: 10px;
  text-align: center;
}

input, button {
  width: 100%;
  padding: 12px;
  margin: 12px 0;
  border-radius: 6px;
  border: 1px solid #ccc;
}

button {
  background: #28a745;
  color: white;
  cursor: pointer;
  border: none;
  font-size: 16px;
}

button:hover {
  background: #218838;
}
</style>

