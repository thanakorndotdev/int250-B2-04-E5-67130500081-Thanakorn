<template>
  <div class="flex flex-col gap-1">
    <label class="flex items-start gap-3 cursor-pointer group">
      <div class="relative flex items-center pt-0.5">
        <input
          type="checkbox"
          :checked="modelValue"
          @change="$emit('update:modelValue', $event.target.checked)"
          class="peer h-5 w-5 cursor-pointer appearance-none rounded-md border border-slate-300 bg-white checked:bg-indigo-600 checked:border-indigo-600 focus:outline-none focus:ring-2 focus:ring-indigo-500 transition-all"
        />
        <svg class="absolute w-3.5 h-3.5 text-white opacity-0 peer-checked:opacity-100 pointer-events-none left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"></polyline></svg>
      </div>
      <span class="text-sm text-slate-600 group-hover:text-slate-900 transition-colors">
        {{ label }}
      </span>
    </label>
    <p v-if="error" class="text-xs text-red-500 font-medium mt-1">{{ error }}</p>
  </div>
</template>

<script setup>
defineProps(['label', 'modelValue', 'error']);
defineEmits(['update:modelValue']);
</script>