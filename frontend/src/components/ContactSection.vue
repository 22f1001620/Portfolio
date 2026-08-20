<template>
  <section id="contact" class="contact-section">

    <div class="contact-container">

      <SectionTitle
        label="GET IN TOUCH"
        title="Contact Me"
        description="Have an idea, opportunity or question? I'd love to hear from you."
      />


      <div class="contact-grid">

        <!-- Contact Information -->
        <ContactInfo />


        <!-- Contact Form -->
        <div class="form-container">

          <ContactForm />

        </div>

      </div>

    </div>

  </section>
</template>

<script setup>

import SectionTitle from "./SectionTitle.vue"
import ContactInfo from "./ContactInfo.vue"
import ContactForm from "./ContactForm.vue"

</script>

<style scoped>

.contact-section {
  padding: 100px 30px;

  background: #f9fafb;
}

.contact-container {
  max-width: 1100px;

  margin: 0 auto;
}

.contact-grid {
  display: grid;

  grid-template-columns:
    0.8fr 1.2fr;

  gap: 80px;

  align-items: start;
}

.form-container {
  padding: 30px;

  background: #ffffff;

  border: 1px solid #e5e7eb;

  border-radius: 8px;
}

@media (max-width: 800px) {

  .contact-grid {
    grid-template-columns: 1fr;

    gap: 50px;
  }

}

@media (max-width: 500px) {

  .contact-section {
    padding: 70px 20px;
  }

  .form-container {
    padding: 20px;
  }

}

</style>