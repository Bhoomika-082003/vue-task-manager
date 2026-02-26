<template>
  <div class="container py-5">

    <h2 class="text-center mb-5">Productivity Dashboard</h2>

    <!-- Category Cards -->
    <div class="row text-center mb-4">

      <div class="col-md-3 mb-3">
        <div class="card p-3 shadow category-card">
          <i class="bi bi-briefcase-fill fs-1 text-primary"></i>
          <h5 class="mt-2">Work</h5>
        </div>
      </div>

      <div class="col-md-3 mb-3">
        <div class="card p-3 shadow category-card">
          <i class="bi bi-book-fill fs-1 text-success"></i>
          <h5 class="mt-2">Study</h5>
        </div>
      </div>

      <div class="col-md-3 mb-3">
        <div class="card p-3 shadow category-card">
          <i class="bi bi-bicycle fs-1 text-danger"></i>
          <h5 class="mt-2">Exercise</h5>
        </div>
      </div>

      <div class="col-md-3 mb-3">
        <div class="card p-3 shadow category-card">
          <i class="bi bi-heart-fill fs-1 text-warning"></i>
          <h5 class="mt-2">Personal</h5>
        </div>
      </div>

    </div>

    <!-- Add Task -->
    <div class="input-group mb-3">
      <input
        v-model="newItem"
        type="text"
        class="form-control"
        placeholder="Enter task"
      />

      <select v-model="newCategory" class="form-select">
        <option value="Work">Work</option>
        <option value="Study">Study</option>
        <option value="Exercise">Exercise</option>
        <option value="Personal">Personal</option>
      </select>

      <button class="btn btn-primary" @click="addItem">
        Add
      </button>
    </div>

    <!-- Task List -->
    <ul class="list-group">

      <li
        v-for="(item, index) in items"
        :key="index"
        class="list-group-item d-flex justify-content-between align-items-center"
      >

        <div>
          <input
            type="checkbox"
            class="form-check-input me-2"
            @change="toggleComplete(index)"
            :checked="item.completed"
          />

          <span :class="{ 'text-decoration-line-through': item.completed }">
            {{ item.text }} ({{ item.category }})
          </span>
        </div>

        <div>
          <button class="btn btn-warning btn-sm me-2" @click="editItem(index)">
            Edit
          </button>

          <button class="btn btn-danger btn-sm" @click="deleteItem(index)">
            Delete
          </button>
        </div>

      </li>

    </ul>

  </div>
</template>

<script>
export default {
  name: "Dashboard",

  data() {
    return {
      newItem: "",
      newCategory: "Work",
      items: [],
      editIndex: null
    };
  },

  // ✅ Load saved tasks when page opens
  mounted() {
    const savedTasks = localStorage.getItem("tasks");
    if (savedTasks) {
      this.items = JSON.parse(savedTasks);
    }
  },

  // ✅ Automatically save tasks whenever they change
  watch: {
    items: {
      handler(newItems) {
        localStorage.setItem("tasks", JSON.stringify(newItems));
      },
      deep: true
    }
  },

  methods: {
    addItem() {
      if (this.newItem.trim() !== "") {

        if (this.editIndex === null) {
          this.items.push({
            text: this.newItem,
            category: this.newCategory,
            completed: false
          });
        } else {
          this.items[this.editIndex].text = this.newItem;
          this.editIndex = null;
        }

        this.newItem = "";
      }
    },

    deleteItem(index) {
      this.items.splice(index, 1);
    },

    editItem(index) {
      this.newItem = this.items[index].text;
      this.editIndex = index;
    },

    toggleComplete(index) {
      this.items[index].completed = !this.items[index].completed;
    }
  }
};
</script>

<style>
.category-card {
  cursor: pointer;
  transition: 0.3s;
}

.category-card:hover {
  transform: translateY(-5px);
}
</style>