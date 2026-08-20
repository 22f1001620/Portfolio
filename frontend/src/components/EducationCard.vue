<template>
  <article class="education-card">

    <div class="education-icon">
      🎓
    </div>

    <div class="education-content">

      <span class="education-year">
        {{ year }}
      </span>

      <h3>
        {{ degree }}
      </h3>

      <p class="institution">
        {{ institution }}
      </p>

      <p v-if="result" class="result">
        {{ result }}
      </p>

    </div>

  </article>
</template>

<script setup>

defineProps({

  year: {
    type: String,
    required: true
  },

  degree: {
    type: String,
    required: true
  },

  institution: {
    type: String,
    required: true
  },

  result: {
    type: String,
    default: ""
  }

})

</script>

<style scoped>

.education-card {
  display: flex;

  gap: 22px;

  padding: 25px;

  background: #ffffff;

  border: 1px solid #e5e7eb;

  border-radius: 8px;

  transition: transform 0.25s ease;
}

.education-card:hover {
  transform: translateY(-3px);
}

.education-icon {
  width: 50px;
  height: 50px;

  flex-shrink: 0;

  display: flex;

  align-items: center;
  justify-content: center;

  border: 1px solid #d1d5db;

  border-radius: 8px;

  font-size: 20px;
}

.education-year {
  display: block;

  margin-bottom: 7px;

  font-size: 12px;

  font-weight: 700;

  color: #6b7280;
}

.education-content h3 {
  margin: 0 0 7px;

  font-size: 19px;

  color: #111827;
}

.institution {
  margin: 0 0 7px;

  font-size: 14px;

  color: #4b5563;
}

.result {
  margin: 0;

  font-size: 13px;

  font-weight: 600;

  color: #6b7280;
}

@media (max-width: 500px) {

  .education-card {
    padding: 20px;

    gap: 15px;
  }

}

</style>