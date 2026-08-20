<template>
  <section id="about" class="about-section">

    <div class="about-container">

      <!-- About Image -->
      <div class="about-image-container">

        <div class="about-image-frame">

          <img
            src="/images/about.jpeg"
            alt="About Meesam Malik"
            class="about-image"
          />

        </div>

      </div>


      <!-- About Content -->
      <div class="about-content">

        <p class="section-label">
          ABOUT ME
        </p>

        <h2>
          Who I Am
        </h2>

        <p class="about-text">
          I'm a Data Science student with a strong foundation
          in mathematics, statistics, programming, and
          problem-solving.
        </p>

        <p class="about-text">
          I enjoy building practical projects that solve
          real-world problems and extracting meaningful
          insights from data.
        </p>

        <p class="about-text">
          My interests include data analysis, machine learning,
          backend development, and building data-driven
          applications.
        </p>

        <a href="#contact" class="read-more">
          Read More
        </a>

      </div>

    </div>

  </section>
</template>


<style scoped>

* {
  box-sizing: border-box;
}


/* =========================
   SECTION
========================= */

.about-section {
  width: 100%;

  padding: 100px 30px;

  background: #ffffff;

  border-top: 1px solid #f1f1f1;
}


/* =========================
   CONTAINER
========================= */

.about-container {
  max-width: 1100px;

  margin: 0 auto;

  display: grid;

  grid-template-columns: 1fr 1fr;

  align-items: center;

  gap: 80px;
}


/* =========================
   IMAGE
========================= */

.about-image-container {
  display: flex;

  justify-content: center;
}

.about-image-frame {
  width: 100%;

  max-width: 460px;

  aspect-ratio: 1 / 1;

  overflow: hidden;

  background: #f9fafb;

  border: 1px solid #d1d5db;
}

.about-image {
  width: 100%;
  height: 100%;

  display: block;

  object-fit: cover;
}


/* =========================
   CONTENT
========================= */

.about-content {
  max-width: 520px;
}


/* Small heading */

.section-label {
  margin: 0 0 12px;

  font-size: 13px;

  font-weight: 700;

  letter-spacing: 2px;

  color: #6b7280;
}


/* Main heading */

.about-content h2 {
  margin: 0 0 25px;

  font-size: 42px;

  line-height: 1.1;

  font-weight: 750;

  letter-spacing: -1px;

  color: #111827;
}


/* Paragraph */

.about-text {
  margin: 0 0 17px;

  font-size: 16px;

  line-height: 1.8;

  color: #6b7280;
}


/* =========================
   READ MORE
========================= */

.read-more {
  display: inline-flex;

  align-items: center;
  justify-content: center;

  margin-top: 12px;

  padding: 11px 22px;

  border: 1px solid #111827;

  border-radius: 6px;

  color: #111827;

  text-decoration: none;

  font-size: 14px;

  font-weight: 600;

  transition: all 0.25s ease;
}

.read-more:hover {
  background: #111827;

  color: #ffffff;

  transform: translateY(-2px);
}


/* =========================
   TABLET
========================= */

@media (max-width: 900px) {

  .about-section {
    padding: 80px 30px;
  }

  .about-container {
    grid-template-columns: 1fr;

    gap: 50px;

    text-align: center;
  }

  .about-content {
    max-width: 700px;

    margin: 0 auto;
  }

  .about-image-frame {
    max-width: 350px;
  }

}


/* =========================
   MOBILE
========================= */

@media (max-width: 500px) {

  .about-section {
    padding: 70px 20px;
  }

  .about-container {
    gap: 40px;
  }

  .about-image-frame {
    max-width: 280px;
  }

  .about-content h2 {
    font-size: 34px;
  }

  .about-text {
    font-size: 15px;

    line-height: 1.7;
  }

}

</style>