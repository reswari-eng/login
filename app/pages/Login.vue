<template>
  <div class="login-container">
    <h1>Login</h1>

    <form @submit.prevent="loginUser">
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

      <button type="submit">Login</button>
    </form>

    <p>
      Not registered?
      <NuxtLink to="/register">Register Now</NuxtLink>
    </p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const email = ref('')
const password = ref('')

function loginUser() { 
    if (!email.value || !password.value) 
    { 
        alert("Please fill in all fields") 
        return 
    }
    const {email:storedEmail,password:storedPassword}=JSON.parse(localStorage.getItem("loggedUser")||{});
  

    if(!storedEmail || !storedPassword)
    {
        alert("User not exit,Please register first")
        return
    }
    //validation

    if(email.value==storedEmail && password.value==storedPassword)
    {
        alert("Successfully logged in");
    }
    else{
        alert("Inavalid username or pasword");
    }


}
        
</script>

<style scoped>
.login-container {
  max-width: 400px;
  margin: 80px auto;
  padding: 25px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
  border-radius: 8px;
  text-align: center;
}

input, button {
  width: 100%;
  padding: 10px;
  margin: 10px 0;
  border-radius: 6px;
  border: 1px solid #ccc;
}

button {
  background: #4a90e2;
  color: white;
  cursor: pointer;
}

button:hover {
  background: #357ab7;
}
</style>
