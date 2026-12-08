<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Single data source fetch
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback empty structure
const b = computed(() => rawData.value || {})

// Helper sanitizers & cleaners
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Mishkat Dental Care Centre')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const bizCategories = computed(() => safeArray<string>(b.value?.categories))
const bizPhone = computed(() => cleanString(b.value?.phone) || '+92 322 3646066')
const bizWebsite = computed(() => cleanString(b.value?.web_site))
const bizThumbnail = computed(() => cleanString(b.value?.thumbnail))
const bizImages = computed(() => safeArray<string>(b.value?.images))

const addressObj = computed(() => b.value?.complete_address || {})
const streetAddr = computed(() => cleanString(addressObj.value?.street))
const cityAddr = computed(() => cleanString(addressObj.value?.city) || 'Karachi')
const countryAddr = computed(() => cleanString(addressObj.value?.country) || 'PK')
const boroughAddr = computed(() => cleanString(addressObj.value?.borough))
const fullAddressStr = computed(() => cleanString(b.value?.address) || [streetAddr.value, boroughAddr.value, cityAddr.value].filter(Boolean).join(', '))

const lat = computed(() => safeNumber(b.value?.latitude) ?? 24.8607343)
const lon = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude) ?? 67.0011364)

const openHours = computed(() => b.value?.open_hours || {})
const hasOpenHours = computed(() => Object.keys(openHours.value).length > 0)

// Active day highlight
const currentDayName = ref<string>('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDayName.value = days[new Date().getDay()] || ''
})

// Mobile menu & Modal state
const mobileMenuOpen = ref(false)

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

function handleContactSubmit() {
  formError.value = ''
  const name = cleanString(form.value.name)
  const email = cleanString(form.value.email)
  const phone = cleanString(form.value.phone)
  const message = cleanString(form.value.message)

  if (form.value.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!name) {
    formError.value = 'Please enter your name.'
    return
  }
  if (!email || !email.includes('@')) {
    formError.value = 'Please enter a valid email address.'
    return
  }
  if (!message) {
    formError.value = 'Please enter your message or inquiry.'
    return
  }

  const recipientEmail = 'info@mishkatdental.example' // fallback or general inquiry
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone}\n\nMessage:\n${message}`)

  window.location.href = `mailto:${recipientEmail}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

// SEO & Head Metadata
const metaTitle = computed(() => `${bizTitle.value} | ${bizCategory.value} in ${cityAddr.value}`)
const metaDescription = computed(() => `Professional dental care services at ${bizTitle.value} in ${cityAddr.value}. Expert oral hygiene, check-ups, and patient-focused treatments.`)

