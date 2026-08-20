<template>
  <div class="contact-info">

    <h3>
      Let's Connect
    </h3>

    <p class="contact-description">
      Have a project, opportunity or question?
      Feel free to get in touch with me.
    </p>

    <div class="info-list">

      <div class="info-item">

        <div class="info-icon">
          @
        </div>

        <div>
          <span>Email</span>
          <a href="mailto:meesammalik998@gmail.com">
            meesammalik998@gmail.com
          </a>
        </div>

      </div>


      <div class="info-item">

        <div class="info-icon">
          ☎
        </div>

        <div>
          <span>Phone</span>
          <a href="tel:9021776808">
            9021776808
          </a>
        </div>

      </div>


      <div class="info-item">

        <div class="info-icon">
          📍
        </div>

        <div>
          <span>Location</span>
          <p>India</p>
        </div>

      </div>

    </div>

  </div>
</template>

<style scoped>

.contact-info h3 {
  margin: 0 0 15px;

  font-size: 30px;

  color: #111827;
}

.contact-description {
  max-width: 420px;

  margin: 0 0 35px;

  font-size: 15px;

  line-height: 1.7;

  color: #6b7280;
}

.info-list {
  display: flex;

  flex-direction: column;

  gap: 22px;
}

.info-item {
  display: flex;

  align-items: center;

  gap: 15px;
}

.info-icon {
  width: 42px;
  height: 42px;

  flex-shrink: 0;

  display: flex;

  align-items: center;
  justify-content: center;

  border: 1px solid #d1d5db;

  border-radius: 7px;

  font-size: 14px;
}

.info-item span {
  display: block;

  margin-bottom: 4px;

  font-size: 12px;

  font-weight: 600;

  color: #6b7280;
}

.info-item a,
.info-item p {
  margin: 0;

  font-size: 14px;

  color: #111827;

  text-decoration: none;
}

.info-item a:hover {
  text-decoration: underline;
}

</style>