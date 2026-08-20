<template>
  <section id="education" class="education-section">

    <div class="education-container">

      <SectionTitle
        label="MY BACKGROUND"
        title="Education"
        description="My academic journey and educational foundation."
      />

      <div class="education-list">

        <EducationCard
          v-for="education in educationList"
          :key="education.degree"
          v-bind="education"
        />

      </div>

    </div>

  </section>
</template>

<script setup>

import SectionTitle from "./SectionTitle.vue"
import EducationCard from "./EducationCard.vue"

const educationList = [

  {
    year: "2023 – Present",
    degree: "BS in Data Science",
    institution: "IIT Madras",
    result: "Currently pursuing"
  },

  {
    year: "2020 – 2023",
    degree: "B.Sc. Mathematics",
    institution: "Undergraduate Education",
    result: "64%"
  }

]

</script>

<style scoped>

.education-section {
  padding: 100px 30px;

  background: #ffffff;
}

.education-container {
  max-width: 850px;

  margin: 0 auto;
}

.education-list {
  display: flex;

  flex-direction: column;

  gap: 18px;
}

@media (max-width: 600px) {

  .education-section {
    padding: 70px 20px;
  }

}

</style>