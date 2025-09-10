<script setup></script>

<template>
  <button class="button">
    <!-- <span>
      <slot name="icon" />
    </span> -->
    <slot />
  </button>
</template>

<style scoped>
.button {
  display: flex;
  align-items: center;
  gap: 9px;
  border: none;
  border-radius: 10px;
  background: var(--gradient);
  padding: 14px;
  font-family: var(--font);
  font-size: 20px;
  font-weight: 600;
  color: var(--primary);
  cursor: pointer;
}
.button:hover {
  background: var(--gradient-inverted);
}
</style>
