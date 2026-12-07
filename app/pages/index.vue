<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO Metadata
const siteName = b.value?.title || 'Dental Clinic'
const category = b.value?.category || 'Dental Clinic'
const city = b.value?.complete_address?.city || 'Karachi'
const title = `${siteName} | ${category} in ${city}`
const description = `Visit ${siteName} in ${city} for professional dental care. Offering a clean environment and affordable services. Contact us today.`

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title
})

useSeoMeta({
  title,
  description,
  ogTitle: title,
  ogDescription: description,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title,
  twitterDescription: description
})

// Mandatory OG Images
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Schema
import { defineLocalBusiness, useSchemaOrg } from '#imports'
useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title,
    image: b.value?.thumbnail,
    telephone: b.value?.phone,
    address: b.value?.address,
  })
])

// Helpers
function cleanString(val: unknown): string {
  return typeof val === 'string' ? val.trim() : ''
}

// State
const isMobileMenuOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Contact Form
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'success' | 'error'>('idle')

function submitForm() {
  if (form.value.website) return // Honeypot
  if (!form.value.name || !form.value.email || !form.value.message) return
  
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@clinic.com'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name + ' via the website')}&body=${encodeURIComponent('Name: ' + form.value.name + '\nEmail: ' + form.value.email + '\nPhone: ' + form.value.phone + '\nMessage: ' + form.value.message)}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #f1f9fb; --brand-ink: #164e63;">
    <header class="sticky top-0 z-50 border-b border-slate-100 bg-white/95 backdrop-blur">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Global">
        <div class="text-xl font-bold text-(--brand)">{{ b?.title }}</div>
        <div class="hidden md:flex gap-6 items-center">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand)">Contact</a>
          <UButton :to="`tel:${b?.phone}`" color="cyan" variant="solid">Call Now</UButton>
        </div>
        <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="isMobileMenuOpen" class="md:hidden bg-white border-t p-4 flex flex-col gap-4">
        <a href="#about" @click="isMobileMenuOpen = false">About</a>
        <a href="#reviews" @click="isMobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMobileMenuOpen = false">Contact</a>
      </div>
    </header>

    <main>
      <section class="py-20 px-4 text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold mb-6">{{ b?.title }}</h1>
        <p class="text-xl text-slate-600 mb-8 max-w-2xl mx-auto">Professional dental care services in the heart of {{ b?.complete_address?.city }}.</p>
        <div class="flex gap-4 justify-center">
          <UButton :to="`tel:${b?.phone}`" size="lg" variant="solid">Call Now</UButton>
          <UButton href="#contact" color="white" size="lg" variant="outline">Send Enquiry</UButton>
        </div>
      </section>

      <section id="about" class="py-20 bg-(--brand-soft) px-4">
        <div class="max-w-4xl mx-auto">
          <h2 class="text-3xl font-bold mb-6">About Us</h2>
          <p class="text-lg leading-relaxed text-slate-700">We provide high-quality dental care with a focus on patient comfort and hygiene. Our clinic offers an affordable and clean environment for all your dental health needs.</p>
        </div>
      </section>

      <section id="reviews" class="py-20 px-4 max-w-6xl mx-auto">
        <h2 class="text-3xl font-bold mb-10">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="review in b?.user_reviews" :key="review.review_id" class="p-6 border rounded-2xl bg-white shadow-sm">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <p class="font-bold">{{ review.Name }}</p>
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.Rating ? 'fill-current' : 'text-slate-200'" />
                </div>
              </div>
            </div>
            <p class="text-slate-600">{{ review.text_original || review.Description }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 px-4 bg-slate-50">
        <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.address }}</p>
            </div>
          </div>
          
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl shadow-sm border">
            <div class="flex flex-col gap-4">
              <input v-model="form.name" required placeholder="Name" class="p-3 border rounded-lg" />
              <input v-model="form.email" type="email" required placeholder="Email" class="p-3 border rounded-lg" />
              <textarea v-model="form.message" required placeholder="Message" class="p-3 border rounded-lg h-32"></textarea>
              <input type="text" v-model="form.website" class="hidden" tabindex="-1" />
              <UButton type="submit" size="lg">Open Email App</UButton>
            </div>
            <p v-if="status === 'success'" class="mt-4 text-green-600 text-sm">Your email app should have opened. If not, contact us directly.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 border-t bg-slate-900 text-slate-400 text-center text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 justify-center">Call</UButton>
      <UButton href="#contact" color="white" class="flex-1 justify-center">Message</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
