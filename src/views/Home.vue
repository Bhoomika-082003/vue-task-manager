<template>
  <div>

    <!-- Hero Section -->
    <section class="hero d-flex align-items-center text-center text-white">
      <div class="container">

        <h1 class="display-4 fw-bold">
          Organize Your Tasks Effortlessly
        </h1>

        <p class="lead mt-3">
          A simple productivity app to manage your daily goals in one place.
        </p>

        <router-link to="/dashboard" class="btn btn-light btn-lg mt-4">
          Go to Dashboard
        </router-link>

      </div>
    </section>

    <!-- Features Section -->
    <section class="container py-5">

      <div class="row text-center">

        <div class="col-md-4 mb-4">
          <div class="p-4 shadow rounded feature-card">
            <h5>Create & Edit Tasks</h5>
            <p>Quickly add, update, and manage your daily tasks.</p>
          </div>
        </div>

        <div class="col-md-4 mb-4">
          <div class="p-4 shadow rounded feature-card">
            <h5>Organize by Categories</h5>
            <p>Separate work, study, exercise, and personal goals.</p>
          </div>
        </div>

        <div class="col-md-4 mb-4">
          <div class="p-4 shadow rounded feature-card">
            <h5>Track Progress</h5>
            <p>Mark tasks as completed and stay productive.</p>
          </div>
        </div>

      </div>

    </section>

  </div>
</template>

<script>
export default {
  name: "Home"
};
</script>

<style>
.hero {
  height: 70vh;
  background: linear-gradient(to right, #0d6efd, #6f42c1);
}

.feature-card {
  background-color: white;
  transition: 0.3s;
}

.feature-card:hover {
  transform: translateY(-5px);
}
</style>