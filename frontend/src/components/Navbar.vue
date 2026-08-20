<template>
  <header class="navbar">
    <div class="navbar-container">

      <!-- Logo -->
      <a href="#" class="logo" @click="closeMenu">
        <span class="logo-mark">M</span>
        <span class="logo-text">Meesam Malik</span>
      </a>

      <!-- Desktop Navigation -->
      <nav class="nav-links">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#experience">Experience</a>
        <a href="#contact">Contact</a>
      </nav>

      <!-- Download CV -->
      <a href="/resume.pdf" class="cv-button" download>
        Download CV
      </a>

      <!-- Mobile Menu Button -->
      <button
        class="menu-button"
        @click="toggleMenu"
        :aria-expanded="menuOpen"
        aria-label="Toggle navigation menu"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>

    </div>

    <!-- Mobile Navigation -->
    <nav v-if="menuOpen" class="mobile-nav">
      <a href="#home" @click="closeMenu">Home</a>
      <a href="#about" @click="closeMenu">About</a>
      <a href="#skills" @click="closeMenu">Skills</a>
      <a href="#projects" @click="closeMenu">Projects</a>
      <a href="#experience" @click="closeMenu">Experience</a>
      <a href="#contact" @click="closeMenu">Contact</a>

      <a
        href="/resume.pdf"
        class="mobile-cv-button"
        download
        @click="closeMenu"
      >
        Download CV
      </a>
    </nav>

  </header>
</template>

<script setup>
import { ref } from "vue"

const menuOpen = ref(false)

const toggleMenu = () => {
  menuOpen.value = !menuOpen.value
}

const closeMenu = () => {
  menuOpen.value = false
}
</script>

<style scoped>

* {
  box-sizing: border-box;
}

.navbar {
  width: 100%;
  background: #ffffff;
  border-bottom: 1px solid #e5e7eb;
  position: sticky;
  top: 0;
  z-index: 1000;
}

.navbar-container {
  max-width: 1200px;
  height: 72px;
  margin: 0 auto;
  padding: 0 30px;

  display: flex;
  align-items: center;
  justify-content: space-between;
}

/* =========================
   LOGO
========================= */

.logo {
  display: flex;
  align-items: center;
  gap: 10px;

  text-decoration: none;
  color: #111827;
  font-weight: 700;
}

.logo-mark {
  width: 38px;
  height: 38px;

  display: flex;
  align-items: center;
  justify-content: center;

  border: 2px solid #111827;
  border-radius: 8px;

  font-size: 18px;
}

.logo-text {
  font-size: 17px;
}

/* =========================
   DESKTOP NAVIGATION
========================= */

.nav-links {
  display: flex;
  align-items: center;
  gap: 28px;
}

.nav-links a {
  text-decoration: none;
  color: #374151;
  font-size: 14px;
  font-weight: 500;

  transition: color 0.2s ease;
}

.nav-links a:hover {
  color: #111827;
}

/* =========================
   CV BUTTON
========================= */

.cv-button {
  padding: 10px 18px;

  border: 1px solid #111827;
  border-radius: 6px;

  text-decoration: none;
  color: #111827;

  font-size: 14px;
  font-weight: 600;

  transition: all 0.2s ease;
}

.cv-button:hover {
  background: #111827;
  color: #ffffff;
}

/* =========================
   MOBILE MENU BUTTON
========================= */

.menu-button {
  display: none;

  width: 40px;
  height: 40px;

  border: 1px solid #d1d5db;
  border-radius: 6px;

  background: #ffffff;

  cursor: pointer;

  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 5px;
}

.menu-button span {
  width: 20px;
  height: 2px;
  background: #111827;
}

/* =========================
   MOBILE NAVIGATION
========================= */

.mobile-nav {
  display: none;
}

/* =========================
   RESPONSIVE
========================= */

@media (max-width: 900px) {

  .nav-links,
  .cv-button {
    display: none;
  }

  .menu-button {
    display: flex;
  }

  .mobile-nav {
    display: flex;

    flex-direction: column;

    padding: 15px 30px 25px;

    border-top: 1px solid #e5e7eb;
    background: #ffffff;
  }

  .mobile-nav a {
    padding: 13px 0;

    text-decoration: none;
    color: #374151;

    font-size: 15px;
    font-weight: 500;

    border-bottom: 1px solid #f3f4f6;
  }

  .mobile-nav a:hover {
    color: #111827;
  }

  .mobile-cv-button {
    margin-top: 12px;

    text-align: center;

    border: 1px solid #111827 !important;
    border-radius: 6px;
  }
}

@media (max-width: 500px) {

  .navbar-container {
    height: 65px;
    padding: 0 18px;
  }

  .logo-text {
    font-size: 15px;
  }

  .logo-mark {
    width: 34px;
    height: 34px;
    font-size: 16px;
  }

  .mobile-nav {
    padding-left: 18px;
    padding-right: 18px;
  }
}

</style>