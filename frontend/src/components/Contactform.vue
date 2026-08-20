<template>
  <form class="contact-form" @submit.prevent="submitForm">

    <div class="form-group">

      <label for="name">
        Name
      </label>

      <input
        id="name"
        v-model="form.name"
        type="text"
        placeholder="Your name"
        required
      />

    </div>


    <div class="form-group">

      <label for="email">
        Email
      </label>

      <input
        id="email"
        v-model="form.email"
        type="email"
        placeholder="your@email.com"
        required
      />

    </div>


    <div class="form-group">

      <label for="subject">
        Subject
      </label>

      <input
        id="subject"
        v-model="form.subject"
        type="text"
        placeholder="Subject"
        required
      />

    </div>


    <div class="form-group">

      <label for="message">
        Message
      </label>

      <textarea
        id="message"
        v-model="form.message"
        rows="6"
        placeholder="Write your message..."
        required
      ></textarea>

    </div>


    <button
      type="submit"
      class="submit-button"
      :disabled="loading"
    >
      {{ loading ? "Sending..." : "Send Message" }}
    </button>


    <p
      v-if="successMessage"
      class="success-message"
    >
      {{ successMessage }}
    </p>


    <p
      v-if="errorMessage"
      class="error-message"
    >
      {{ errorMessage }}
    </p>

  </form>
</template>

<script setup>

import { reactive, ref } from "vue"

const form = reactive({
  name: "",
  email: "",
  subject: "",
  message: ""
})

const loading = ref(false)

const successMessage = ref("")

const errorMessage = ref("")


const submitForm = async () => {

  loading.value = true

  successMessage.value = ""

  errorMessage.value = ""

  try {

    /*
      Connect this to your Flask backend later.

      Example:

      const response = await fetch(
        "http://localhost:5000/contact",
        {
          method: "POST",
          headers: {
            "Content-Type": "application/json"
          },
          body: JSON.stringify(form)
        }
      )
    */

    await new Promise(resolve => setTimeout(resolve, 1000))

    successMessage.value =
      "Thank you! Your message has been sent."

    form.name = ""
    form.email = ""
    form.subject = ""
    form.message = ""

  } catch (error) {

    errorMessage.value =
      "Something went wrong. Please try again."

  } finally {

    loading.value = false

  }

}

</script>

<style scoped>

.contact-form {
  width: 100%;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;

  margin-bottom: 8px;

  font-size: 13px;

  font-weight: 600;

  color: #374151;
}

.form-group input,
.form-group textarea {
  width: 100%;

  padding: 13px 14px;

  border: 1px solid #d1d5db;

  border-radius: 6px;

  outline: none;

  background: #ffffff;

  font-family: inherit;

  font-size: 14px;

  color: #111827;

  transition: border-color 0.2s ease;
}

.form-group textarea {
  resize: vertical;
}

.form-group input:focus,
.form-group textarea:focus {
  border-color: #111827;
}

.form-group input::placeholder,
.form-group textarea::placeholder {
  color: #9ca3af;
}

.submit-button {
  width: 100%;

  padding: 13px 20px;

  border: 1px solid #111827;

  border-radius: 6px;

  background: #111827;

  color: #ffffff;

  cursor: pointer;

  font-size: 14px;

  font-weight: 600;

  transition: background 0.2s ease;
}

.submit-button:hover {
  background: #374151;
}

.submit-button:disabled {
  opacity: 0.6;

  cursor: not-allowed;
}

.success-message {
  margin-top: 15px;

  font-size: 13px;

  color: #166534;
}

.error-message {
  margin-top: 15px;

  font-size: 13px;

  color: #b91c1c;
}

</style>