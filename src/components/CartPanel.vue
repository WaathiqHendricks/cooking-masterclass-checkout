<script setup>
import { defineProps, defineEmits } from 'vue'

// eslint-disable-next-line no-unused-vars
const props = defineProps({
  cart: Array,
  taxRate: { type: Number, default: 0.08 }
})

const emit = defineEmits(['updateQty','remove','clear'])

function qtyChanged(id, event) {
  const v = Number(event.target.value)
  if (Number.isNaN(v) || v < 1) return
  emit('updateQty', { id, qty: v })
}

function removeItem(id) { emit('remove', id) }

function clearCart() { emit('clear') }
</script>

<template>
  <aside class="cart-panel">
    <h2>Cart</h2>

    <div v-if="cart.length === 0" class="empty">Your cart is empty</div>

    <ul v-else class="items">
      <li v-for="item in cart" :key="item.id" class="item">
        <div class="left">
          <div class="title">{{ item.title }}</div>
          <div class="price">R{{ (item.price * item.qty).toFixed(2) }}</div>
        </div>

        <div class="right">
          <input type="number" min="1" :value="item.qty" @input="e => qtyChanged(item.id, e)" />
          <button class="remove" @click="removeItem(item.id)">Remove</button>
        </div>
      </li>
    </ul>

    <slot name="summary"></slot>

    <div class="cart-actions">
      <button class="clear" @click="clearCart" :disabled="cart.length===0">Clear Cart</button>
    </div>
  </aside>
</template>

<style scoped>
.cart-panel { border-left: 1px solid var(--color-border, #eee); padding-left:1rem }
.cart-panel h2 { color: #1e90ff }
.items { list-style:none; padding:0; margin:0; display:flex; flex-direction:column; gap:0.75rem }
.item { display:flex; justify-content:space-between; align-items:center }
.left .title { font-weight:600 }
.right { display:flex; gap:0.5rem; align-items:center }
input[type="number"] { width:64px }
.remove { background: transparent; border: 0; color: #c0392b }
.empty { color:#666; font-style:italic }
.cart-actions { margin-top:1rem }
.clear { background:#eee; border:0; padding:0.5rem 0.75rem; border-radius:6px }
</style>
