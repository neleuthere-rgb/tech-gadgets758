<script setup>
defineProps({
  totalTopics: {
    type: Number,
    required: true
  },
  savedCount: {
    type: Number,
    required: true
  }
})
</script>

<template>
  <header class="hero">
    <p class="eyebrow">Technology Intelligence Hub</p>
    <h1>Track emerging tech with clarity and confidence.</h1>
    <p class="intro">
      Explore practical insights, compare maturity, and save trends that matter for product, engineering,
      and innovation decisions.
    </p>

    <div class="hero-stats" aria-label="Site statistics">
      <article>
        <h2>{{ totalTopics }}</h2>
        <p>Tech Topics</p>
      </article>
      <article>
        <h2>{{ savedCount }}</h2>
        <p>Saved Ideas</p>
      </article>
      <article>
        <h2>2026</h2>
        <p>Current Focus Year</p>
      </article>
    </div>
  </header>
</template>

<style scoped>
.hero {
  position: relative;
  overflow: hidden;
  border-radius: 28px;
  padding: clamp(1.5rem, 3vw, 2.5rem);
  background: linear-gradient(130deg, #073b4c, #0b6e4f 45%, #f4f1de 140%);
  color: #f8f7f2;
  box-shadow: 0 18px 50px rgba(6, 18, 28, 0.28);
}

.hero::after {
  content: '';
  position: absolute;
  inset: auto -40px -80px auto;
  width: 260px;
  height: 260px;
  border-radius: 50%;
  background: radial-gradient(circle at center, rgba(255, 209, 102, 0.55), rgba(255, 209, 102, 0));
}

.eyebrow {
  display: inline-block;
  margin-bottom: 0.85rem;
  border-radius: 999px;
  padding: 0.3rem 0.9rem;
  font-size: 0.75rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  background: rgba(248, 247, 242, 0.2);
}

h1 {
  margin: 0;
  max-width: 18ch;
  font-size: clamp(1.85rem, 4vw, 3rem);
  line-height: 1.08;
}

.intro {
  margin-top: 1rem;
  max-width: 60ch;
  color: rgba(248, 247, 242, 0.9);
}

.hero-stats {
  margin-top: 1.4rem;
  display: grid;
  gap: 0.8rem;
  grid-template-columns: repeat(auto-fit, minmax(135px, 1fr));
}

.hero-stats article {
  border: 1px solid rgba(248, 247, 242, 0.25);
  border-radius: 14px;
  padding: 0.85rem;
  backdrop-filter: blur(8px);
  background: rgba(0, 0, 0, 0.12);
}

.hero-stats h2 {
  font-size: 1.6rem;
  line-height: 1;
}

.hero-stats p {
  margin-top: 0.35rem;
  font-size: 0.82rem;
  color: rgba(248, 247, 242, 0.88);
}
</style>
