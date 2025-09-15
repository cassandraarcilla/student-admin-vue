<template>
  <div class="container">
    <h1>Admin Form</h1>
    <form @submit.prevent="submitAdminForm" enctype="multipart/form-data">
      <div class="form-group">
        <label for="adminId">Admin ID</label>
        <input v-model="admin.adminId" type="text" id="adminId" />
      </div>

      <div class="form-group">
        <label for="firstName">First Name</label>
        <input v-model="admin.firstName" type="text" id="firstName" />
      </div>

      <div class="form-group">
        <label for="lastName">Last Name</label>
        <input v-model="admin.lastName" type="text" id="lastName" />
      </div>

      <div class="form-group">
        <label for="department">Department</label>
        <input v-model="admin.department" type="text" id="department" />
      </div>

      <div class="form-group">
        <label for="file">Select File</label>
        <input type="file" id="file" @change="handleFile" />
      </div>

      <button type="submit">Submit</button>
    </form>

    <div v-if="response" class="response-box">
      <h3>Server Response:</h3>
      <pre>{{ response }}</pre>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const admin = ref({
  adminId: "",
  firstName: "",
  lastName: "",
  department: "",
  file: null,
});

const response = ref(null);

// handle file input
const handleFile = (e) => {
  admin.value.file = e.target.files[0];
};

// submit admin form
const submitAdminForm = async () => {
  try {
    const formData = new FormData();
    formData.append("adminId", admin.value.adminId);
    formData.append("firstName", admin.value.firstName);
    formData.append("lastName", admin.value.lastName);
    formData.append("department", admin.value.department);
    formData.append("file", admin.value.file);

    const res = await fetch("http://localhost:3000/postAdmin", {
      method: "POST",
      body: formData,
    });

    response.value = await res.json();
  } catch (err) {
    console.error("Error submitting admin form:", err);
    response.value = { error: "Failed to submit form" };
  }
};
</script>

<style scoped>
body {
  margin: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #1a1a1a, #2c2c54);
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.container {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 1.5rem;
}

h1 {
  color: #9b59b6;
  font-size: 2rem;
  text-shadow: 1px 1px 2px #000;
  margin: 0;
}

form {
  background: linear-gradient(145deg, #2c2c54, #1a1a1a);
  border-radius: 20px;
  width: 380px;
  padding: 2.5rem;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.6);
  border: 1px solid #3498db;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

label {
  font-weight: 600;
  color: #ffffff;
  font-size: 0.95rem;
}

input[type="text"],
input[type="file"] {
  padding: 0.6rem 0.8rem;
  border-radius: 10px;
  border: 1px solid #9b59b6;
  font-size: 0.95rem;
  outline: none;
  background-color: #1a1a1a;
  color: #ffffff;
  transition: all 0.3s ease;
}

input[type="text"]::placeholder,
input[type="file"]::placeholder {
  color: #bbb;
}

input[type="text"]:focus,
input[type="file"]:focus {
  border: 1px solid #3498db;
  box-shadow: 0 0 8px rgba(52, 152, 219, 0.5);
}

button {
  padding: 0.7rem 1rem;
  border-radius: 12px;
  border: none;
  background: linear-gradient(135deg, #9b59b6, #3498db);
  color: #fff;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(52, 152, 219, 0.5);
}

.response-box {
  width: 380px;
  padding: 1.2rem;
  border-radius: 15px;
  background: linear-gradient(145deg, #1a1a1a, #2c2c54);
  border: 1px solid #9b59b6;
  color: #ffffff;
  font-size: 0.95rem;
  box-shadow: 0 6px 15px rgba(0, 0, 0, 0.5);
  white-space: pre-wrap;
  text-align: center;
}
</style>
