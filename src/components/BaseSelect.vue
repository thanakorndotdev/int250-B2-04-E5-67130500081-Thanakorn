<template>
  <div class="flex flex-col gap-1.5 w-full">
    <label v-if="label" class="text-sm font-semibold text-slate-700">{{ label }}</label>
    <select
      :value="modelValue"
      @change="$emit('update:modelValue', $event.target.value)"
      class="w-full px-4 py-2.5 bg-white border rounded-lg outline-none transition-all duration-200 cursor-pointer"
      :class="error ? 'border-red-500 focus:ring-2 focus:ring-red-200' : 'border-slate-300 focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500'"
    >
      <option value="" disabled selected>{{ placeholder || 'Select an option' }}</option>
      
      <option v-for="opt in options" :key="opt.value" :value="opt.value">
        {{ opt.label }}
      </option>
    </select>
    <p v-if="error" class="text-xs text-red-500 font-medium">{{ error }}</p>
  </div>
</template>

<script setup>
// เพิ่ม placeholder เข้าไปใน Props
defineProps(['label', 'modelValue', 'options', 'error', 'placeholder']);
defineEmits(['update:modelValue']);
</script>