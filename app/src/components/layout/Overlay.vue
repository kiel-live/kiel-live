<template>
  <transition name="fade">
    <div v-if="isOpen" class="absolute top-0 left-0 z-10 flex h-full min-h-0 w-full bg-white dark:bg-neutral-800">
      <slot />
    </div>
  </transition>
</template>

<script setup lang="ts">
defineProps<{
  isOpen: boolean;
}>();
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition:
    opacity 0.3s ease,
    transform 0.3s ease,
    height 0.3s ease;
}

.fade-enter-to,
.fade-leave-from {
  transform: translateY(0%);
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(-5%);
  height: 105% !important;
}

@media (prefers-reduced-motion: reduce) {
  .fade-enter-active,
  .fade-leave-active {
    transition: opacity 0.3s ease;
  }

  .fade-enter-from,
  .fade-leave-to {
    transform: none;
    height: 100% !important;
  }
}
</style>
