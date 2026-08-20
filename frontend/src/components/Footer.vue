<template>
  <footer class="footer">

    <div class="footer-container">

      <!-- Brand -->
      <div class="footer-brand">

        <a href="#home" class="footer-logo">
          Meesam Malik
        </a>

        <p>
          Data Science Enthusiast passionate about
          technology, data and problem-solving.
        </p>

      </div>


      <!-- Quick Links -->
      <div class="footer-column">

        <h3>
          Quick Links
        </h3>

        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#experience">Experience</a>
        <a href="#contact">Contact</a>

      </div>


      <!-- Connect -->
      <div class="footer-column">

        <h3>
          Connect
        </h3>

        <a
          href="https://www.linkedin.com"
          target="_blank"
          rel="noopener noreferrer"
        >
          LinkedIn
        </a>

        <a
          href="https://github.com"
          target="_blank"
          rel="noopener noreferrer"
        >
          GitHub
        </a>

        <a href="mailto:meesammalik998@gmail.com">
          Email
        </a>

      </div>

    </div>


    <!-- Bottom -->
    <div class="footer-bottom">

      <p>
        © {{ currentYear }} Meesam Malik. All Rights Reserved.
      </p>

    </div>

  </footer>
</template>

<script setup>

const currentYear = new Date().getFullYear()

</script>

<style scoped>

.footer {
  background: #111827;

  color: #ffffff;

  padding-top: 65px;
}

.footer-container {
  max-width: 1100px;

  margin: 0 auto;

  padding: 0 30px 55px;

  display: grid;

  grid-template-columns:
    2fr 1fr 1fr;

  gap: 60px;
}

.footer-logo {
  display: inline-block;

  margin-bottom: 15px;

  color: #ffffff;

  font-size: 20px;

  font-weight: 700;

  text-decoration: none;
}

.footer-brand p {
  max-width: 350px;

  margin: 0;

  color: #9ca3af;

  font-size: 14px;

  line-height: 1.7;
}

.footer-column {
  display: flex;

  flex-direction: column;

  gap: 11px;
}

.footer-column h3 {
  margin: 0 0 10px;

  font-size: 15px;

  color: #ffffff;
}

.footer-column a {
  width: fit-content;

  color: #9ca3af;

  text-decoration: none;

  font-size: 13px;

  transition: color 0.2s ease;
}

.footer-column a:hover {
  color: #ffffff;
}

.footer-bottom {
  border-top: 1px solid #374151;

  padding: 20px 30px;

  text-align: center;
}

.footer-bottom p {
  margin: 0;

  color: #9ca3af;

  font-size: 12px;
}

@media (max-width: 700px) {

  .footer-container {
    grid-template-columns: 1fr 1fr;

    gap: 40px;
  }

  .footer-brand {
    grid-column: 1 / -1;
  }

}

@media (max-width: 500px) {

  .footer-container {
    grid-template-columns: 1fr;

    padding: 0 20px 45px;
  }

  .footer-brand {
    grid-column: auto;
  }

}

</style>