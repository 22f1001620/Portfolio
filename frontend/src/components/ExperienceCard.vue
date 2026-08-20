<template>
  <div class="experience-item">

    <div class="timeline-dot"></div>

    <div class="experience-content">

      <span class="experience-date">
        {{ date }}
      </span>

      <h3>
        {{ title }}
      </h3>

      <h4>
        {{ organization }}
      </h4>

      <p>
        {{ description }}
      </p>

    </div>

  </div>
</template>

<script setup>

defineProps({

  date: {
    type: String,
    required: true
  },

  title: {
    type: String,
    required: true
  },

  organization: {
    type: String,
    required: true
  },

  description: {
    type: String,
    required: true
  }

})

</script>

<style scoped>

.experience-item {
  position: relative;

  padding-left: 45px;

  padding-bottom: 45px;

  border-left: 1px solid #d1d5db;
}

.experience-item:last-child {
  padding-bottom: 0;
}

.timeline-dot {
  position: absolute;

  left: -7px;

  top: 3px;

  width: 13px;
  height: 13px;

  border-radius: 50%;

  background: #111827;

  border: 3px solid #ffffff;

  box-shadow:
    0 0 0 1px #111827;
}

.experience-date {
  display: inline-block;

  margin-bottom: 10px;

  font-size: 13px;

  font-weight: 600;

  color: #6b7280;
}

.experience-content h3 {
  margin: 0 0 5px;

  font-size: 21px;

  color: #111827;
}

.experience-content h4 {
  margin: 0 0 13px;

  font-size: 14px;

  font-weight: 600;

  color: #4b5563;
}

.experience-content p {
  margin: 0;

  max-width: 650px;

  font-size: 15px;

  line-height: 1.7;

  color: #6b7280;
}

</style>