<template>
  <div class="container py-5">

    <div class="row align-items-center">

      <div class="col-md-6">
        <img
          src="https://images.unsplash.com/photo-1556761175-b413da4baf72"
          class="img-fluid rounded shadow"
          alt="About Image"
        />
      </div>

      <div class="col-md-6">
        <h2 class="mb-3">About WaveCloud</h2>

        <p class="lead">
          WaveCloud is a modern productivity application built using Vue.js.
          It demonstrates routing, component structure, and task management features.
        </p>

        <p>
          This project showcases a multi-page architecture, clean UI design,
          and interactive task management system.
        </p>

        <router-link to="/dashboard" class="btn btn-primary mt-3">
          Go to Dashboard
        </router-link>

      </div>

    </div>

  </div>
</template>

<script>
export default {
  name: "About"
};
</script>