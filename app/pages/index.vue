<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | ${b.value?.category || 'Clinic'} in ${b.value?.complete_address?.city || 'Karachi'}`,
  description: `Professional dental care services in ${b.value?.complete_address?.city || 'Karachi'}. ${b.value?.title || ''} provides quality dental treatments. Contact us for appointments.`,
  ogTitle: `${b.value?.title || 'Dental Clinic'} | ${b.value?.category || 'Clinic'} in ${b.value?.complete_address?.city || 'Karachi'}`,
  ogDescription: `Professional dental care services in ${b.value?.complete_address?.city || 'Karachi'}. Contact us today.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

const isMobileMenuOpen = ref(false)

function cleanString(val: unknown): string {
  return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
}

const businessName = computed(() => cleanString(b.value?.title))
const businessCategory = computed(() => cleanString(b.value?.category))
const fullAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return cleanString(b.value?.address)
  return [addr.street, addr.borough, addr.city].filter(Boolean).join(', ')
})

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Contact', href: '#contact' }
]

const form = ref({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function handleSubmit() {
  if (!form.value.name || !form.value.email || !form.value.message) return
  
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${encodeURIComponent(`Enquiry from ${form.value.name}`)}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900" style="--brand: #0ea5e9; --brand-dark: #0284c7; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#main" class="sr-only">Skip to content</a>
        <div class="font-bold text-xl text-slate-900">{{ businessName }}</div>
        
        <div class="hidden md:flex gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium hover:text-(--brand)">{{ link.label }}</a>
          <a href="#contact" class="text-sm bg-(--brand) text-white px-4 py-2 rounded-lg hover:bg-(--brand-dark)">Book Appointment</a>
        </div>
        
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="main">
      <section class="max-w-7xl mx-auto px-4 py-16 sm:py-24 text-center">
        <UBadge color="sky" variant="soft" class="mb-4">{{ businessCategory }}</UBadge>
        <h1 class="text-4xl sm:text-6xl font-extrabold tracking-tight mb-6 text-slate-900">{{ businessName }}</h1>
        <p class="text-xl text-slate-600 mb-8 max-w-2xl mx-auto">Providing professional dental care services in {{ b?.complete_address?.city || 'Karachi' }}. Committed to your oral health.</p>
        <div class="flex gap-4 justify-center">
          <a href="#contact" class="bg-(--brand) text-white px-8 py-3 rounded-xl font-semibold hover:bg-(--brand-dark)">Book Appointment</a>
          <a :href="`tel:${b?.phone}`" class="border border-slate-300 px-8 py-3 rounded-xl font-semibold hover:bg-slate-50">Call Now</a>
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-16">
        <div class="max-w-4xl mx-auto px-4 text-center">
          <h2 class="text-3xl font-bold mb-6">About Our Clinic</h2>
          <p class="text-lg text-slate-700 leading-relaxed">{{ businessName }} offers comprehensive dental solutions. We focus on patient comfort and professional care in the heart of {{ b?.complete_address?.city || 'Karachi' }}.</p>
        </div>
      </section>

      <section id="reviews" v-if="b?.user_reviews?.length" class="py-16 max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="rev in b.user_reviews.slice(0, 6)" :key="rev.review_id" class="p-6 border border-slate-100 rounded-2xl shadow-sm">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
              <div>
                <p class="font-bold">{{ rev.Name }}</p>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= rev.Rating ? 'fill-current' : 'text-slate-200'" />
                </div>
              </div>
            </div>
            <p class="text-slate-600">{{ rev.Description || 'Excellent dental services.' }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-16 max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <div class="space-y-4 text-slate-600">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ fullAddress }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
            </div>
          </div>
          <form @submit.prevent="handleSubmit" class="p-8 border border-slate-200 rounded-2xl space-y-4">
            <h3 class="text-xl font-semibold mb-4">Send us a message</h3>
            <input v-model="form.name" required placeholder="Name" class="w-full p-3 border rounded-lg" />
            <input v-model="form.email" type="email" required placeholder="Email" class="w-full p-3 border rounded-lg" />
            <textarea v-model="form.message" required placeholder="Message" class="w-full p-3 border rounded-lg h-32" />
            <input type="text" name="website" tabindex="-1" class="hidden" aria-hidden="true" />
            <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-lg font-bold hover:bg-(--brand-dark)">Send Enquiry</button>
            <p v-if="status === 'success'" class="text-sm text-green-600">Your email app should have opened. If not, contact us directly.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-slate-900 text-slate-400 py-12 px-4 text-center">
      <p class="mb-4 text-white font-bold">{{ businessName }}</p>
      <p>&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
    </footer>

    <div v-if="isMobileMenuOpen" class="fixed inset-0 z-40 bg-white md:hidden pt-20 px-4">
      <nav class="flex flex-col gap-6 text-center">
        <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMobileMenuOpen = false" class="text-xl font-bold">{{ link.label }}</a>
      </nav>
    </div>
  </div>
</template>
