<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useHead, 
  useSeoMeta, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebPage, 
  defineWebSite,
  defineOgImage,
  definePageMeta
} from '#imports'

// --- 1. CONFIG & METADATA ---
definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// --- 2. BUSINESS DATA SOURCE & NORMALIZATION ---
const b = computed(() => live.value || {})

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

// Derived data
const businessName = computed(() => cleanString(b.value?.title) || 'Deluxe Hair & Beauty Salon')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Beauty Salon')
const fullAddress = computed(() => cleanString(b.value?.address))
const phoneNumber = computed(() => cleanString(b.value?.phone))
const rating = computed(() => b.value?.review_rating || 0)
const reviewCount = computed(() => b.value?.review_count || 0)

// SEO
useSeoMeta({
  title: `${businessName.value} | Premium ${businessCategory.value} in Islamabad`,
  description: `Experience luxury grooming at ${businessName.value} in F-10 Markaz, Islamabad. Open late until 2 AM. Rated ${rating.value}/5 by ${reviewCount.value} customers.`,
  ogTitle: `${businessName.value} - Deluxe Beauty Services`,
  ogDescription: `Visit Islamabad's top-rated beauty salon in F-10. Professional hair, beard, and beauty services.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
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

// Structured Data
useSchemaOrg([
  defineWebSite({ name: businessName.value }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: businessName.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Islamabad',
      addressCountry: b.value?.complete_address?.country || 'PK',
      postalCode: b.value?.complete_address?.postal_code || ''
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: phoneNumber.value,
    ratingValue: rating.value,
    reviewCount: reviewCount.value,
    priceRange: '$$'
  })
])

// --- 3. UI STATE & HELPERS ---
const isMenuOpen = ref(false)
const currentDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDay.value = days[new Date().getDay()]
})

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// Gallery Logic
const galleryImages = computed(() => {
  const imgs = safeArray<string>(b.value?.images)
  if (b.value?.thumbnail) imgs.unshift(b.value.thumbnail)
  
  // Collect customer photos
  const reviews = safeArray<any>(b.value?.user_reviews)
  reviews.forEach(r => {
    const rImgs = safeArray<string>(r.Images)
    rImgs.forEach(img => {
      if (!imgs.includes(img)) imgs.push(img)
    })
  })
  
  return [...new Set(imgs)].slice(0, 9)
})

// Reviews Processing
const displayedReviews = computed(() => {
  return safeArray<any>(b.value?.user_reviews)
    .filter(r => (r.Description || r.text_original) && r.Rating >= 4)
    .slice(0, 6)
})

// Hours Formatting
const formattedHours = computed(() => {
  const h = b.value?.open_hours || {}
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return days.map(day => ({
    day,
    time: Array.isArray(h[day]) ? h[day].join(', ') : (h[day] || 'Closed')
  }))
})

// --- 4. CONTACT FORM LOGIC ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const submitForm = () => {
  if (formData.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!formData.value.name || !formData.value.email || !formData.value.message) {
    formStatus.value = 'error'
    return
  }

  const subject = encodeURIComponent(`Enquiry from ${formData.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${formData.value.name}\n` +
    `Email: ${formData.value.email}\n` +
    `Phone: ${formData.value.phone || 'N/A'}\n\n` +
    `Message:\n${formData.value.message}`
  )

  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'info@deluxesalon.pk'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// Maps Helper
const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (!lat || !lng) return null
  return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
})

</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 selection:bg-amber-100" 
       style="--brand: #B48A30; --brand-dark: #8C6A24; --brand-soft: #F9F5EB; --brand-ink: #5C4619;">
    
    <!-- Accessibility: Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-[100] focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">DELUXE</span>
          <div class="h-4 w-[1px] bg-slate-200"></div>
          <span class="text-xs font-semibold uppercase tracking-widest text-slate-500">Salon</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex md:items-center md:gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand)">
            {{ link.name }}
          </a>
          <a :href="`tel:${phoneNumber}`" class="inline-flex items-center justify-center rounded-full bg-(--brand) px-5 py-2 text-sm font-semibold text-white shadow-sm transition-all hover:bg-(--brand-dark) active:scale-95">
            Call Now
          </a>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="flex size-10 items-center justify-center rounded-md text-slate-600 md:hidden"
                :aria-expanded="isMenuOpen"
                aria-controls="mobile-menu"
                aria-label="Toggle navigation menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav -->
      <transition enter-active-class="transition duration-200 ease-out" 
                  enter-from-class="opacity-0 -translate-y-4" 
                  enter-to-class="opacity-100 translate-y-0"
                  leave-active-class="transition duration-150 ease-in" 
                  leave-from-class="opacity-100 translate-y-0" 
                  leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-16 border-b border-slate-100 bg-white p-4 shadow-xl md:hidden">
          <div class="flex flex-col gap-4">
            <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isMenuOpen = false" class="px-2 py-3 text-lg font-medium text-slate-900 border-b border-slate-50 last:border-0">
              {{ link.name }}
            </a>
            <a :href="`tel:${phoneNumber}`" class="mt-2 flex w-full items-center justify-center rounded-lg bg-(--brand) py-4 font-bold text-white shadow-md">
              <UIcon name="i-lucide-phone" class="mr-2 size-5" />
              {{ phoneNumber }}
            </a>
          </div>
        </div>
      </transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-white pt-16 pb-24 md:pt-24 md:pb-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="relative z-10 text-center lg:text-left">
              <UBadge variant="subtle" color="amber" size="lg" class="mb-6 rounded-full px-4 py-1 text-xs font-bold tracking-widest uppercase">
                Islamabad's Premier Grooming Destination
              </UBadge>
              <h1 class="text-balance text-5xl font-extrabold tracking-tight text-slate-900 sm:text-6xl xl:text-7xl">
                {{ businessName }}
              </h1>
              <p class="mt-6 text-pretty text-lg leading-relaxed text-slate-600 md:text-xl">
                Elevate your style at F-10's most trusted salon. From precision haircuts to refreshing beauty treatments, our friendly staff is dedicated to making you look and feel your absolute best.
              </p>
              
              <div class="mt-10 flex flex-col items-center gap-4 sm:flex-row sm:justify-center lg:justify-start">
                <a :href="`tel:${phoneNumber}`" class="w-full flex items-center justify-center rounded-full bg-(--brand) px-8 py-4 text-lg font-bold text-white shadow-xl shadow-amber-900/10 transition-all hover:bg-(--brand-dark) hover:-translate-y-0.5 sm:w-auto">
                  <UIcon name="i-lucide-calendar" class="mr-2 size-5" />
                  Call to Book
                </a>
                <a href="#location" class="w-full flex items-center justify-center rounded-full border-2 border-slate-200 bg-white px-8 py-4 text-lg font-bold text-slate-700 transition-all hover:border-slate-300 hover:bg-slate-50 sm:w-auto">
                  Get Directions
                </a>
              </div>

              <!-- Social Proof -->
              <div v-if="rating" class="mt-10 flex flex-wrap items-center justify-center gap-6 lg:justify-start">
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <div class="text-sm font-medium text-slate-500">
                  <span class="text-slate-900 font-bold">{{ rating }}</span> based on {{ reviewCount }} Google Reviews
                </div>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="relative mx-auto max-w-md lg:max-w-none">
              <div class="relative aspect-4/5 overflow-hidden rounded-3xl shadow-2xl md:aspect-square">
                <img :src="b.thumbnail || galleryImages[0]" 
                     :alt="businessName"
                     class="h-full w-full object-cover transition-transform duration-700 hover:scale-105"
                     loading="eager"
                     fetchpriority="high"
                     referrerpolicy="no-referrer"
                     @error="(e) => (e.target as HTMLImageElement).style.display = 'none'" />
                <div class="absolute inset-0 bg-linear-to-t from-black/40 via-transparent to-transparent"></div>
              </div>
              <!-- Floating Highlight Card -->
              <div class="absolute -bottom-6 -left-6 rounded-2xl bg-white p-6 shadow-xl md:-bottom-8 md:-left-8">
                <p class="text-xs font-bold tracking-wider uppercase text-slate-400">Late Night Service</p>
                <p class="mt-1 text-xl font-extrabold text-(--brand-ink)">Until 2:00 AM</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Banner -->
      <section class="bg-(--brand-soft) py-12">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-clock" class="mb-3 size-8 text-(--brand)" />
              <p class="text-xs font-bold uppercase tracking-wider text-slate-500">Extended Hours</p>
              <p class="mt-1 font-semibold text-slate-900">9 AM – 2 AM Daily</p>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-map-pin" class="mb-3 size-8 text-(--brand)" />
              <p class="text-xs font-bold uppercase tracking-wider text-slate-500">Prime Location</p>
              <p class="mt-1 font-semibold text-slate-900">F-10 Markaz, Islamabad</p>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-users" class="mb-3 size-8 text-(--brand)" />
              <p class="text-xs font-bold uppercase tracking-wider text-slate-500">Vibe</p>
              <p class="mt-1 font-semibold text-slate-900">Friendly & Professional</p>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-wallet" class="mb-3 size-8 text-(--brand)" />
              <p class="text-xs font-bold uppercase tracking-wider text-slate-500">Pricing</p>
              <p class="mt-1 font-semibold text-slate-900">Affordable Luxury</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 py-24 md:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="mb-16 text-center">
            <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">Our Expertise</h2>
            <p class="mx-auto mt-4 max-w-2xl text-slate-600">Comprehensive hair and beauty solutions tailored for modern standards.</p>
          </div>

          <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <!-- Card 1 -->
            <div class="group relative overflow-hidden rounded-2xl bg-slate-50 p-8 transition-all hover:bg-white hover:shadow-xl">
              <div class="mb-6 inline-flex size-14 items-center justify-center rounded-xl bg-white text-(--brand) shadow-sm group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-scissors" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Hair Design</h3>
              <p class="mt-4 text-slate-600">Expert cuts, fades, and styling by seasoned barbers who understand your face shape and personal style.</p>
              <ul class="mt-6 space-y-3">
                <li class="flex items-center text-sm text-slate-600"><UIcon name="i-lucide-check" class="mr-2 size-4 text-(--brand)" /> Signature Haircuts</li>
                <li class="flex items-center text-sm text-slate-600"><UIcon name="i-lucide-check" class="mr-2 size-4 text-(--brand)" /> Styling & Texture</li>
                <li class="flex items-center text-sm text-slate-600"><UIcon name="i-lucide-check" class="mr-2 size-4 text-(--brand)" /> Beard Trimming</li>
              </ul>
            </div>
            <!-- Card 2 -->
            <div class="group relative overflow-hidden rounded-2xl bg-slate-50 p-8 transition-all hover:bg-white hover:shadow-xl">
              <div class="mb-6 inline-flex size-14 items-center justify-center rounded-xl bg-white text-(--brand) shadow-sm group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-sparkles" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Grooming & Skin</h3>
              <p class="mt-4 text-slate-600">Rejuvenating treatments designed to refresh your skin and enhance your natural glow.</p>
              <ul class="mt-6 space-y-3">
                <li class="flex items-center text-sm text-slate-600"><UIcon name="i-lucide-check" class="mr-2 size-4 text-(--brand)" /> Facial Treatments</li>
                <li class="flex items-center text-sm text-slate-600"><UIcon name="i-lucide-check" class="mr-2 size-4 text-(--brand)" /> Cleansing & Exfoliation</li>
                <li class="flex items-center text-sm text-slate-600"><UIcon name="i-lucide-check" class="mr-2 size-4 text-(--brand)" /> Relaxing Head Massages</li>
              </ul>
            </div>
            <!-- Card 3 -->
            <div class="group relative overflow-hidden rounded-2xl bg-slate-50 p-8 transition-all hover:bg-white hover:shadow-xl">
              <div class="mb-6 inline-flex size-14 items-center justify-center rounded-xl bg-white text-(--brand) shadow-sm group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-brush" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Luxury Finish</h3>
              <p class="mt-4 text-slate-600">The final touches that make all the difference, using premium products for a lasting impression.</p>
              <ul class="mt-6 space-y-3">
                <li class="flex items-center text-sm text-slate-600"><UIcon name="i-lucide-check" class="mr-2 size-4 text-(--brand)" /> Premium Grooming Products</li>
                <li class="flex items-center text-sm text-slate-600"><UIcon name="i-lucide-check" class="mr-2 size-4 text-(--brand)" /> Hot Towel Shave</li>
                <li class="flex items-center text-sm text-slate-600"><UIcon name="i-lucide-check" class="mr-2 size-4 text-(--brand)" /> Detailed Finishing</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section id="gallery" v-if="galleryImages.length >= 3" class="bg-slate-50 py-24 md:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="flex flex-col items-center justify-between gap-6 md:flex-row md:items-end">
            <div>
              <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">Style in Focus</h2>
              <p class="mt-4 max-w-xl text-slate-600">A glimpse into our salon experience and real results from our satisfied clients.</p>
            </div>
          </div>

          <div class="mt-12 grid grid-cols-2 gap-4 md:grid-cols-3 lg:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
                 class="group relative aspect-square overflow-hidden rounded-xl bg-slate-200">
              <img :src="img" 
                   :alt="`${businessName} style example`"
                   class="h-full w-full object-cover transition-all duration-500 group-hover:scale-110"
                   loading="lazy"
                   referrerpolicy="no-referrer"
                   @error="(e) => (e.target as HTMLImageElement).parentElement?.remove()" />
              <div class="absolute inset-0 bg-black/20 opacity-0 transition-opacity group-hover:opacity-100"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="scroll-mt-24 py-24 md:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="grid gap-16 lg:grid-cols-3">
            <!-- Sidebar stats -->
            <div class="lg:col-span-1">
              <h2 class="text-3xl font-extrabold text-slate-900">What Our Clients Say</h2>
              <div class="mt-8 flex items-center gap-4">
                <span class="text-6xl font-black text-slate-900">{{ rating }}</span>
                <div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
                  </div>
                  <p class="mt-1 text-sm font-semibold text-slate-500 uppercase tracking-wider">Based on {{ reviewCount }} Reviews</p>
                </div>
              </div>
              <div class="mt-10 space-y-4">
                <div v-for="star in [5, 4, 3, 2, 1]" :key="star" class="flex items-center gap-4">
                  <span class="w-2 text-xs font-bold text-slate-500">{{ star }}</span>
                  <div class="h-2 grow overflow-hidden rounded-full bg-slate-100">
                    <div class="h-full bg-amber-400" :style="{ width: `${(b.reviews_per_rating?.[star] || 0) / reviewCount * 100}%` }"></div>
                  </div>
                </div>
              </div>
              <a :href="b.link" target="_blank" rel="noopener noreferrer" class="mt-12 inline-flex items-center font-bold text-(--brand) hover:underline">
                Read all reviews on Google <UIcon name="i-lucide-external-link" class="ml-2 size-4" />
              </a>
            </div>

            <!-- Review Cards -->
            <div class="lg:col-span-2">
              <div class="grid gap-6 sm:grid-cols-2">
                <div v-for="rev in displayedReviews" :key="rev.review_id" class="rounded-2xl border border-slate-100 bg-white p-6 shadow-sm">
                  <div class="mb-4 flex items-center gap-3">
                    <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="sm" class="bg-slate-100" />
                    <div>
                      <p class="text-sm font-bold text-slate-900">{{ rev.Name }}</p>
                      <p class="text-xs text-slate-500">{{ rev.When }}</p>
                    </div>
                  </div>
                  <div class="mb-3 flex text-amber-400">
                    <UIcon v-for="i in rev.Rating" :key="i" name="i-lucide-star" class="size-3 fill-current" />
                  </div>
                  <p class="line-clamp-4 text-sm leading-relaxed text-slate-600">
                    {{ rev.text_original || rev.Description }}
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Band -->
      <section class="bg-slate-900 py-16 text-white">
        <div class="mx-auto max-w-7xl px-4 text-center sm:px-6">
          <h2 class="text-3xl font-extrabold sm:text-4xl">Ready to look your best?</h2>
          <p class="mt-4 text-lg text-slate-300">Walk-ins are welcome, but appointments are recommended.</p>
          <div class="mt-10 flex flex-col justify-center gap-4 sm:flex-row">
            <a :href="`tel:${phoneNumber}`" class="rounded-full bg-(--brand) px-10 py-4 text-lg font-bold text-white transition-all hover:bg-(--brand-dark) active:scale-95">
              Call {{ phoneNumber }}
            </a>
          </div>
        </div>
      </section>

      <!-- Location & Contact -->
      <section id="location" class="scroll-mt-24 py-24 md:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="grid gap-16 lg:grid-cols-2">
            <!-- Details -->
            <div>
              <h2 class="text-3xl font-extrabold text-slate-900">Visit Us</h2>
              <p class="mt-4 text-slate-600">Conveniently located in the heart of Islamabad's F-10 Markaz hub.</p>
              
              <div class="mt-10 space-y-8">
                <div class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Address</h4>
                    <p class="mt-1 text-slate-600">{{ fullAddress }}</p>
                    <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="mt-2 inline-flex items-center text-sm font-bold text-(--brand) hover:underline">
                      Get Directions <UIcon name="i-lucide-chevron-right" class="ml-1 size-4" />
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div class="w-full">
                    <h4 class="font-bold text-slate-900">Opening Hours</h4>
                    <div class="mt-3 divide-y divide-slate-100">
                      <div v-for="item in formattedHours" :key="item.day" 
                           class="flex justify-between py-2 text-sm"
                           :class="{ 'font-bold text-(--brand-ink)': item.day === currentDay }">
                        <span>{{ item.day }}</span>
                        <span>{{ item.time }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map -->
            <div class="overflow-hidden rounded-3xl bg-slate-100 shadow-inner">
              <iframe v-if="mapEmbedUrl"
                      :src="mapEmbedUrl"
                      width="100%"
                      height="100%"
                      style="border:0; min-height: 450px;"
                      allowfullscreen
                      loading="lazy"
                      referrerpolicy="no-referrer-when-downgrade">
              </iframe>
              <div v-else class="flex h-[450px] flex-col items-center justify-center p-12 text-center">
                <UIcon name="i-lucide-map" class="mb-4 size-16 text-slate-300" />
                <p class="text-slate-500">Map view unavailable. Please use the directions link.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="scroll-mt-24 bg-slate-50 py-24 md:py-32">
        <div class="mx-auto max-w-3xl px-4 sm:px-6">
          <div class="rounded-3xl bg-white p-8 shadow-xl md:p-12">
            <div class="mb-10 text-center">
              <h2 class="text-3xl font-extrabold text-slate-900">Send an Enquiry</h2>
              <p class="mt-3 text-slate-600">Have a question? Drop us a message and we'll get back to you.</p>
            </div>

            <form @submit.prevent="submitForm" class="space-y-6">
              <!-- Honeypot -->
              <div class="hidden">
                <input v-model="formData.website" type="text" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" />
              </div>

              <div class="grid gap-6 sm:grid-cols-2">
                <div class="space-y-2">
                  <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                  <input v-model="formData.name" id="name" type="text" required placeholder="Your name" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 outline-hidden focus:border-(--brand) focus:ring-2 focus:ring-amber-100" />
                </div>
                <div class="space-y-2">
                  <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                  <input v-model="formData.email" id="email" type="email" required placeholder="your@email.com" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 outline-hidden focus:border-(--brand) focus:ring-2 focus:ring-amber-100" />
                </div>
              </div>

              <div class="space-y-2">
                <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                <input v-model="formData.phone" id="phone" type="tel" placeholder="Your contact number" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 outline-hidden focus:border-(--brand) focus:ring-2 focus:ring-amber-100" />
              </div>

              <div class="space-y-2">
                <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                <textarea v-model="formData.message" id="message" required rows="4" placeholder="How can we help you?" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 outline-hidden focus:border-(--brand) focus:ring-2 focus:ring-amber-100"></textarea>
              </div>

              <div class="pt-4">
                <button type="submit" 
                        :disabled="formStatus === 'sending'"
                        class="flex w-full items-center justify-center rounded-xl bg-(--brand) py-4 text-lg font-bold text-white shadow-lg transition-all hover:bg-(--brand-dark) disabled:opacity-50">
                  <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="mr-2 size-5 animate-spin" />
                  <span v-if="formStatus === 'idle'">Send Enquiry</span>
                  <span v-if="formStatus === 'success'">Open Email App</span>
                </button>
                <p class="mt-3 text-center text-xs text-slate-400">
                  This form opens your email app with your message ready to send.
                </p>
              </div>

              <!-- Status Feedback -->
              <div v-if="formStatus === 'success'" aria-live="polite" class="mt-6 rounded-xl bg-green-50 p-4 text-center text-green-700">
                <p class="font-bold">Message Ready!</p>
                <p class="text-sm">Your email application should have opened. If not, contact us directly at {{ b.emails?.[0] || 'the salon' }}.</p>
              </div>
              <div v-if="formStatus === 'error'" aria-live="polite" class="mt-6 rounded-xl bg-red-50 p-4 text-center text-red-700">
                <p class="font-bold">Error</p>
                <p class="text-sm">Please fill in all required fields.</p>
              </div>
            </form>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 pt-24 pb-32 text-slate-400">
      <div class="mx-auto max-w-7xl px-4 sm:px-6">
        <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="col-span-1 md:col-span-2">
            <div class="flex items-center gap-2 text-white">
              <span class="text-2xl font-bold tracking-tight">DELUXE SALON</span>
            </div>
            <p class="mt-6 max-w-sm text-lg leading-relaxed">
              Serving Islamabad's stylish community with premium grooming and beauty services. Our doors are open late to fit your busy lifestyle.
            </p>
            <div class="mt-8 flex gap-4">
              <a v-if="b.link" :href="b.link" target="_blank" class="flex size-10 items-center justify-center rounded-full bg-slate-800 text-white transition-colors hover:bg-(--brand)">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
              <a :href="`tel:${phoneNumber}`" class="flex size-10 items-center justify-center rounded-full bg-slate-800 text-white transition-colors hover:bg-(--brand)">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
            </div>
          </div>

          <div>
            <h4 class="mb-6 font-bold text-white uppercase tracking-widest text-sm">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.name">
                <a :href="link.href" class="transition-colors hover:text-white">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="mb-6 font-bold text-white uppercase tracking-widest text-sm">Location</h4>
            <p class="text-sm leading-relaxed">
              {{ fullAddress }}<br />
              Markaz F-10, Islamabad
            </p>
            <p class="mt-4 text-sm font-bold text-white">
              {{ phoneNumber }}
            </p>
          </div>
        </div>

        <div class="mt-20 border-t border-slate-800 pt-8 flex flex-col items-center justify-between gap-4 md:flex-row">
          <p class="text-xs uppercase tracking-widest">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex gap-6 text-xs uppercase tracking-widest">
            <a href="#" class="hover:text-white">Privacy Policy</a>
            <a href="#" class="hover:text-white">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed inset-x-0 bottom-0 z-50 border-t border-slate-100 bg-white/95 p-3 pb-[calc(12px+env(safe-area-inset-bottom))] backdrop-blur-md md:hidden">
      <div class="mx-auto flex max-w-md gap-3">
        <a :href="`tel:${phoneNumber}`" class="flex flex-1 items-center justify-center gap-2 rounded-xl bg-(--brand) py-3 font-bold text-white shadow-lg active:scale-95">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call
        </a>
        <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="flex flex-1 items-center justify-center gap-2 rounded-xl border-2 border-slate-200 bg-white py-3 font-bold text-slate-700 active:scale-95">
          <UIcon name="i-lucide-map-pin" class="size-5" />
          Directions
        </a>
      </div>
    </div>

  </div>
</template>

<style>
/* Custom Brand Integration */
:root {
  --brand: #B48A30;
  --brand-dark: #8C6A24;
  --brand-soft: #F9F5EB;
  --brand-ink: #5C4619;
}

/* Ensure smooth image transitions */
img {
  transition: opacity 0.3s ease-in-out;
}

/* Custom scroll padding for anchors */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Typography refinement */
.text-balance {
  text-wrap: balance;
}
.text-pretty {
  text-wrap: pretty;
}
</style>
