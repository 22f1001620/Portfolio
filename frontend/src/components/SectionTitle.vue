<template>
  <div class="section-title">

    <p class="section-label">
      {{ label }}
    </p>

    <h2>
      {{ title }}
    </h2>

    <p v-if="description" class="section-description">
      {{ description }}
    </p>

  </div>
</template>

<script setup>

defineProps({
  label: {
    type: String,
    default: ""
  },

  title: {
    type: String,
    required: true
  },

  description: {
    type: String,
    default: ""
  }
})

</script>

<style scoped>

.section-title {
  text-align: center;

  max-width: 700px;

  margin: 0 auto 60px;
}

.section-label {
  margin: 0 0 10px;

  font-size: 13px;

  font-weight: 700;

  letter-spacing: 2px;

  color: #6b7280;
}

.section-title h2 {
  margin: 0;

  font-size: 42px;

  line-height: 1.1;

  color: #111827;

  font-weight: 750;
}

.section-description {
  margin: 18px auto 0;

  max-width: 600px;

  font-size: 16px;

  line-height: 1.7;

  color: #6b7280;
}

@media (max-width: 500px) {

  .section-title {
    margin-bottom: 40px;
  }

  .section-title h2 {
    font-size: 34px;
  }

  .section-description {
    font-size: 15px;
  }

}

</style>