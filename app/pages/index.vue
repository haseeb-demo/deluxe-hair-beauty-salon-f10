<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO
const title = computed(() => `${b.value?.title || 'Salon'} | Beauty Salon in Islamabad`)
const description = computed(() => b.value?.description || `Professional beauty salon located in Islamabad. Providing expert hair and beauty services. Visit us for a relaxing experience.`)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: title.value
})

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title.value,
  twitterDescription: description.value
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Helper
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (s.toLowerCase() === 'n/a' || !s) ? '' : s
}

// State
const mobileMenuOpen = ref(false)
const contactForm = reactive({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitContact = () => {
  if (contactForm.website) return // Honeypot
  if (!contactForm.name || !contactForm.email || !contactForm.message) {
    formStatus.value = 'error'
    return
  }
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via the website`)
  const body = encodeURIComponent(`Name: ${contactForm.name}\nEmail: ${contactForm.email}\nPhone: ${contactForm.phone}\n\nMessage:\n${contactForm.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #9f1239">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <div class="font-bold text-xl text-(--brand)">{{ b?.title }}</div>
        
        <div class="hidden md:flex items-center gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
          <UButton :to="`tel:${b?.phone}`" color="black" variant="solid" size="sm">Call Now</UButton>
        </div>

        <button class="md:hidden p-2" @click="mobileMenuOpen = !mobileMenuOpen" aria-expanded="mobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="mobileMenuOpen" class="md:hidden border-t bg-white p-4 flex flex-col gap-4">
        <a href="#about" @click="mobileMenuOpen = false">About</a>
        <a href="#reviews" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="mobileMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="skip">
      <!-- Hero -->
      <section class="max-w-7xl mx-auto px-4 sm:px-6 py-16 md:py-24 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <UBadge variant="subtle" color="rose" class="mb-4">{{ b?.category }}</UBadge>
          <h1 class="text-5xl font-extrabold tracking-tight mb-6">{{ b?.title }}</h1>
          <p class="text-xl text-gray-600 mb-8">Professional hair and beauty services in the heart of Islamabad. Experience premium care at {{ b?.title }}.</p>
          <div class="flex gap-4">
            <UButton :to="`tel:${b?.phone}`" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
            <UButton to="#contact" variant="outline" size="lg" color="black">Enquire</UButton>
          </div>
        </div>
        <img v-if="b?.thumbnail" :src="b.thumbnail" :alt="b.title" class="rounded-2xl shadow-xl w-full aspect-video object-cover" fetchpriority="high" />
      </section>

      <!-- About -->
      <section id="about" class="bg-gray-50 py-16">
        <div class="max-w-3xl mx-auto px-4 text-center">
          <h2 class="text-3xl font-bold mb-6">About Us</h2>
          <p class="text-lg text-gray-700 leading-relaxed">
            Welcome to {{ b?.title }}. We specialize in high-quality beauty and hair services for our clients in Islamabad. With a 4.9 star rating from over 70 reviews, we are dedicated to providing excellent customer service in a professional and relaxing environment.
          </p>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-16 max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="rev in (b?.user_reviews || []).slice(0, 6)" :key="rev.review_id" class="p-6 bg-white border border-gray-100 rounded-xl shadow-sm">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
              <div>
                <div class="font-semibold text-sm">{{ rev.Name }}</div>
                <div class="flex text-amber-400 text-xs">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= rev.Rating ? 'fill-amber-400' : ''" />
                </div>
              </div>
            </div>
            <p class="text-sm text-gray-600 line-clamp-4">{{ rev.text_original || rev.Description }}</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-16 bg-(--brand-soft)">
        <div class="max-w-5xl mx-auto px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <div class="space-y-4">
              <div class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</div>
              <div class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</div>
            </div>
          </div>
          <form @submit.prevent="submitContact" class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
            <input v-model="contactForm.website" type="text" class="hidden" tabindex="-1" aria-hidden="true" />
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1" for="name">Name</label>
              <input v-model="contactForm.name" id="name" required class="w-full p-2 border rounded" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1" for="email">Email</label>
              <input v-model="contactForm.email" id="email" type="email" required class="w-full p-2 border rounded" />
            </div>
            <div class="mb-6">
              <label class="block text-sm font-medium mb-1" for="message">Message</label>
              <textarea v-model="contactForm.message" id="message" required class="w-full p-2 border rounded h-32"></textarea>
            </div>
            <UButton type="submit" size="lg" class="w-full bg-(--brand)">Open Email App</UButton>
            <p class="text-xs text-gray-500 mt-4 text-center">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-8 text-center text-sm text-gray-500 border-t">
      &copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.
    </footer>

    <!-- Mobile Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 bg-(--brand)">Call</UButton>
      <UButton to="#contact" class="flex-1" variant="soft" color="rose">Message</UButton>
    </div>
  </div>
</template>

<style>
.bg-\(--brand\) { background-color: var(--brand); }
.hover\:bg-\(--brand-dark\):hover { background-color: var(--brand-dark); }
.bg-\(--brand-soft\) { background-color: var(--brand-soft); }
.text-\(--brand-ink\) { color: var(--brand-ink); }
</style>
