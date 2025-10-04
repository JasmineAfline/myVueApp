<template>
  <div class="contact-page">
    <h1>Contact Us</h1>
    <p class="intro">We’d love to hear from you! Fill out the form below and we’ll get back to you shortly.</p>

    <form class="contact-form" @submit.prevent="submitForm">
      <div class="form-group">
        <label for="name">Full Name</label>
        <input type="text" v-model="form.name" id="name" required />
      </div>

      <div class="form-group">
        <label for="email">Email Address</label>
        <input type="email" v-model="form.email" id="email" required />
      </div>

      <div class="form-group">
        <label for="message">Message</label>
        <textarea v-model="form.message" id="message" rows="5" required></textarea>
      </div>

      <button type="submit" class="btn-submit">Send Message</button>
    </form>
  </div>
</template>

<script>
export default {
  name: "ContactView",
  data() {
    return {
      form: {
        name: "",
        email: "",
        message: ""
      }
    }
  },
  methods: {
    submitForm() {
      alert(`Thank you, ${this.form.name}! Your message has been sent.`);
      this.form.name = "";
      this.form.email = "";
      this.form.message = "";
    }
  }
}
</script>

<style scoped>
.contact-page {
  max-width: 600px;
  margin: 0 auto;
  padding: 30px;
  background: rgba(255, 255, 255, 0.9);
  border-radius: 16px;
  box-shadow: 0 6px 15px rgba(0, 0, 0, 0.1);
}

h1 {
  text-align: center;
  margin-bottom: 10px;
}

.intro {
  text-align: center;
  margin-bottom: 25px;
  font-size: 15px;
  opacity: 0.8;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-group label {
  font-weight: 600;
  margin-bottom: 6px;
  display: block;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 12px 14px;
  border: 2px solid currentColor;
  border-radius: 10px;
  font-size: 15px;
  outline: none;
  background: white;
}

.form-group input:focus,
.form-group textarea:focus {
  border-color: inherit;
  box-shadow: 0 0 6px rgba(0,0,0,0.1);
}

.btn-submit {
  background: currentColor;
  color: white;
  font-size: 16px;
  font-weight: 600;
  padding: 12px;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: 0.3s;
}

.btn-submit:hover {
  opacity: 0.9;
}
</style>
