<template>
  <section id="experience" class="experience-section">

    <div class="experience-container">

      <SectionTitle
        label="MY JOURNEY"
        title="Learning & Project Experience"
        description="My journey through mathematics, data science and software development."
      />

      <div class="timeline">

        <ExperienceCard
          v-for="experience in experiences"
          :key="experience.date"
          v-bind="experience"
        />

      </div>

    </div>

  </section>
</template>

<script setup>

import SectionTitle from "./SectionTitle.vue"
import ExperienceCard from "./ExperienceCard.vue"

const experiences = [

  {
    date: "2023 – Present",
    title: "BS in Data Science",
    organization: "IIT Madras",
    description:
      "Developing a strong foundation in data science, statistics, mathematics, programming, databases and machine learning."
  },

  {
    date: "2024 – Present",
    title: "Software & Data Science Projects",
    organization: "Personal Projects",
    description:
      "Building practical applications using Python, Flask, Vue.js, SQL and data analysis tools while developing backend and frontend development skills."
  },

  {
    date: "2020 – 2023",
    title: "B.Sc. Mathematics",
    organization: "Undergraduate Education",
    description:
      "Built a strong mathematical foundation that supports analytical thinking, statistics, problem-solving and data science."
  }

]

</script>

<style scoped>

.experience-section {
  padding: 100px 30px;

  background: #f9fafb;
}

.experience-container {
  max-width: 850px;

  margin: 0 auto;
}

.timeline {
  max-width: 750px;

  margin: 0 auto;
}

@media (max-width: 600px) {

  .experience-section {
    padding: 70px 20px;
  }

}

</style>