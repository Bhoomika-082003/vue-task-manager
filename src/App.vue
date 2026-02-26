<template>
  <div>

    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark px-4">
      <span class="navbar-brand">WaveCloud</span>

      <div class="ms-auto">
        <router-link to="/" class="btn btn-outline-light me-2">Home</router-link>
        <router-link to="/about" class="btn btn-outline-light me-2">About</router-link>
        <router-link to="/dashboard" class="btn btn-outline-light me-2">Dashboard</router-link>
        <router-link to="/contact" class="btn btn-outline-light me-2">Contact</router-link>
        <router-link to="/login" class="btn btn-outline-light me-2">Login</router-link>
        <router-link to="/register" class="btn btn-light">Register</router-link>
      </div>
    </nav>

    <!-- Page Content -->
    <router-view />

    <!-- Footer -->
    <footer class="bg-dark text-white text-center py-3 mt-5">
      © 2026 WaveCloud | Built with Vue.js
    </footer>

  </div>
</template>

<script>
export default {
  name: "App"
};
</script>