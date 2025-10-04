<template>
  <div id="app" :class="theme">
    <!-- Navbar -->
    <NavbarComp />

    <!-- Theme Switcher -->
    <div class="theme-switcher">
      <label for="theme">Choose Theme:</label>
      <select v-model="theme" id="theme">
        <option value="purple-theme">Purple</option>
        <option value="blue-theme">Blue</option>
        <option value="green-theme">Green</option>
        <option value="dark-theme">Dark</option>
      </select>
    </div>

    <!-- Main Page Content -->
    <main class="main-content">
      <!-- Router injects Home/About/Services/Contact -->
      <router-view />
    </main>
  </div>
</template>

<script>
import NavbarComp from './components/NavbarComp.vue'

export default {
  components: { NavbarComp },
  data() {
    return {
      theme: "purple-theme" // default theme
    }
  }
}
</script>

<style>
.main-content {
  margin-top: 80px; /* keep offset for navbar */
  padding: 20px;
}

/* Theme Switcher */
.theme-switcher {
  text-align: center;
  margin: 10px 0 20px;
}

.theme-switcher select {
  padding: 6px 12px;
  border-radius: 8px;
  border: 2px solid currentColor;
  font-size: 14px;
}

/* Global Themes */
.purple-theme {
  color: #4a148c;
  background: #f3e5f5;
}

.blue-theme {
  color: #0d47a1;
  background: #e3f2fd;
}

.green-theme {
  color: #1b5e20;
  background: #e8f5e9;
}

.dark-theme {
  color: #fff;
  background: #121212;
}
</style>
