<template>
  <div class="services" :class="theme">
    <h1>Products Page</h1>
    <h2>Available Items</h2>

    <!-- Theme Selector -->
    <div class="theme-switcher">
      <label for="theme">Choose Theme:</label>
      <select v-model="theme" id="theme">
        <option value="purple-theme">Purple</option>
        <option value="blue-theme">Blue</option>
        <option value="green-theme">Green</option>
        <option value="dark-theme">Dark</option>
      </select>
    </div>

    <!-- Search Bar -->
    <div class="search-bar">
      <input
        type="text"
        v-model="searchQuery"
        placeholder="Search products..."
      />
      <span class="search-icon">🔍</span>
    </div>

    <!-- Loader -->
    <div v-if="loading" class="loader">Loading products...</div>

    <!-- Error -->
    <div v-else-if="error" class="error">{{ error }}</div>

    <!-- Products -->
    <div v-else class="cards-container">
      <div
        v-for="(product, index) in filteredProducts"
        :key="product.id"
        class="card"
        :class="['gradient-' + (index % 3)]"
        :style="{ animationDelay: (index * 0.15) + 's' }"
      >
        <img :src="product.image" :alt="product.title" class="product-image" />
        <h3>{{ product.title }}</h3>
        <p class="price">$ {{ product.price }}</p>
        <p class="desc">{{ product.description }}</p>
        <p class="rating">⭐ {{ product.rating.rate }} ({{ product.rating.count }} reviews)</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "Products",
  data() {
    return {
      products: [],
      loading: true,
      error: null,
      searchQuery: "",
      theme: "purple-theme"
    };
  },
  computed: {
    filteredProducts() {
      return this.products.filter(product =>
        product.title.toLowerCase().includes(this.searchQuery.toLowerCase()) ||
        product.description.toLowerCase().includes(this.searchQuery.toLowerCase())
      );
    }
  },
  async mounted() {
    try {
      await new Promise(resolve => setTimeout(resolve, 1000)); // delay to show loader
      const response = await fetch("https://fakestoreapi.com/products");
      if (!response.ok) throw new Error("Failed to fetch products");
      const data = await response.json();
      this.products = data;
    } catch (err) {
      this.error = err.message || "Something went wrong!";
    } finally {
      this.loading = false;
    }
  }
};
</script>

<style scoped>
.services {
  padding: 20px;
}

h1, h2 {
  text-align: center;
  margin-bottom: 20px;
}

/* Theme Switcher */
.theme-switcher {
  text-align: center;
  margin-bottom: 20px;
}

.theme-switcher select {
  padding: 5px 10px;
  border-radius: 8px;
  border: 2px solid #4a148c;
}

/* Search Bar */
.search-bar {
  position: relative;
  width: 100%;
  max-width: 400px;
  margin: 0 auto 20px;
}

.search-bar input {
  width: 100%;
  padding: 10px 15px 10px 15px;
  border: 2px solid currentColor;
  border-radius: 25px;
  font-size: 16px;
  outline: none;
}

.search-bar .search-icon {
  position: absolute;
  right: 12px; /* icon moved to the right */
  top: 50%;
  transform: translateY(-50%);
  font-size: 18px;
}

/* Error */
.error {
  text-align: center;
  color: #d32f2f;
  font-weight: bold;
  margin-top: 30px;
  font-size: 18px;
}

/* Product Cards */
.cards-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
}

.card {
  padding: 20px;
  border-radius: 16px;
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
  transition: transform 0.2s ease-in-out, box-shadow 0.2s ease-in-out;
  color: white;
  animation: fadeInUp 0.6s ease forwards;
  opacity: 0;
}

.card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.25);
}

.product-image {
  width: 100%;
  max-height: 200px;
  object-fit: contain;
  margin-bottom: 15px;
  border-radius: 8px;
  background: white;
}

/* Gradient variations */
.gradient-0 { background: linear-gradient(135deg, #6a11cb, #2575fc); }
.gradient-1 { background: linear-gradient(135deg, #ff512f, #dd2476); }
.gradient-2 { background: linear-gradient(135deg, #00c6ff, #0072ff); }

/* Themes */
.purple-theme {
  color: #4a148c;
}

.blue-theme {
  color: #0d47a1;
}

.green-theme {
  color: #1b5e20;
}

.dark-theme {
  color: #fff;
  background: #121212;
}

/* Animation */
@keyframes fadeInUp {
  0% { opacity: 0; transform: translateY(20px); }
  100% { opacity: 1; transform: translateY(0); }
}
</style>