useSeoMeta({
  title: metaTitle,
  description: metaDescription,
  ogTitle: metaTitle,
  ogDescription: metaDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle,
  twitterDescription: metaDescription
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Images
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased [--brand:#0284c7] [--brand-dark:#0369a1] [--brand-soft:#f0f9ff] [--brand-ink:#0369a1]" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-slate-900 shadow-md">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg shadow-xs group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-activity" class="size-6" />
          </div>
          <div>
            <span class="font-bold text-lg tracking-tight text-slate-900 block leading-tight">{{ bizTitle }}</span>
            <span class="text-xs text-slate-500 font-medium">{{ bizCategory }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand-ink) transition-colors">Contact</a>
        </nav>

        <!-- Desktop Action -->
        <div class="hidden md:flex items-center gap-4">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-slate-700 hover:text-(--brand-ink) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <UButton as="a" href="#contact" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-5 rounded-xl shadow-xs transition-all">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden size-10 rounded-xl border border-slate-200 flex items-center justify-center text-slate-700 hover:bg-slate-100 transition-colors"
          aria-label="Toggle navigation menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-5" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3 shadow-lg">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Services</a>
        <a @click="mobileMenuOpen = false" href="#hours" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Hours</a>
        <a @click="mobileMenuOpen = false" href="#location" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Location</a>
        <a @click="mobileMenuOpen = false" href="#faq" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">FAQ</a>
        <a @click="mobileMenuOpen = false" href="#contact" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Contact</a>
        <div class="pt-2 border-t border-slate-100 flex flex-col gap-3">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="flex items-center gap-2 text-sm font-semibold text-slate-800 py-1">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <UButton as="a" href="#contact" @click="mobileMenuOpen = false" block size="lg" class="bg-(--brand) text-white font-medium rounded-xl">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-16 pb-24 lg:pt-24 lg:pb-32 overflow-hidden bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Professional Dental Care</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.15]">
                {{ bizTitle }}
              </h1>
              
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed text-pretty">
                Dedicated dental clinic providing comprehensive oral hygiene and care services in {{ cityAddr }}. Your smile and dental health are our absolute priority.
              </p>

              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <UButton as="a" href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-8 rounded-xl shadow-md transition-all">
                  Book Consultation
                </UButton>
                <UButton as="a" href="#services" variant="outline" size="xl" class="border-slate-300 text-slate-700 hover:bg-slate-50 font-medium px-8 rounded-xl transition-all">
                  Our Services
                </UButton>
              </div>

              <!-- Quick Highlights list -->
              <div class="pt-8 border-t border-slate-100 grid grid-cols-2 sm:grid-cols-3 gap-6 text-left">
                <div class="flex items-start gap-3">
                  <div class="size-8 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider">Location</span>
                    <span class="text-sm font-medium text-slate-800 line-clamp-1">{{ cityAddr }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-8 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone-call" class="size-4" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider">Direct Line</span>
                    <span class="text-sm font-medium text-slate-800">{{ bizPhone || 'Available' }}</span>
                  </div>
                </div>

                <div class="col-span-2 sm:col-span-1 flex items-start gap-3">
                  <div class="size-8 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-clock" class="size-4" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider">Schedule</span>
                    <span class="text-sm font-medium text-slate-800">Flexible hours</span>
                  </div>
                </div>
              </div>

            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-tr from-(--brand-soft) to-slate-100 rounded-3xl -z-10 blur-xl opacity-70"></div>
                <div class="rounded-3xl overflow-hidden shadow-2xl border border-slate-200 bg-white aspect-[4/5]">
                  <img 
                    v-if="bizThumbnail" 
                    :src="bizThumbnail" 
                    :alt="bizTitle"
                    class="w-full h-full object-cover"
                    fetchpriority="high"
                    decoding="async"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center bg-(--brand-soft) p-8 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-20 text-(--brand) mb-4 stroke-[1.5]" />
                    <span class="text-lg font-bold text-slate-800">{{ bizTitle }}</span>
                    <span class="text-sm text-slate-500 mt-1">Professional Dental Clinic</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Committed to your dental health and confident smile
              </h2>
              <p class="text-slate-600 leading-relaxed text-base">
                Located conveniently in {{ cityAddr }}, {{ bizTitle }} is equipped to provide comprehensive dental services tailored to your individual requirements. Our practice focuses on delivering high standards of hygiene, preventative care, and specialized attention in a comfortable environment.
              </p>
              
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-center gap-3 p-4 rounded-xl bg-white border border-slate-200 shadow-xs">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check-circle-2" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Professional Standards</h3>
                    <p class="text-xs text-slate-500">Dedicated clinical care</p>
                  </div>
                </div>

                <div class="flex items-center gap-3 p-4 rounded-xl bg-white border border-slate-200 shadow-xs">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-heart-pulse" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Patient Focused</h3>
                    <p class="text-xs text-slate-500">Comfortable treatments</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-sm space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Practice Overview</h3>
                <div class="space-y-4 divide-y divide-slate-100">
                  <div class="flex items-center justify-between pt-4 first:pt-0">
                    <span class="text-sm font-medium text-slate-600">Primary Category</span>
                    <span class="text-sm font-semibold text-slate-900">{{ bizCategory }}</span>
                  </div>
                  <div v-if="fullAddressStr" class="flex items-center justify-between pt-4">
                    <span class="text-sm font-medium text-slate-600">Address</span>
                    <span class="text-sm font-semibold text-slate-900 text-right max-w-xs truncate">{{ fullAddressStr }}</span>
                  </div>
                  <div v-if="bizPhone" class="flex items-center justify-between pt-4">
                    <span class="text-sm font-medium text-slate-600">Phone Inquiry</span>
                    <a :href="`tel:${bizPhone}`" class="text-sm font-semibold text-(--brand-ink) hover:underline">{{ bizPhone }}</a>
                  </div>
                  <div class="flex items-center justify-between pt-4">
                    <span class="text-sm font-medium text-slate-600">Service Area</span>
                    <span class="text-sm font-semibold text-slate-900">{{ cityAddr }}, {{ countryAddr }}</span>
                  </div>
                </div>

                <div class="pt-4">
                  <UButton as="a" href="#contact" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl">
                    Get in Touch with Us
                  </UButton>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Our Specializations
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Professional Dental Services
            </h2>
            <p class="text-slate-600 text-base">
              Explore our core clinical categories designed to maintain and improve your dental health.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div v-for="(cat, idx) in (bizCategories.length ? bizCategories : [bizCategory])" :key="idx" class="p-8 rounded-3xl bg-slate-50 border border-slate-200 hover:border-(--brand) transition-all group">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-shield-plus" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-2">{{ cat }}</h3>
              <p class="text-slate-600 text-sm leading-relaxed mb-6">
                Professional consultation, hygiene maintenance, and specialized patient care provided with clinical expertise.
              </p>
              <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) group-hover:translate-x-1 transition-transform">
                <span>Book an appointment</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-slate-50 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Operating Schedule
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-slate-600 text-base">
              Plan your visit according to our weekly availability.
            </p>
          </div>

          <div v-if="hasOpenHours" class="bg-white rounded-3xl p-8 border border-slate-200 shadow-sm">
            <div class="divide-y divide-slate-100">
              <div 
                v-for="(times, day) in openHours" 
                :key="day" 
                class="py-4 flex items-center justify-between first:pt-0 last:pb-0"
                :class="{'font-bold text-(--brand-ink)': currentDayName === day}"
              >
                <div class="flex items-center gap-3">
                  <span class="text-slate-900 capitalize text-base">{{ day }}</span>
                  <span v-if="currentDayName === day" class="text-xs bg-(--brand-soft) text-(--brand-ink) px-2 py-0.5 rounded-full font-semibold">Today</span>
                </div>
                <div class="text-right">
                  <span v-for="(slot, sidx) in safeArray<string>(times)" :key="sidx" class="block text-sm text-slate-600">
                    {{ slot }}
                  </span>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 bg-white rounded-3xl border border-slate-200">
            <p class="text-slate-500">Contact us directly for current opening hours.</p>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="fullAddressStr" id="location" class="py-20 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                Visit Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Conveniently located in {{ cityAddr }}
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                {{ fullAddressStr }}
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="bizPhone" class="flex items-center gap-3 text-slate-700">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-400 font-semibold uppercase">Phone</span>
                    <a :href="`tel:${bizPhone}`" class="text-sm font-bold text-slate-900 hover:text-(--brand-ink)">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-slate-700">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-navigation" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-400 font-semibold uppercase">Directions</span>
                    <a :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddressStr)}`" target="_blank" rel="noopener noreferrer" class="text-sm font-bold text-(--brand-ink) hover:underline">
                      Open in Google Maps &rarr;
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Embedded Map -->
            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden shadow-md border border-slate-200 h-[400px] bg-slate-100">
                <iframe
                  v-if="lat && lon"
                  loading="lazy"
                  class="w-full h-full border-0"
                  :src="`https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`"
                  allowfullscreen
                ></iframe>
                <iframe
                  v-else
                  loading="lazy"
                  class="w-full h-full border-0"
                  :src="`https://maps.google.com/maps?q=${encodeURIComponent(fullAddressStr)}&z=15&output=embed`"
                  allowfullscreen
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 bg-slate-50 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Common Questions
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Find quick answers regarding our services, bookings, and location.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl p-6 border border-slate-200 shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-slate-900 text-lg">
                <span>How can I book an appointment?</span>
                <span class="size-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-600 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                You can book an appointment by calling us directly at {{ bizPhone || 'our listed number' }} or by filling out the contact form on this page.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-slate-200 shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-slate-900 text-lg">
                <span>Where is the clinic located?</span>
                <span class="size-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-600 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We are located at {{ fullAddressStr }}. You can view our exact location and get directions in the location section above.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-slate-200 shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-slate-900 text-lg">
                <span>What services do you offer?</span>
                <span class="size-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-600 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We provide professional dental clinic and dental hygienist services tailored to ensure your oral health. Contact us for specific inquiries.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-slate-200 shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-slate-900 text-lg">
                <span>What are your operating hours?</span>
                <span class="size-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-600 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                Our opening hours vary throughout the week. Please check our opening hours schedule section for detailed daily timings.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                Get In Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Contact {{ bizTitle }}
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Reach out to schedule your consultation or ask any questions about our dental care services.
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="bizPhone" class="flex items-center gap-3 text-slate-700">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-400 font-semibold uppercase">Phone</span>
                    <a :href="`tel:${bizPhone}`" class="text-sm font-bold text-slate-900 hover:text-(--brand-ink)">{{ bizPhone }}</a>
                  </div>
                </div>

                <div v-if="fullAddressStr" class="flex items-center gap-3 text-slate-700">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-400 font-semibold uppercase">Address</span>
                    <span class="text-sm font-bold text-slate-900">{{ fullAddressStr }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Native Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 rounded-3xl p-8 border border-slate-200 shadow-sm">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-input">Website</label>
                    <input id="website-input" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div v-if="formError" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm">
                    {{ formError }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm space-y-1">
                    <p class="font-semibold">Your email application should have opened.</p>
                    <p class="text-xs">If it did not open automatically, please contact us directly by phone at <a :href="`tel:${bizPhone}`" class="underline font-bold">{{ bizPhone }}</a>.</p>
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="contact-name" class="block text-sm font-semibold text-slate-700">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        id="contact-name"
                        v-model="form.name"
                        type="text"
                        required
                        maxlength="100"
                        autocomplete="name"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="contact-email" class="block text-sm font-semibold text-slate-700">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        id="contact-email"
                        v-model="form.email"
                        type="email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="contact-phone" class="block text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="contact-phone"
                      v-model="form.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 ..."
                      class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-message" class="block text-sm font-semibold text-slate-700">Your Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="contact-message"
                      v-model="form.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="Please let us know how we can help you..."
                      class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                    ></textarea>
                  </div>

                  <div class="space-y-4 pt-2">
                    <button 
                      type="submit"
                      class="w-full py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-base shadow-sm transition-all flex items-center justify-center gap-2 cursor-pointer"
                    >
                      <UIcon name="i-lucide-send" class="size-5" />
                      <span>Send Message via Email App</span>
                    </button>
                    <p class="text-xs text-slate-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                </form>
              </div>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-slate-800">
          
          <div class="md:col-span-5 space-y-4">
            <span class="font-bold text-lg text-white block">{{ bizTitle }}</span>
            <p class="text-sm text-slate-400 max-w-sm leading-relaxed">
              Professional dental clinic and care services dedicated to your oral hygiene in {{ cityAddr }}, {{ countryAddr }}.
            </p>
          </div>

          <div class="md:col-span-3 space-y-4">
            <span class="font-semibold text-white text-sm uppercase tracking-wider block">Navigation</span>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-4">
            <span class="font-semibold text-white text-sm uppercase tracking-wider block">Contact Information</span>
            <div class="space-y-2 text-sm">
              <p v-if="fullAddressStr">{{ fullAddressStr }}</p>
              <p v-if="bizPhone">Phone: <a :href="`tel:${bizPhone}`" class="text-white hover:underline">{{ bizPhone }}</a></p>
            </div>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#main-content" class="hover:text-slate-400 transition-colors">Back to top</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <a 
        v-if="bizPhone"
        :href="`tel:${bizPhone}`"
        class="flex-1 py-3 px-4 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-900 font-semibold text-sm flex items-center justify-center gap-2 transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact"
        class="flex-1 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-sm flex items-center justify-center gap-2 shadow-xs transition-colors"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Appointment</span>
      </a>
    </div>

  </div>
</template>
