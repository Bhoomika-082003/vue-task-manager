<template>
  <div class="container py-5" style="max-width: 400px;">

    <h2 class="text-center mb-4">Login</h2>

    <form @submit.prevent="login">

      <div class="mb-3">
        <label class="form-label">Email</label>
        <input
          v-model="email"
          type="email"
          class="form-control"
          placeholder="Enter email"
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

      <button class="btn btn-primary w-100">
        Login
      </button>

    </form>

  </div>
</template>

<script>
export default {
  name: "Login",
  data() {
    return {
      email: "",
      password: ""
    };
  },
  methods: {
    login() {
      alert("Login functionality will be connected soon.");
    }
  }
};
</script>