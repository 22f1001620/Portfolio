<template>
  <div class="about-page">

    <!-- Navbar -->
    <Navbar />

    <main>

      <!-- About Hero -->
      <section class="about-hero">

        <div class="hero-content">

          <p class="small-title">
            ABOUT ME
          </p>

          <h1>
            About <span>Me</span>
          </h1>

          <p class="hero-text">
            Learn more about my background, skills, interests,
            and journey into data science and software development.
          </p>

        </div>

      </section>


      <!-- About Section -->
      <AboutSection />


      <!-- Skills -->
      <SkillsSection />


      <!-- Education -->
      <EducationSection />


      <!-- Experience -->
      <ExperienceSection />


    </main>

    <!-- Footer -->
    <Footer />

  </div>
</template>


<script setup>

import Navbar from "../components/Navbar.vue"
import AboutSection from "../components/AboutSection.vue"
import SkillsSection from "../components/SkillsSection.vue"
import EducationSection from "../components/EducationSection.vue"
import ExperienceSection from "../components/ExperienceSection.vue"
import Footer from "../components/Footer.vue"

</script>


<style scoped>

.about-page {
  min-height: 100vh;

  background: #f8fafc;

  color: #0f172a;
}


/* =========================================
   HERO
========================================= */

.about-hero {
  padding: 90px 8% 80px;

  background:
    linear-gradient(
      135deg,
      #0f172a,
      #1e293b
    );

  color: white;
}


.hero-content {
  max-width: 800px;

  margin: auto;

  text-align: center;
}


.small-title {
  margin-bottom: 15px;

  font-size: 13px;

  font-weight: 700;

  letter-spacing: 4px;

  color: #94a3b8;
}


.about-hero h1 {
  margin: 0 0 20px;

  font-size: 56px;

  font-weight: 800;

  line-height: 1.1;
}


.about-hero h1 span {
  color: #38bdf8;
}


.hero-text {
  max-width: 650px;

  margin: auto;

  font-size: 18px;

  line-height: 1.7;

  color: #cbd5e1;
}


/* =========================================
   RESPONSIVE
========================================= */

@media (max-width: 700px) {

  .about-hero {
    padding: 70px 20px 60px;
  }


  .about-hero h1 {
    font-size: 42px;
  }


  .hero-text {
    font-size: 16px;
  }

}

</style>