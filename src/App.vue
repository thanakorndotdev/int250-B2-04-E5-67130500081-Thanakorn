<script setup>
import { computed, reactive, ref } from "vue";

const form = reactive({
  fullName: "",
  studentId: "",
  email: "",
  password: "",
  program: "",
  yearLevel: "",
  bio: "",
  track: "",
  agree: false,
})

const submitted = ref(false)
// เพิ่มตัวแปรควบคุมการแสดง Modal
const showSuccessModal = ref(false)

const programOptions = [
  { label: "Computer Science", value: "CS" },
  { label: "Digital Service Innovation", value: "DSI" },
  { label: "Information Technology", value: "IT" },
  { label: "Software Engineering", value: "SE" },
]

const trackOptions = [
  { label: "Frontend UI Development", value: "frontend" },
  { label: "Backend API Design", value: "backend" },
  { label: "UX/UI Design", value: "ux" },
  { label: "AI for Productivity", value: "ai" },
]

const yearOptions = [
  { label: "Year 1", desc: "Beginner student level", value: "1" },
  { label: "Year 2", desc: "Intermediate foundation", value: "2" },
  { label: "Year 3", desc: "Project-focused stage", value: "3" },
  { label: "Year 4", desc: "Internship or capstone stage", value: "4" },
]

const errors = computed(() => {
  const e = {}
  if (!form.fullName.trim()) e.fullName = "Full name is required."
  if (!form.studentId.trim()) {
    e.studentId = "Student ID is required."
  } else if (!/^\d{11}$/.test(form.studentId)) {
    e.studentId = "Student ID must be 11 digits."
  }
  if (!form.email.trim()) {
    e.email = "Email is required."
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
    e.email = "Please enter a valid email address."
  }
  if (!form.password.trim()) {
    e.password = "Password is required."
  } else if (form.password.length < 8) {
    e.password = "Password must be at least 8 characters."
  }
  if (!form.program) e.program = "Please select your program."
  if (!form.yearLevel) e.yearLevel = "Please select your year level."
  if (!form.track) e.track = "Please choose a workshop track."
  if (!form.agree) e.agree = "You must accept the terms before submitting."
  return e
})

const isFormValid = computed(() => Object.keys(errors.value).length === 0)

function handleReset() {
  form.fullName = ""
  form.studentId = ""
  form.email = ""
  form.password = ""
  form.program = ""
  form.yearLevel = ""
  form.bio = ""
  form.track = ""
  form.agree = false
  submitted.value = false
}

function handleSubmit() {
  submitted.value = true
  if (!isFormValid.value) return
  
  // แทนที่จะใช้ alert ให้แสดง Modal แทน
  showSuccessModal.value = true
}

// ฟังก์ชันสำหรับปิด Modal และล้างค่าในฟอร์ม
function closeModal() {
  showSuccessModal.value = false
  handleReset()
}
</script>

