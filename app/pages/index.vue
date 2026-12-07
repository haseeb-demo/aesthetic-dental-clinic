<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

// --- Data Fetching ---
const { data: b } = await useFetch('/api/info.json', { default: () => null })

// --- SEO and Schema ---
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${b.value?.title || 'Clinic'} | Dental Clinic in Karachi`,
  description: `Professional dental care at ${b.value?.title || 'Aesthetic Dental Clinic'} in Karachi. Providing excellent service. Contact us at ${b.value?.phone || ''} to book your visit.`,
  ogTitle: `${b.value?.title || 'Clinic'} | Dental Clinic in Karachi`,
  ogDescription: `Professional dental care at ${b.value?.title || 'Aesthetic Dental Clinic'} in Karachi.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// --- Helpers ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

// --- State ---
const isMenuOpen = ref(false)
const form = ref({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

// --- Actions ---
const submitForm = () => {
  if (!form.value.name || !form.value.email || !form.value.message) return
  const body = `Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@aestheticdentalclinic.pk'}?subject=${encodeURIComponent('Enquiry via website')}&body=${encodeURIComponent(body)}`
  status.value = 'success'
}

definePageMeta({ colorMode: 'light' })
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold text-gray-900">{{ b?.title }}</a>
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        <UButton :to="`tel:${b?.phone}`" color="cyan" variant="solid" class="hidden md:flex">Call Now</UButton>
        <button class="md:hidden" @click="isMenuOpen = !isMenuOpen"><UIcon name="i-lucide-menu" class="size-6"/></button>
      </nav>
    </header>

    <!-- Mobile Nav -->
    <div v-if="isMenuOpen" class="fixed inset-0 z-40 bg-white p-4 pt-24 md:hidden">
      <nav class="flex flex-col gap-6 text-lg" @click="isMenuOpen = false">
        <a href="#about">About</a>
        <a href="#reviews">Reviews</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>

    <!-- Hero -->
    <section id="hero" class="py-20 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <h1 class="text-5xl font-extrabold tracking-tight mb-6 text-balance">{{ b?.title }}</h1>
        <p class="text-xl text-gray-600 mb-8 max-w-2xl mx-auto">Professional dental care services providing excellent patient-centered results in Karachi.</p>
        <div class="flex gap-4 justify-center">
          <UButton :to="`tel:${b?.phone}`" size="xl" variant="solid" class="bg-(--brand)">Call {{ b?.phone }}</UButton>
        </div>
      </div>
    </section>

    <!-- About -->
    <section id="about" class="py-20 max-w-7xl mx-auto px-4">
      <h2 class="text-3xl font-bold mb-8">About Our Clinic</h2>
      <div class="prose max-w-none text-gray-600">
        <p>Located in Phase 2 Commercial Area, {{ b?.title }} provides professional dental treatments for the Karachi community. Our focus is on professional expertise and excellent service.</p>
      </div>
    </section>

    <!-- Reviews -->
    <section id="reviews" class="py-20 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-8">Selected Reviews</h2>
        <div v-if="b?.user_reviews?.length" class="grid md:grid-cols-2 gap-6">
          <div v-for="rev in b.user_reviews" :key="rev.review_id" class="bg-white p-6 rounded-xl border border-gray-100">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
              <div>
                <p class="font-bold">{{ rev.Name }}</p>
                <div class="flex text-amber-400">
                  <UIcon v-for="n in 5" :key="n" name="i-lucide-star" :class="n <= (rev.Rating || 0) ? 'fill-current' : ''" />
                </div>
              </div>
            </div>
            <p class="text-gray-600 italic">"{{ rev.Description || rev.text_original }}"</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="py-20 max-w-7xl mx-auto px-4">
      <div class="grid md:grid-cols-2 gap-12">
        <div>
          <h2 class="text-3xl font-bold mb-6">Get In Touch</h2>
          <div class="space-y-4">
            <p v-if="b?.complete_address" class="flex gap-3"><UIcon name="i-lucide-map-pin" /> {{ b.complete_address.street }}, {{ b.complete_address.city }}</p>
            <p v-if="b?.phone" class="flex gap-3"><UIcon name="i-lucide-phone" /> {{ b.phone }}</p>
          </div>
        </div>
        <form @submit.prevent="submitForm" class="bg-gray-50 p-8 rounded-2xl space-y-4">
          <div class="hidden"><label>Website <input name="website" tabindex="-1" /></label></div>
          <div><label class="block text-sm font-medium">Name</label><input v-model="form.name" required class="w-full p-2 border rounded" /></div>
          <div><label class="block text-sm font-medium">Email</label><input v-model="form.email" type="email" required class="w-full p-2 border rounded" /></div>
          <div><label class="block text-sm font-medium">Message</label><textarea v-model="form.message" required class="w-full p-2 border rounded h-32"></textarea></div>
          <button type="submit" class="w-full py-3 bg-(--brand) text-white rounded-lg font-bold">Prepare Email</button>
          <p v-if="status === 'success'" class="text-sm text-center text-green-700">Your email app should have opened. If not, contact {{ b?.emails?.[0] || 'us' }} directly.</p>
        </form>
      </div>
    </section>

    <!-- Footer -->
    <footer class="py-10 bg-gray-900 text-gray-400 text-center text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>
  </div>
</template>
<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
