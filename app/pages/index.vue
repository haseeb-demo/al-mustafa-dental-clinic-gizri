<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Metadata
const title = computed(() => b.value?.title || 'Dental Clinic')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const seoTitle = `${title.value} | Dental Clinic in ${city.value}`
const seoDescription = `Visit ${title.value} in ${city.value} for professional dental care. Clean, affordable environment. Book your visit today.`

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription,
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// State
const isMobileMenuOpen = ref(false)

// Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (res.toLowerCase() === 'n/a' || !res) ? '' : res
}

// Logic
const reviews = computed(() => Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : [])
const rating = computed(() => b.value?.review_rating || 0)
const reviewCount = computed(() => b.value?.review_count || 0)

const hours = computed(() => b.value?.open_hours || {})
const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const todayIndex = ref(0)
onMounted(() => {
  const d = new Date().getDay()
  todayIndex.value = d === 0 ? 6 : d - 1
})
</script>

<template>
  <div class="bg-white text-gray-900 min-h-dvh [--brand:#0891b2] [--brand-dark:#0e7490] [--brand-soft:#f0f9fa] [--brand-ink:#155e75]">
    <nav class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between h-20 items-center">
          <a href="#hero" class="text-xl font-bold text-gray-900">{{ title }}</a>
          
          <div class="hidden md:flex gap-8 items-center text-sm font-medium">
            <a href="#about" class="hover:text-(--brand)">About</a>
            <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
            <a href="#hours" class="hover:text-(--brand)">Hours</a>
            <a href="#contact" class="bg-(--brand) text-white px-5 py-2.5 rounded-full hover:bg-(--brand-dark) transition">Contact</a>
          </div>

          <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu">
            <UIcon name="i-lucide-menu" class="size-6" />
          </button>
        </div>
      </div>
    </nav>

    <!-- Mobile Menu -->
    <div v-if="isMobileMenuOpen" class="md:hidden fixed inset-0 z-40 bg-white pt-24 px-6 flex flex-col gap-6">
      <a href="#about" @click="isMobileMenuOpen = false" class="text-2xl font-semibold">About</a>
      <a href="#reviews" @click="isMobileMenuOpen = false" class="text-2xl font-semibold">Reviews</a>
      <a href="#hours" @click="isMobileMenuOpen = false" class="text-2xl font-semibold">Hours</a>
      <a href="#contact" @click="isMobileMenuOpen = false" class="text-2xl font-semibold text-(--brand)">Contact</a>
    </div>

    <header id="hero" class="relative py-20 lg:py-32 bg-(--brand-soft)">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold text-gray-900 mb-6 text-balance">{{ title }}</h1>
        <p class="text-lg md:text-xl text-gray-600 mb-10 max-w-2xl mx-auto">Providing quality dental care in {{ city }}. Visit us for a clean, professional, and affordable environment.</p>
        <div class="flex gap-4 justify-center">
          <a href="#contact" class="bg-(--brand) text-white px-8 py-4 rounded-full font-semibold hover:bg-(--brand-dark) transition">Book Appointment</a>
          <a :href="`tel:${b?.phone}`" class="bg-white text-(--brand) px-8 py-4 rounded-full font-semibold border border-(--brand) hover:bg-gray-50 transition">Call Now</a>
        </div>
        <div v-if="reviewCount > 0" class="mt-12 flex items-center justify-center gap-2 text-sm">
          <UIcon name="i-lucide-star" class="text-amber-400 size-5" />
          <span class="font-bold">{{ rating }}</span>
          <span class="text-gray-500">({{ reviewCount }} reviews)</span>
        </div>
      </div>
    </header>

    <main class="py-16">
      <section id="about" class="max-w-4xl mx-auto px-4 mb-20">
        <h2 class="text-3xl font-bold mb-6">Professional Dental Care</h2>
        <p class="text-gray-600 text-lg leading-relaxed">We pride ourselves on offering professional dental services in a clean and welcoming environment. Our clinic is dedicated to patient comfort and affordable, high-quality care.</p>
      </section>

      <section id="hours" class="max-w-7xl mx-auto px-4 mb-20 bg-gray-50 py-16 rounded-3xl">
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-8">Opening Hours</h2>
            <div class="space-y-4">
              <div v-for="(day, idx) in days" :key="day" class="flex justify-between p-4 bg-white rounded-lg border border-gray-100" :class="{'ring-2 ring-(--brand)': idx === todayIndex}">
                <span class="font-medium" :class="{'text-(--brand)': idx === todayIndex}">{{ day }}</span>
                <span class="text-gray-600">{{ hours[day]?.join(', ') || 'Closed' }}</span>
              </div>
            </div>
          </div>
          <div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100">
            <h3 class="text-xl font-semibold mb-4">Visit Us</h3>
            <p class="text-gray-600 mb-6">{{ b?.address }}</p>
            <a :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || '')}`" target="_blank" class="text-(--brand) font-semibold flex items-center gap-2">
              Get Directions <UIcon name="i-lucide-external-link" />
            </a>
          </div>
        </div>
      </section>

      <section id="reviews" class="max-w-7xl mx-auto px-4 mb-20">
        <h2 class="text-3xl font-bold mb-10">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div v-for="r in reviews.slice(0, 6)" :key="r.review_id" class="p-6 bg-white border border-gray-100 rounded-2xl shadow-sm">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="r.ProfilePicture" :alt="r.Name" size="md" />
              <div>
                <p class="font-bold text-sm">{{ r.Name }}</p>
                <div class="flex text-amber-400 text-xs">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= r.Rating ? 'opacity-100' : 'opacity-20'" />
                </div>
              </div>
            </div>
            <p class="text-gray-600 text-sm italic">{{ r.text_original || r.Description }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="max-w-3xl mx-auto px-4">
        <div class="bg-white p-8 md:p-12 rounded-3xl border border-gray-100 shadow-xl">
          <h2 class="text-3xl font-bold mb-2">Send an Enquiry</h2>
          <p class="text-gray-600 mb-8">This form opens your email app with your message ready to send.</p>
          
          <form @submit.prevent class="space-y-4">
            <input type="hidden" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" />
            
            <div class="grid md:grid-cols-2 gap-4">
              <div class="flex flex-col gap-1">
                <label for="name" class="text-sm font-medium">Name</label>
                <input id="name" required class="p-3 rounded-lg border border-gray-200" placeholder="Your name" />
              </div>
              <div class="flex flex-col gap-1">
                <label for="email" class="text-sm font-medium">Email</label>
                <input id="email" type="email" required class="p-3 rounded-lg border border-gray-200" placeholder="you@example.com" />
              </div>
            </div>
            <div class="flex flex-col gap-1">
              <label for="msg" class="text-sm font-medium">Message</label>
              <textarea id="msg" required rows="4" class="p-3 rounded-lg border border-gray-200" placeholder="How can we help you?"></textarea>
            </div>
            
            <button @click="(e) => {
              const name = (document.getElementById('name') as HTMLInputElement).value;
              const email = (document.getElementById('email') as HTMLInputElement).value;
              const msg = (document.getElementById('msg') as HTMLTextAreaElement).value;
              if (name && email && msg) {
                window.location.href = `mailto:${b?.phone ? '' : 'clinic@example.com'}?subject=Enquiry from ${encodeURIComponent(name)}&body=${encodeURIComponent(msg)}`;
              }
            }" class="w-full bg-(--brand) text-white py-4 rounded-lg font-bold hover:bg-(--brand-dark) transition">
              Open Email App
            </button>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-gray-900 text-gray-400 py-12 text-center text-sm">
      <div class="max-w-7xl mx-auto px-4">
        <p class="font-bold text-white mb-2">{{ title }}</p>
        <p>{{ b?.address }}</p>
        <p class="mt-4">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t border-gray-100 p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 text-center bg-(--brand) text-white py-3 rounded-lg font-bold">Call</a>
      <a :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || '')}`" class="flex-1 text-center border border-(--brand) text-(--brand) py-3 rounded-lg font-bold">Directions</a>
    </div>
  </div>
</template>

<style>
body { @apply font-sans; }
</style>