<template>
  <div class="min-h-screen bg-[#f8fafc] py-12 px-4 flex justify-center font-sans relative">
    
    <div class="w-full max-w-[850px] bg-white border border-gray-200 rounded-xl shadow-sm">
      <div class="p-8 pb-6">
        <p class="text-[13px] font-bold text-blue-500 uppercase tracking-wider mb-2">Hands-on Lab</p>
        <h1 class="text-[28px] font-bold text-slate-900 tracking-tight">Student Workshop Registration Form</h1>
        <p class="mt-2 text-[15px] text-slate-500">
          Practice styling form controls, focus states, and validation feedback with Vue.js and Tailwind CSS.
        </p>
      </div>

      <form @submit.prevent="handleSubmit" class="px-8 pb-8 space-y-6">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div>
            <label class="block text-[13px] font-medium text-gray-700 mb-1.5">Full Name <span class="text-red-500">*</span></label>
            <input type="text" v-model="form.fullName" placeholder="Enter your full name"
              :class="['w-full rounded-md border px-3 py-2 text-sm transition-colors focus:outline-none focus:ring-1', 
                form.fullName ? 'bg-blue-50/50 border-blue-400 focus:ring-blue-500 text-slate-800' : 'bg-white border-gray-300 focus:border-blue-500 focus:ring-blue-500 placeholder:text-gray-400']" />
            <p v-if="submitted && errors.fullName" class="mt-1 text-xs text-red-500">{{ errors.fullName }}</p>
          </div>
          <div>
            <label class="block text-[13px] font-medium text-gray-700 mb-1.5">Student ID <span class="text-red-500">*</span></label>
            <input type="text" v-model="form.studentId" placeholder="e.g. 66012345671"
              :class="['w-full rounded-md border px-3 py-2 text-sm transition-colors focus:outline-none focus:ring-1', 
                form.studentId ? 'bg-blue-50/50 border-blue-400 focus:ring-blue-500 text-slate-800' : 'bg-white border-gray-300 focus:border-blue-500 focus:ring-blue-500 placeholder:text-gray-400']" />
            <p v-if="submitted && errors.studentId" class="mt-1 text-xs text-red-500">{{ errors.studentId }}</p>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div>
            <label class="block text-[13px] font-medium text-gray-700 mb-1.5">Email <span class="text-red-500">*</span></label>
            <input type="email" v-model="form.email" placeholder="yourname@example.com"
              :class="['w-full rounded-md border px-3 py-2 text-sm transition-colors focus:outline-none focus:ring-1', 
                form.email ? 'bg-blue-50/50 border-blue-400 focus:ring-blue-500 text-slate-800' : 'bg-white border-gray-300 focus:border-blue-500 focus:ring-blue-500 placeholder:text-gray-400']" />
            <p v-if="submitted && errors.email" class="mt-1 text-xs text-red-500">{{ errors.email }}</p>
          </div>
          <div>
            <label class="block text-[13px] font-medium text-gray-700 mb-1.5">Password <span class="text-red-500">*</span></label>
            <input type="password" v-model="form.password" placeholder="At least 8 characters"
              :class="['w-full rounded-md border px-3 py-2 text-sm transition-colors focus:outline-none focus:ring-1', 
                form.password ? 'bg-blue-50/50 border-blue-400 focus:ring-blue-500 text-slate-800' : 'bg-white border-gray-300 focus:border-blue-500 focus:ring-blue-500 placeholder:text-gray-400']" />
            <p v-if="submitted && errors.password" class="mt-1 text-xs text-red-500">{{ errors.password }}</p>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div>
            <label class="block text-[13px] font-medium text-gray-700 mb-1.5">Program / Major <span class="text-red-500">*</span></label>
            <select v-model="form.program"
              :class="['w-full rounded-md border px-3 py-2 text-sm transition-colors focus:outline-none focus:ring-1', 
                form.program ? 'bg-blue-50/50 border-blue-400 focus:ring-blue-500 text-slate-800' : 'bg-white border-gray-300 focus:border-blue-500 focus:ring-blue-500 text-gray-500']">
              <option value="" disabled selected>Select your program</option>
              <option v-for="opt in programOptions" :key="opt.value" :value="opt.value">{{ opt.label }}</option>
            </select>
            <p v-if="submitted && errors.program" class="mt-1 text-xs text-red-500">{{ errors.program }}</p>
          </div>
          <div>
            <label class="block text-[13px] font-medium text-gray-700 mb-1.5">Workshop Track <span class="text-red-500">*</span></label>
            <select v-model="form.track"
              :class="['w-full rounded-md border px-3 py-2 text-sm transition-colors focus:outline-none focus:ring-1', 
                form.track ? 'bg-blue-50/50 border-blue-400 focus:ring-blue-500 text-slate-800' : 'bg-white border-gray-300 focus:border-blue-500 focus:ring-blue-500 text-gray-500']">
              <option value="" disabled selected>Select a track</option>
              <option v-for="opt in trackOptions" :key="opt.value" :value="opt.value">{{ opt.label }}</option>
            </select>
            <p v-if="submitted && errors.track" class="mt-1 text-xs text-red-500">{{ errors.track }}</p>
          </div>
        </div>
        
        <div>
          <label class="block text-[13px] font-medium text-gray-700 mb-2">Year Level <span class="text-red-500">*</span></label>
          <div class="grid grid-cols-1 md:grid-cols-4 gap-3">
            <label v-for="option in yearOptions" :key="option.value" 
              :class="['relative flex cursor-pointer rounded-lg border p-3 shadow-sm focus:outline-none transition-all',
                form.yearLevel === option.value ? 'bg-blue-50/50 border-blue-500 ring-1 ring-blue-500' : 'bg-white border-gray-200 hover:border-blue-300']">
              <div class="flex flex-col w-full">
                <div class="flex justify-between items-center w-full">
                  <span class="block text-[13px] font-semibold text-slate-800">{{ option.label }}</span>
                  <input type="radio" v-model="form.yearLevel" :value="option.value" class="h-3.5 w-3.5 border-gray-300 text-blue-600 focus:ring-blue-600 cursor-pointer" />
                </div>
                <span class="mt-1 block text-[11px] text-gray-500 leading-tight">{{ option.desc }}</span>
              </div>
            </label>
          </div>
          <p v-if="submitted && errors.yearLevel" class="mt-1 text-xs text-red-500">{{ errors.yearLevel }}</p>
        </div>

        <div>
          <label class="block text-[13px] font-medium text-gray-700 mb-1.5">Short Bio</label>
          <div class="relative">
            <textarea v-model="form.bio" rows="3" maxlength="200" placeholder="Tell us about your interests..."
              :class="['w-full rounded-md border px-3 py-2 text-sm transition-colors focus:outline-none focus:ring-1 resize-none', 
                form.bio ? 'bg-blue-50/50 border-blue-400 focus:ring-blue-500 text-slate-800' : 'bg-white border-gray-300 focus:border-blue-500 focus:ring-blue-500 placeholder:text-gray-400']"></textarea>
          </div>
          <div class="flex justify-between items-center mt-1">
            <p class="text-[12px] text-gray-500">Optional: briefly describe your interests or previous experience.</p>
            <p class="text-[12px] text-gray-400">{{ form.bio.length }} / 200</p>
          </div>
        </div>

        <div class="pt-2">
          <label class="flex items-start cursor-pointer">
            <div class="flex items-center h-5">
              <input type="checkbox" v-model="form.agree" class="w-4 h-4 border border-gray-300 rounded bg-white checked:bg-blue-600 checked:border-blue-600 focus:ring-2 focus:ring-blue-200 transition duration-200 mt-0.5 cursor-pointer" />
            </div>
            <div class="ml-2.5">
              <span class="text-[13px] text-gray-700">I confirm that the information provided is correct and I agree to participate in the workshop activities.</span>
            </div>
          </label>
          <p v-if="submitted && errors.agree" class="mt-1 text-xs text-red-500">{{ errors.agree }}</p>
        </div>

        <div class="pt-6 border-t border-gray-100 flex flex-col md:flex-row md:items-center justify-between gap-4">
          <p class="text-[13px] text-slate-500">
            <span class="font-semibold text-gray-700">Tip:</span> Try submitting with empty fields to test validation feedback.
          </p>
          <div class="flex items-center gap-3">
            <button type="button" @click="handleReset"
              class="px-5 py-2 text-[13px] font-medium text-gray-600 bg-white border border-gray-200 rounded-lg hover:bg-gray-50 hover:text-gray-900 transition-colors focus:outline-none focus:ring-2 focus:ring-offset-1 focus:ring-blue-500">
              Reset Form
            </button>
            
            <button type="submit"
              :disabled="!isFormValid"
              class="px-5 py-2 text-[13px] font-semibold text-white bg-[#1d4ed8] rounded-lg transition-colors focus:outline-none focus:ring-2 focus:ring-offset-1 focus:ring-blue-500 shadow-sm hover:bg-blue-800 disabled:bg-gray-200 disabled:text-gray-400 disabled:cursor-not-allowed disabled:shadow-none">
              Submit Registration
            </button>
          </div>
        </div>
        
      </form>
    </div>

    <div v-if="showSuccessModal" class="fixed inset-0 z-50 flex items-center justify-center bg-slate-900/40 backdrop-blur-[2px] p-4 transition-opacity">
      <div class="bg-white rounded-2xl shadow-xl w-full max-w-[500px] p-8">
        
        <div class="w-[52px] h-[52px] rounded-full bg-[#dcfce7] flex items-center justify-center mb-5">
          <svg class="w-7 h-7 text-[#22c55e]" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M5 13l4 4L19 7"></path>
          </svg>
        </div>

        <h3 class="text-[22px] font-bold text-slate-900 mb-2 tracking-tight">Registration Submitted</h3>
        <p class="text-[15px] text-slate-500">Your workshop registration has been recorded successfully.</p>

        <div class="mt-8 flex justify-end">
          <button @click="closeModal" 
            class="px-6 py-2 bg-[#16a34a] text-white font-semibold rounded-lg hover:bg-green-700 transition-colors focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-green-500 shadow-sm">
            Close
          </button>
        </div>
      </div>
    </div>

  </div>
</template>