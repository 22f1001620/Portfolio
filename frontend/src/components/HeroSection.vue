<template>
  <section id="home" class="hero">

    <div class="hero-container">

      <!-- Left Content -->
      <div class="hero-content">

        <p class="greeting">
          Hello, I'm
        </p>

        <h1>
          Meesam <span>Malik</span>
        </h1>

        <h2>
          Data Science Enthusiast
        </h2>

        <p class="hero-description">
          I build data-driven solutions and interactive web
          applications. Passionate about data, technology,
          problem-solving, and continuous learning.
        </p>

        <!-- Buttons -->
        <div class="hero-buttons">

          <a href="#projects" class="primary-button">
            View My Work
          </a>

          <a href="#contact" class="secondary-button">
            Contact Me
          </a>

        </div>

        <!-- Social Links -->
        <div class="social-links">

          <a
            href="https://www.linkedin.com"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="LinkedIn"
          >
            in
          </a>

          <a
            href="https://github.com"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="GitHub"
          >
            Git
          </a>

          <a
            href="mailto:meesammalik998@gmail.com"
            aria-label="Email"
          >
            @
          </a>

        </div>

      </div>


      <!-- Right Image -->
      <div class="hero-image-container">

        <div class="image-frame">

          <img
            src="/images/profile.jpeg"
            alt="Meesam Malik"
            class="hero-image"
          />

        </div>

      </div>

    </div>


    <!-- Scroll Indicator -->
    <a href="#about" class="scroll-indicator" aria-label="Scroll to About">
      <span></span>
    </a>

  </section>
</template>


<style scoped>

* {
  box-sizing: border-box;
}


/* =========================
   HERO
========================= */

.hero {
  min-height: calc(100vh - 72px);

  display: flex;
  align-items: center;

  position: relative;

  background: #ffffff;

  padding: 80px 30px;
}


/* =========================
   CONTAINER
========================= */

.hero-container {
  width: 100%;
  max-width: 1200px;

  margin: 0 auto;

  display: grid;
  grid-template-columns: 1fr 1fr;

  align-items: center;

  gap: 80px;
}


/* =========================
   HERO CONTENT
========================= */

.hero-content {
  max-width: 600px;
}


/* Greeting */

.greeting {
  margin: 0 0 12px;

  font-size: 16px;
  font-weight: 500;

  color: #6b7280;
}


/* Name */

.hero h1 {
  margin: 0;

  font-size: clamp(48px, 6vw, 72px);

  line-height: 1.05;

  font-weight: 800;

  letter-spacing: -2px;

  color: #111827;
}

.hero h1 span {
  display: block;

  color: #374151;
}


/* Title */

.hero h2 {
  margin: 20px 0 18px;

  font-size: 24px;

  font-weight: 600;

  color: #374151;
}


/* Description */

.hero-description {
  max-width: 540px;

  margin: 0;

  font-size: 17px;

  line-height: 1.8;

  color: #6b7280;
}


/* =========================
   BUTTONS
========================= */

.hero-buttons {
  display: flex;

  gap: 14px;

  margin-top: 32px;
}


.primary-button,
.secondary-button {
  display: inline-flex;

  align-items: center;
  justify-content: center;

  min-width: 140px;

  padding: 13px 22px;

  border-radius: 6px;

  text-decoration: none;

  font-size: 14px;

  font-weight: 600;

  transition:
    background 0.25s ease,
    color 0.25s ease,
    transform 0.25s ease;
}


/* Primary */

.primary-button {
  background: #111827;

  color: #ffffff;

  border: 1px solid #111827;
}

.primary-button:hover {
  background: #374151;

  transform: translateY(-2px);
}


/* Secondary */

.secondary-button {
  background: #ffffff;

  color: #111827;

  border: 1px solid #111827;
}

.secondary-button:hover {
  background: #111827;

  color: #ffffff;

  transform: translateY(-2px);
}


/* =========================
   SOCIAL LINKS
========================= */

.social-links {
  display: flex;

  align-items: center;

  gap: 12px;

  margin-top: 35px;
}

.social-links a {
  width: 38px;
  height: 38px;

  display: flex;

  align-items: center;
  justify-content: center;

  border: 1px solid #d1d5db;

  border-radius: 50%;

  text-decoration: none;

  color: #374151;

  font-size: 12px;

  font-weight: 700;

  transition:
    background 0.2s ease,
    color 0.2s ease,
    transform 0.2s ease;
}

.social-links a:hover {
  background: #111827;

  color: #ffffff;

  border-color: #111827;

  transform: translateY(-3px);
}


/* =========================
   IMAGE
========================= */

.hero-image-container {
  display: flex;

  align-items: center;
  justify-content: center;
}


.image-frame {
  width: min(450px, 100%);

  aspect-ratio: 1 / 1;

  overflow: hidden;

  border: 1px solid #d1d5db;

  background: #f9fafb;
}


.hero-image {
  width: 100%;
  height: 100%;

  object-fit: cover;

  display: block;
}


/* =========================
   SCROLL INDICATOR
========================= */

.scroll-indicator {
  position: absolute;

  bottom: 25px;

  left: 50%;

  transform: translateX(-50%);

  width: 24px;
  height: 36px;

  display: flex;

  justify-content: center;

  text-decoration: none;
}

.scroll-indicator span {
  width: 8px;
  height: 8px;

  border-right: 2px solid #111827;
  border-bottom: 2px solid #111827;

  transform: rotate(45deg);

  animation: scrollDown 1.5s infinite;
}


@keyframes scrollDown {

  0% {
    transform: rotate(45deg) translate(-2px, -2px);
    opacity: 0;
  }

  50% {
    opacity: 1;
  }

  100% {
    transform: rotate(45deg) translate(4px, 4px);
    opacity: 0;
  }

}


/* =========================
   TABLET
========================= */

@media (max-width: 900px) {

  .hero {
    padding: 70px 30px;
  }

  .hero-container {
    grid-template-columns: 1fr;

    gap: 50px;

    text-align: center;
  }

  .hero-content {
    max-width: 700px;

    margin: 0 auto;
  }

  .hero-description {
    margin: 0 auto;
  }

  .hero-buttons {
    justify-content: center;
  }

  .social-links {
    justify-content: center;
  }

  .hero-image-container {
    order: -1;
  }

  .image-frame {
    width: 320px;
  }

}


/* =========================
   MOBILE
========================= */

@media (max-width: 500px) {

  .hero {
    min-height: auto;

    padding: 55px 20px 70px;
  }

  .hero-container {
    gap: 40px;
  }

  .image-frame {
    width: 260px;
  }

  .hero h1 {
    font-size: 44px;

    letter-spacing: -1.5px;
  }

  .hero h2 {
    font-size: 20px;
  }

  .hero-description {
    font-size: 15px;

    line-height: 1.7;
  }

  .hero-buttons {
    flex-direction: column;

    align-items: stretch;

    max-width: 300px;

    margin-left: auto;
    margin-right: auto;
  }

  .primary-button,
  .secondary-button {
    width: 100%;
  }

  .scroll-indicator {
    display: none;
  }

}

</style>