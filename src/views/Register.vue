<template>
  <div class="container py-5" style="max-width: 400px;">

    <h2 class="text-center mb-4">Register</h2>

    <form @submit.prevent="register">

      <div class="mb-3">
        <label class="form-label">Name</label>
        <input
          v-model="name"
          type="text"
          class="form-control"
          placeholder="Enter your name"
        />
      </div>

      <div class="mb-3">
        <label class="form-label">Email</label>
        <input
          v-model="email"
          type="email"
          class="form-control"
          placeholder="Enter your email"
        />
      </div>

      <div class="mb-3">
        <label class="form-label">Password</label>
        <input
          v-model="password"
          type="password"
          class="form-control"
          placeholder="Enter password"
        />
      </div>

      <button type="submit" class="btn btn-success w-100">
        Register
      </button>

    </form>

  </div>
</template>

<script>
export default {
  name: "Register",

  data() {
    return {
      name: "",
      email: "",
      password: ""
    };
  },

  methods: {
    register() {
      if (this.name && this.email && this.password) {
        alert("Registration successful (frontend only).");
        this.name = "";
        this.email = "";
        this.password = "";
      } else {
        alert("Please fill all fields.");
      }
    }
  }
};
</script>