<template>
  <article class="project-card">

    <div class="project-image">

      <img
        :src="image"
        :alt="title"
      />

    </div>

    <div class="project-content">

      <div class="project-category">
        {{ category }}
      </div>

      <h3>
        {{ title }}
      </h3>

      <p>
        {{ description }}
      </p>

      <div class="technologies">

        <span
          v-for="technology in technologies"
          :key="technology"
        >
          {{ technology }}
        </span>

      </div>

      <div class="project-links">

        <a
          v-if="github"
          :href="github"
          target="_blank"
          rel="noopener noreferrer"
        >
          GitHub
        </a>

        <a
          v-if="demo"
          :href="demo"
          target="_blank"
          rel="noopener noreferrer"
        >
          Live Demo
        </a>

      </div>

    </div>

  </article>
</template>

<script setup>

defineProps({

  title: {
    type: String,
    required: true
  },

  description: {
    type: String,
    required: true
  },

  image: {
    type: String,
    required: true
  },

  category: {
    type: String,
    default: "Project"
  },

  technologies: {
    type: Array,
    default: () => []
  },

  github: {
    type: String,
    default: ""
  },

  demo: {
    type: String,
    default: ""
  }

})

</script>

<style scoped>

.project-card {
  overflow: hidden;

  background: #ffffff;

  border: 1px solid #e5e7eb;

  border-radius: 8px;

  transition:
    transform 0.25s ease,
    box-shadow 0.25s ease;
}

.project-card:hover {
  transform: translateY(-5px);

  box-shadow:
    0 15px 35px rgba(0, 0, 0, 0.08);
}

.project-image {
  width: 100%;

  height: 210px;

  overflow: hidden;

  background: #f3f4f6;
}

.project-image img {
  width: 100%;
  height: 100%;

  object-fit: cover;

  display: block;

  transition: transform 0.4s ease;
}

.project-card:hover .project-image img {
  transform: scale(1.04);
}

.project-content {
  padding: 25px;
}

.project-category {
  margin-bottom: 9px;

  font-size: 12px;

  font-weight: 700;

  letter-spacing: 1px;

  text-transform: uppercase;

  color: #6b7280;
}

.project-content h3 {
  margin: 0 0 12px;

  font-size: 21px;

  color: #111827;
}

.project-content p {
  margin: 0 0 18px;

  font-size: 14px;

  line-height: 1.7;

  color: #6b7280;
}

.technologies {
  display: flex;

  flex-wrap: wrap;

  gap: 7px;

  margin-bottom: 22px;
}

.technologies span {
  padding: 5px 9px;

  background: #f3f4f6;

  border-radius: 4px;

  font-size: 11px;

  color: #374151;
}

.project-links {
  display: flex;

  gap: 15px;
}

.project-links a {
  font-size: 13px;

  font-weight: 600;

  color: #111827;

  text-decoration: none;

  border-bottom: 1px solid #111827;

}

</style>