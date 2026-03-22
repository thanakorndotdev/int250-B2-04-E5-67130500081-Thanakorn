<template>
  <div class="flex flex-col gap-1.5 w-full">
    <label v-if="label" class="text-sm font-semibold text-slate-700">
      {{ label }}
    </label>

    <div class="relative">
      <input
        :type="type || 'text'"
        :value="modelValue"
        @input="$emit('update:modelValue', $event.target.value)"
        v-bind="$attrs"
        class="w-full px-4 py-2.5 bg-white border rounded-lg outline-none transition-all duration-200 placeholder:text-slate-400"
        :class="[
          error 
            ? 'border-red-500 focus:ring-2 focus:ring-red-100 focus:border-red-500' 
            : 'border-slate-300 focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-500'
        ]"
      />
    </div>

    <transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="transform -translate-y-1 opacity-0"
      enter-to-class="transform translate-y-0 opacity-100"
    >
      <p v-if="error" class="text-xs text-red-500 font-medium">
        {{ error }}
      </p>
    </transition>
  </div>
</template>

<script setup>
defineProps({
  label: String,
  modelValue: [String, Number],
  type: {
    type: String,
    default: 'text'
  },
  error: String
});

defineEmits(['update:modelValue']);
</script>