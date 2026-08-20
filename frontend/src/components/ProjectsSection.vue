<template>
  <section id="projects" class="projects-section">

    <div class="projects-container">

      <SectionTitle
        label="MY WORK"
        title="Featured Projects"
        description="Some of the projects I have built while learning software development, data science and backend technologies."
      />

      <div class="projects-grid">

        <ProjectCard
          v-for="project in projects"
          :key="project.title"
          v-bind="project"
        />

      </div>

    </div>

  </section>
</template>

<script setup>

import SectionTitle from "./SectionTitle.vue"
import ProjectCard from "./ProjectCard.vue"

const projects = [

  {
    title: "Trekking Management Application",
    category: "Full Stack Application",
    description:
      "A data-driven trekking management system with role-based authentication, trek management, booking management and dashboards.",
    image: "/images/hero.jpeg",
    technologies: [
      "Flask",
      "Vue.js",
      "SQLite",
      "SQLAlchemy",
      "Redis"
    ],
    github: "https://github.com/22f1001620",
    demo: ""
  },

  {
    title: "Portfolio Website",
    category: "Web Development",
    description:
      "A responsive personal portfolio website showcasing my skills, projects, education and experience.",
    image: "/images/portfolio.jpeg",
    technologies: [
      "Vue.js",
      "HTML",
      "CSS",
      "JavaScript"
    ],
    github: "https://github.com/22f1001620",
    demo: ""
  },

  {
    title: "Data Analysis Project",
    category: "Data Science",
    description:
      "A data analysis project focused on cleaning, exploring and visualizing real-world datasets to discover useful insights.",
    image: "/images/coffee_sales.jpg",
    technologies: [
      "Python",
      "Pandas",
      "NumPy",
      "Matplotlib"
    ],
    github: "https://github.com/22f1001620",
    demo: ""
  }

]

</script>

<style scoped>

.projects-section {
  padding: 100px 30px;

  background: #ffffff;
}

.projects-container {
  max-width: 1100px;

  margin: 0 auto;
}

.projects-grid {
  display: grid;

  grid-template-columns:
    repeat(3, 1fr);

  gap: 25px;
}

@media (max-width: 900px) {

  .projects-grid {
    grid-template-columns:
      repeat(2, 1fr);
  }

}

@media (max-width: 600px) {

  .projects-section {
    padding: 70px 20px;
  }

  .projects-grid {
    grid-template-columns: 1fr;
  }

}

</style>