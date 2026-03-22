<template>
  <div class="flex flex-col gap-3 w-full">
    <label v-if="label" class="text-sm font-semibold text-slate-700">{{ label }}</label>
    <div class="grid grid-cols-1 sm:grid-cols-4 gap-3">
      <label 
        v-for="opt in options" :key="opt.value"
        class="flex items-center gap-3 p-3 border rounded-xl cursor-pointer transition-all duration-200 hover:bg-slate-50"
        :class="modelValue === opt.value ? 'border-indigo-600 bg-indigo-50 ring-1 ring-indigo-600' : 'border-slate-200'"
      >
        <input
          type="radio"
          :name="label"
          :value="opt.value"
          :checked="modelValue === opt.value"
          @change="$emit('update:modelValue', opt.value)"
          class="w-4 h-4 text-indigo-600 focus:ring-indigo-500"
        />
        <span class="text-sm font-medium text-slate-700">{{ opt.label }}</span>
      </label>
    </div>
    <p v-if="error" class="text-xs text-red-500 font-medium">{{ error }}</p>
  </div>
</template>

<script setup>
defineProps(['label', 'modelValue', 'options', 'error']);
defineEmits(['update:modelValue']);
</script>