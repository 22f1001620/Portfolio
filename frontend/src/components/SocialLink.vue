<template>
  <div class="social-links">

    <!-- LinkedIn -->
    <a
      href="https://www.linkedin.com"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="LinkedIn"
      class="social-link"
    >
      in
    </a>

    <!-- GitHub -->
    <a
      href="https://github/22f1001620"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="GitHub"
      class="social-link github"
    >
      Git
    </a>

    <!-- Email -->
    <a
      href="mailto:meesammalik897@gmail.com"
      aria-label="Email"
      class="social-link"
    >
      @
    </a>

  </div>
</template>

<style scoped>

.social-links {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-top: 35px;
}

.social-link {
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

  transition: all 0.25s ease;
}

.social-link:hover {
  background: #111827;
  color: #ffffff;
  border-color: #111827;

  transform: translateY(-3px);
}

@media (max-width: 900px) {
  .social-links {
    justify-content: center;
  }
}

</style>