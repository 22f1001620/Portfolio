<template>
  <section id="skills" class="skills-section">

    <div class="skills-container">

      <SectionTitle
        label="WHAT I WORK WITH"
        title="My Skills"
        description="A collection of technologies and tools I use to build applications and work with data."
      />

      <div class="skills-grid">

        <div
          v-for="skill in skills"
          :key="skill.name"
          class="skill-card"
        >

          <div class="skill-icon">
            {{ skill.icon }}
          </div>

          <h3>
            {{ skill.name }}
          </h3>

          <p>
            {{ skill.description }}
          </p>

          <div class="skill-level">

            <div class="level-bar">

              <div
                class="level-progress"
                :style="{ width: skill.level + '%' }"
              ></div>

            </div>

            <span>
              {{ skill.level }}%
            </span>

          </div>

        </div>

      </div>

    </div>

  </section>
</template>

<script setup>

import SectionTitle from "./SectionTitle.vue"

const skills = [

  {
    name: "Python",
    icon: "Py",
    description: "Programming, automation and data analysis.",
    level: 85
  },

  {
    name: "SQL",
    icon: "SQL",
    description: "Database querying and data manipulation.",
    level: 85
  },

  {
    name: "Data Analysis",
    icon: "DA",
    description: "Exploring and interpreting data.",
    level: 80
  },

  {
    name: "Statistics",
    icon: "ST",
    description: "Statistical analysis and mathematical foundations.",
    level: 80
  },

  {
    name: "Machine Learning",
    icon: "ML",
    description: "Building and understanding ML models.",
    level: 70
  },

  {
    name: "Excel",
    icon: "EX",
    description: "Advanced Excel and data analysis.",
    level: 85
  },

  {
    name: "Power BI",
    icon: "BI",
    description: "Interactive dashboards and visualization.",
    level: 70
  },

  {
    name: "Flask",
    icon: "FL",
    description: "Backend development and REST APIs.",
    level: 75
  },

  {
    name: "Vue.js",
    icon: "V",
    description: "Building modern frontend interfaces.",
    level: 70
  },

  {
    name: "PostgreSQL",
    icon: "PG",
    description: "Relational databases and SQL.",
    level: 75
  }

]

</script>

<style scoped>

.skills-section {
  padding: 100px 30px;

  background: #f9fafb;
}

.skills-container {
  max-width: 1100px;

  margin: 0 auto;
}

.skills-grid {
  display: grid;

  grid-template-columns:
    repeat(3, 1fr);

  gap: 22px;
}

.skill-card {
  padding: 28px;

  background: #ffffff;

  border: 1px solid #e5e7eb;

  border-radius: 8px;

  transition:
    transform 0.25s ease,
    box-shadow 0.25s ease;
}

.skill-card:hover {
  transform: translateY(-5px);

  box-shadow:
    0 12px 30px rgba(0, 0, 0, 0.07);
}

.skill-icon {
  width: 48px;
  height: 48px;

  display: flex;

  align-items: center;
  justify-content: center;

  margin-bottom: 18px;

  border: 1px solid #d1d5db;

  border-radius: 8px;

  font-size: 13px;

  font-weight: 700;

  color: #111827;
}

.skill-card h3 {
  margin: 0 0 10px;

  font-size: 18px;

  color: #111827;
}

.skill-card p {
  margin: 0 0 20px;

  min-height: 48px;

  font-size: 14px;

  line-height: 1.6;

  color: #6b7280;
}

.skill-level {
  display: flex;

  align-items: center;

  gap: 10px;
}

.level-bar {
  flex: 1;

  height: 5px;

  background: #e5e7eb;

  border-radius: 10px;

  overflow: hidden;
}

.level-progress {
  height: 100%;

  background: #111827;

  border-radius: 10px;
}

.skill-level span {
  font-size: 12px;

  color: #6b7280;

  min-width: 32px;

  text-align: right;
}

@media (max-width: 900px) {

  .skills-grid {
    grid-template-columns:
      repeat(2, 1fr);
  }

}

@media (max-width: 600px) {

  .skills-section {
    padding: 70px 20px;
  }

  .skills-grid {
    grid-template-columns: 1fr;
  }

}

</style>