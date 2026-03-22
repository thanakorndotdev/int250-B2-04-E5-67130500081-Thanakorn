<template>
  <div class="flex flex-col gap-1.5 w-full">
    <label v-if="label" class="text-sm font-semibold text-slate-900">
      {{ label }}
    </label>
    
    <textarea
      :value="modelValue"
      @input="$emit('update:modelValue', $event.target.value)"
      v-bind="$attrs"
      class="w-full px-4 py-2.5 bg-white border border-slate-300 rounded-lg outline-none focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-500 transition-all duration-200 resize-none min-h-[120px] placeholder:text-slate-400"
      :class="{ 'border-red-500 focus:ring-red-100': error }"
    ></textarea>

    <p v-if="description" class="text-[13px] text-slate-500 mb-1">
      {{ description }}
    </p>

    <p v-if="error" class="text-xs text-red-500 font-medium mt-1">{{ error }}</p>
  </div>
</template>

<script setup>
defineProps(['label', 'description', 'modelValue', 'error']);
defineEmits(['update:modelValue']);
</script>