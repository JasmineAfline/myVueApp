<template>
  <div class="about-container" id="about">
    <h1>Welcome back</h1>
    <p>
      This is the main component of the application.  
      Here you can add more content, sections, or features.
    </p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      isLoggedIn: true
    };
  }
};
</script>

<style scoped>
.about-container {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  min-height: calc(100vh - 80px); /* navbar offset */
  padding: 40px 20px;
  background: #f9f9f9;
  text-align: center;
}

h1 {
  color: #6a11cb;
  font-size: 28px;
  margin-bottom: 20px;
}

p {
  color: #444;
  font-size: 16px;
  max-width: 600px;
}
</style>
