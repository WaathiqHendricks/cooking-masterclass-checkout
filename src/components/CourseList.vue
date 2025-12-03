<script setup>
import { defineProps, defineEmits } from 'vue'
import CourseCard from './CourseCard.vue'

// eslint-disable-next-line no-unused-vars
const props = defineProps({
  courses: Array
})

// eslint-disable-next-line no-unused-vars
const emit = defineEmits(['add'])
</script>

<template>
  <section class="course-list">
    <div class="grid">
      <CourseCard v-for="course in courses" :key="course.id" :course="course" @add="$emit('add', $event)" />
    </div>
  </section>
</template>

<style scoped>
.grid { display: grid; grid-template-columns: repeat(1, 1fr); gap: 1rem }
@media (min-width: 700px) {
  .grid { grid-template-columns: repeat(2, 1fr) }
}
@media (min-width: 1100px) {
  .grid { grid-template-columns: repeat(3, 1fr) }
}
</style>
