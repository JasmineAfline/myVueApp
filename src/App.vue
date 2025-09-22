<template>
  <div class="container">
    <div class="card">
      <h1>{{ title }}</h1>
      <p>{{ description }}</p>

      <button class="btn" @click="readMore">Read More</button>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      title: "Hello World!",
      description: "This is my first Vue.js app!"
    }
  },
  methods: {
    readMore() {
      alert("You clicked the button!");
    }
  }
};
</script>

<style scoped>
/* Page container */
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  background: linear-gradient(135deg, #a18cd1, #fbc2eb);
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

/* Card */
.card {
  background: white;
  border-radius: 12px;
  padding: 30px 40px;
  text-align: center;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.15);
  max-width: 400px;
  width: 90%;
  transition: transform 0.2s ease;
}

.card:hover {
  transform: translateY(-5px);
}

/* Heading */
h1 {
  color: #6a11cb;
  font-size: 28px;
  margin-bottom: 15px;
}

/* Description */
p {
  color: #444;
  font-size: 16px;
  margin-bottom: 25px;
}

/* Button */
.btn {
  background: #6a11cb;
  color: #fff;
  padding: 12px 25px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
  font-weight: 600;
  transition: background 0.3s ease, transform 0.2s ease;
}

.btn:hover {
  background: #2575fc;
  transform: scale(1.05);
}
</style>
