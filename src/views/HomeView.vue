<script setup>
import { ref, computed, watch } from 'vue'
import CourseList from '../components/CourseList.vue'
import CartPanel from '../components/CartPanel.vue'

const TAX_RATE = 0.08

const defaultCourses = [
  { id: 'c1', title: 'Samosa Pros', description: 'Learn to make the samosa with filling of your choice', price: 120, duration: '1h', soldOut: false },
  { id: 'c2', title: 'Braaing with Brian', description: 'Kom duer as jy wil die braai master wil wees', price: 150, duration: '2h', soldOut: false },
  { id: 'c3', title: 'Master of The Great Gatsby', description: 'Leonardo de Caprio would want your gatsby', price: 220, duration: '1.5h', soldOut: true },
  { id: 'c4', title: 'Roti Roller Salomies', description: 'Juicy filled, premium mutton or chicken salomies', price: 200, duration: '1.5h', soldOut: false },
  { id: 'c5', title: 'Koeksister Master', description: 'From the heart of the Cape Malay Tradition, learn to make the best koeksisters for your sundays', price: 100, duration: '2h', soldOut: true }
]

const courses = ref(defaultCourses)

const cart = ref([])

try {
  const saved = localStorage.getItem('cm_cart')
  if (saved) cart.value = JSON.parse(saved)
// eslint-disable-next-line no-unused-vars
} catch (e) {
  // ignore
}

watch(cart, (nv) => {
  // eslint-disable-next-line no-unused-vars
  try { localStorage.setItem('cm_cart', JSON.stringify(nv)) } catch (e) { /* empty */ }
}, { deep: true })

function addToCart(course) {
  if (course.soldOut) return
  const existing = cart.value.find(i => i.id === course.id)
  if (existing) {
    existing.qty += 1
  } else {
    cart.value.push({ id: course.id, title: course.title, price: course.price, qty: 1 })
  }
}

function updateQty({ id, qty }) {
  const it = cart.value.find(i => i.id === id)
  if (!it) return
  it.qty = qty
}

function removeItem(id) {
  cart.value = cart.value.filter(i => i.id !== id)
}

function clearCart() { cart.value = [] }

const subtotal = computed(() => cart.value.reduce((s, i) => s + i.price * i.qty, 0))
const tax = computed(() => subtotal.value * TAX_RATE)
const total = computed(() => subtotal.value + tax.value)
</script>

<template>
  <main class="checkout-layout">
    <section class="catalog">
      <h1>Cooking Masterclass — Courses</h1>
      <CourseList :courses="courses" @add="addToCart" />
    </section>

    <CartPanel :cart="cart" :taxRate="TAX_RATE" @updateQty="updateQty" @remove="removeItem" @clear="clearCart">
      <template #summary>
        <div class="summary">
          <div class="line"><span>Subtotal</span><span>R{{ subtotal.toFixed(2) }}</span></div>
          <div class="line"><span>Tax ({{ Math.round(TAX_RATE*100) }}%)</span><span>R{{ tax.toFixed(2) }}</span></div>
          <div class="line total"><span>Total</span><span>R{{ total.toFixed(2) }}</span></div>
        </div>
      </template>
    </CartPanel>
  </main>
</template>

<style scoped>
.checkout-layout { display:flex; gap:1.5rem; align-items:flex-start }
.catalog { flex: 1 }
.catalog h1 { color: #1e90ff }
.cart-panel { width: 360px }
.summary { margin-top:1rem; border-top:1px solid #eee; padding-top:1rem }
.line { display:flex; justify-content:space-between; margin-bottom:0.5rem }
.line.total { font-weight:700 }

@media (max-width: 900px) {
  .checkout-layout { flex-direction:column }
  .cart-panel { width:100% }
}
</style>
