<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Head
const title = computed(() => b.value?.title || 'Dental Clinic')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const category = computed(() => b.value?.category || 'Dental Clinic')
const metaTitle = `${title.value} | ${category.value} in ${city.value}`
const metaDescription = computed(() => `Visit ${title.value} in ${city.value}. Professional dental and aesthetic services. Trusted care for your smile.`)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: metaTitle
})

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

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// State
const mobileMenuOpen = ref(false)
const today = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Formatting
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
const fullAddress = computed(() => {
  if (!b.value?.complete_address) return b.value?.address || ''
  const addr = b.value.complete_address
  return [addr.street, addr.borough, addr.city, addr.postal_code].filter(Boolean).join(', ')
})

// Contact Form
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via the website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #e0f2fe; --brand-ink: #155e75">
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold text-(--brand-ink)">{{ b?.title }}</a>
        <div class="hidden md:flex gap-6 text-sm font-medium text-gray-600">
          <a href="#about">About</a>
          <a href="#hours">Hours</a>
          <a href="#contact">Contact</a>
        </div>
        <UButton to="#contact" class="bg-(--brand) hover:bg-(--brand-dark)">Book Appointment</UButton>
      </nav>
    </header>

    <main>
      <section id="hero" class="max-w-7xl mx-auto px-4 py-20 md:py-32 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <UBadge v-if="b?.review_rating" variant="subtle" class="mb-4">⭐ {{ b.review_rating }} Rating</UBadge>
          <h1 class="text-5xl md:text-6xl font-bold tracking-tight mb-6">{{ b?.title }}</h1>
          <p class="text-xl text-gray-600 mb-8 max-w-lg">Professional dental care and aesthetic consultations in the heart of {{ city }}.</p>
          <div class="flex gap-4">
            <UButton to="#contact" size="lg" class="bg-(--brand)">Get in Touch</UButton>
            <UButton to="tel:+923243315024" variant="outline" size="lg" icon="i-lucide-phone">Call Now</UButton>
          </div>
        </div>
        <div class="aspect-video bg-gray-100 rounded-2xl overflow-hidden shadow-sm">
          <img :src="b?.thumbnail" :alt="b?.title" class="w-full h-full object-cover" fetchpriority="high" referrerpolicy="no-referrer" />
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-20">
        <div class="max-w-3xl mx-auto px-4 text-center">
          <h2 class="text-3xl font-bold mb-6">About Us</h2>
          <p class="text-lg text-gray-700">Providing premium dental and aesthetic services tailored to your needs. Our clinic is dedicated to patient comfort and excellent clinical outcomes.</p>
        </div>
      </section>

      <section id="hours" class="max-w-7xl mx-auto px-4 py-20">
        <h2 class="text-3xl font-bold mb-12 text-center">Opening Hours</h2>
        <div class="grid grid-cols-2 md:grid-cols-7 gap-4">
          <div v-for="(hours, day) in b?.open_hours" :key="day" :class="['p-4 rounded-xl border', day === today ? 'border-(--brand) bg-(--brand-soft)' : 'border-gray-100']">
            <p class="font-semibold text-sm mb-1">{{ day }}</p>
            <p class="text-xs">{{ hours?.[0] || 'Closed' }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="max-w-7xl mx-auto px-4 py-20 border-t border-gray-100">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-4 text-gray-600">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ fullAddress }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm">
            <div class="space-y-4">
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="form.name" required class="w-full p-3 border rounded-lg" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="form.email" type="email" required class="w-full p-3 border rounded-lg" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="form.message" required class="w-full p-3 border rounded-lg h-32" />
              </div>
              <input v-model="form.website" tabindex="-1" class="hidden" />
              <button type="submit" class="w-full p-3 bg-(--brand) text-white font-bold rounded-lg hover:bg-(--brand-dark)">Open Email App</button>
              <p v-if="status === 'success'" class="text-sm text-center text-(--brand-ink)">Your email app should have opened. If not, contact us directly.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-gray-900 text-gray-400 py-12 text-center">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton to="tel:+923243315024" class="grow bg-(--brand)">Call</UButton>
      <UButton to="#contact" class="grow bg-gray-800">Enquire</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
