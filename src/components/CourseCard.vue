<script setup>
import { defineProps, defineEmits } from 'vue'

const props = defineProps({
  course: Object
})

const emit = defineEmits(['add'])

function add() {
  emit('add', props.course)
}
</script>

<template>
  <article class="course-card">
    <div class="card-top">
      <h3>{{ course.title }}</h3>
      <div class="price">R{{ course.price.toFixed(2) }}</div>
    </div>

    <p class="desc">{{ course.description }}</p>

    <div class="card-actions">
      <button class="add" :disabled="course.soldOut" @click="add">
        <span v-if="course.soldOut">Sold Out</span>
        <span v-else>Add to Cart</span>
      </button>
      <small class="meta">Duration: {{ course.duration }}</small>
    </div>
  </article>
</template>

<style scoped>
.course-card {
  border: 1px solid var(--color-border, #e6e6e6);
  padding: 1rem;
  border-radius: 8px;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}
.card-top {
  display:flex;
  justify-content: space-between;
  align-items: center;
}
.card-top h3 { color: #1e90ff }
.price { font-weight:700 }
.desc { color: var(--color-muted, #666); font-size: 0.95rem }
.card-actions { display:flex; justify-content: space-between; align-items:center }
button.add { background: #1e90ff; color: #fff; border: 0; padding: 0.5rem 0.75rem; border-radius: 6px }
button.add[disabled] { background: #ccc }
.meta { color: #999 }
</style>
