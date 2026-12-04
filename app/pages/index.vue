<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Deluxe Hair & Beauty Salon F10",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Shop No 2, Deluxe Hair & Beauty Salon F10, Pak Plaza, Basement Service Road, Markaz F 10/3 F-10, Islamabad, 00000, Pakistan",
  complete_address: {
    borough: "Markaz F 10/3 F-10",
    street: "Shop No 2, Pak Plaza, Basement Service Road",
    city: "Islamabad",
    postal_code: "00000",
    state: "",
    country: "PK"
  },
  phone: "+92 311 2222998",
  review_count: 76,
  review_rating: 4.9,
  reviews_per_rating: {
    "1": 2,
    "2": 0,
    "3": 0,
    "4": 1,
    "5": 73
  },
  latitude: 33.6967461,
  longitude: 73.01266199999999,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcYbMjHjT7vyPbMdXcICzdlpco9kqH4CaSXH1NBk88JpZ6p2m3WrqSGJZx_kES4ivFJpKNQse5v9RKVdhEBwtRH7Pza35L-TXOodJE26nNNiAHPZ41sOJV2nStXnKt44bKhXIJOsw=w1200-k-no",
  open_hours: {
    "Monday": ["9 AM–2 AM"],
    "Tuesday": ["9 AM–2 AM"],
    "Wednesday": ["9 AM–2 AM"],
    "Thursday": ["9 AM–2 AM"],
    "Friday": ["9 AM–2 AM"],
    "Saturday": ["9 AM–2 AM"],
    "Sunday": ["9 AM–2 AM"]
  },
  user_reviews: [
    {
      "Name": "mehmood mughal",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjXMSFCvmpckv-jdfJvlZw7AqUM8WZdS2iZf9v0JRjFA_hJtniZOGg=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "published_at": "2024-03-17T15:58:22.36235Z",
      "text_original": "The best saloon in Town. Deluxe saloon\nGiving you the best service.\nThe best thing about the staff is that their attitude is so positive and friendly. Must visit this saloon . The charges of this saloon are minimal.",
      "Images": [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLd9MyBEUfJN5oIVg8CuIb01A6PR94hJZVwLRpcubBCpNVV7Xs7ZVv84TS5MvO7wtiwStPj9-yoLjmMwYfn3zdOn2Pj_bI71FW-TYdN5-oX8hh3U2H_kfBFiRckzieI8exQ2EYa4=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfm8bOPUthNAA9KOtlo8RzIsBrogeMegIGsPVYozTBb6MySv-GnyhYMxO18mz3SeXKzGFo00eQ-yaDDgf3E3rd5EGvvRrUFSoaJNwzcw1UaXpMr1gHdwEJ6q8kPWKo_Yt7dXoFU=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLe09W6HfroXqG2KFkSpPxEw4QdEmZOOhAaEomdzS2cpwW9qkt_OcQNc5-22X9fe-9wnigDi_ZRdQgxZdafYrx4A8P_eUE3VxgvVjp0y2yGE23EslIEE_EPxK_As_V1QgHDOFGJCdA=k-no"
      ]
    },
    {
      "Name": "Asheer Abbas",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIbIez7mYGrIcFtcG2C6DYVevhQT0BtPk9-Gi2HrUSztE6CN-I=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "published_at": "2024-04-01T09:08:46.03431Z",
      "text_original": "Great service. It's rare to find barbers who can make/trim beards in the way the customer asks. Must visit boys!"
    },
    {
      "Name": "Muqaddas Malik",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIx74coevQ0YdFF7ARvtnJhb_7xWq6QpZgrlKtt6EQDMQuJWA=s120-c-rp-mo-br100",
      "Rating": 5,
      "published_at": "2026-11-07T18:29:46.363084Z",
      "text_original": "Relaxing and highly recommended"
    },
    {
      "Name": "Nizam Tarar",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUPz6dtc9RSC5LnKyrb3yRWR8hL74BpmlA7Ct7rbJl4D92aifEp=s120-c-rp-mo-br100",
      "Rating": 1,
      "published_at": "2025-11-27T12:58:14.634249Z",
      "text_original": "This was hands down one of the worst salon experiences I’ve ever had in Islamabad. The F-10 salon operates with shockingly unprofessional staff... the haircut was uneven, outdated, and completely careless."
    }
  ],
  link: "https://www.google.com/maps/place/Deluxe+Hair+%26+Beauty+Salon+F10/data=!4m7!3m6!1s0x38dfbf0ab2694587:0xddec2a8fc4efd0bd!8m2!3d33.6967461!4d73.012662!16s%2Fg%2F11trm9dx0h!19sChIJh0Vpsgq_3zgRvdDvxI8q7N0?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  place_id: "ChIJh0Vpsgq_3zgRvdDvxI8q7N0"
}

const brandColors = {
  '--brand': '#0d9488', // teal-600
  '--brand-dark': '#0f766e', // teal-700
  '--brand-soft': '#f0fdfa', // teal-50
  '--brand-ink': '#134e4a', // teal-900
}

const isMenuOpen = ref(false)
const mountedDay = ref<string | null>(null)
const imageErrors = ref(new Set())

onMounted(() => {
  try {
    mountedDay.value = new Intl.DateTimeFormat('en-US', { 
      weekday: 'long', 
      timeZone: business.timezone || 'UTC' 
    }).format(new Date())
  } catch (e) {
    mountedDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
  
  const handleEscape = (e: KeyboardEvent) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  }
  window.addEventListener('keydown', handleEscape)
  onUnmounted(() => window.removeEventListener('keydown', handleEscape))
})

const formattedAddress = computed(() => {
  const { street, borough, city } = business.complete_address
  return [street, borough, city].filter(Boolean).join(', ')
})

const telLink = computed(() => `tel:${business.phone.replace(/[^0-9+]/g, '')}`)

const googleMapsLink = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
})

const galleryImages = computed(() => {
  const imgs = []
  if (business.thumbnail) imgs.push({ url: business.thumbnail, alt: `${business.title} exterior` })
  business.user_reviews.forEach(rev => {
    rev.Images?.forEach(img => {
      imgs.push({ url: img, alt: `Photo shared by ${rev.Name} in a review` })
    })
  })
  return imgs.filter((v, i, a) => a.findIndex(t => t.url === v.url) === i).slice(0, 9)
})

const services = ["Haircut & Styling", "Beard Trimming & Shaping", "Face Relaxing Treatments", "Mehndi Art", "Professional Grooming"]

const handleImageError = (url: string) => {
  imageErrors.value.add(url)
}

const formatDate = (iso: string) => {
  const d = new Date(iso)
  return d.toLocaleDateString('en-US', { month: 'long', year: 'numeric' })
}

useSeoMeta({
  title: `${business.title} | Premium ${business.category} in Markaz F-10`,
  description: `Experience professional grooming at ${business.title} in Islamabad. Open daily 9 AM – 2 AM. Rated ${business.review_rating}/5 by ${business.review_count} clients.`,
  ogTitle: `${business.title} | ${business.category} Islamabad`,
  ogDescription: `Professional hair and beauty services in Markaz F-10. Expert barbers and relaxing environment. Open late until 2 AM.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.borough,
      postalCode: business.complete_address.postal_code,
      addressCountry: 'PK',
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    telephone: business.phone,
    openingHoursSpecification: Object.entries(business.open_hours).map(([day, ranges]) => ({
      dayOfWeek: day,
      opens: ranges[0].split('–')[0],
      closes: ranges[0].split('–')[1],
    })),
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    }
  })
])
</script>

<template>
  <div :style="brandColors" class="min-h-dvh bg-white font-sans text-gray-900 antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg focus:ring-2 focus:ring-(--brand) focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-gray-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-gray-900">{{ business.title }}</span>
        </div>

        <nav class="hidden md:flex md:items-center md:gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" class="text-sm font-medium text-gray-600 transition-colors hover:text-(--brand-ink)">{{ item }}</a>
          <a :href="telLink" class="inline-flex items-center justify-center rounded-full bg-(--brand) px-5 py-2 text-sm font-semibold text-white shadow-sm transition-all hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 focus-visible:outline-hidden">
            Call Now
          </a>
        </nav>

        <button @click="isMenuOpen = !isMenuOpen" class="rounded-md p-2 text-gray-600 hover:bg-gray-100 md:hidden" :aria-expanded="isMenuOpen" aria-controls="mobile-menu" aria-label="Toggle menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-16 border-b border-gray-200 bg-white p-4 shadow-xl md:hidden">
          <div class="flex flex-col gap-4">
            <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" @click="isMenuOpen = false" class="block py-2 text-lg font-medium text-gray-900 border-b border-gray-50">{{ item }}</a>
            <a :href="telLink" class="flex items-center justify-center rounded-xl bg-(--brand) py-4 text-center font-bold text-white shadow-md">
              <UIcon name="i-lucide-phone" class="mr-2 size-5" />
              Call {{ business.phone }}
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section id="home" class="relative overflow-hidden bg-white py-12 md:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="max-w-2xl motion-safe:animate-fade-in">
              <UBadge color="neutral" variant="subtle" class="mb-6 rounded-full px-3 py-1 font-medium text-(--brand-ink)">
                Premium Salon in F-10 Markaz
              </UBadge>
              <h1 class="text-4xl font-extrabold tracking-tight text-gray-900 sm:text-6xl md:text-pretty">
                {{ business.title }}
              </h1>
              <p class="mt-6 text-lg leading-8 text-gray-600 sm:text-xl">
                Experience exceptional grooming and beauty services in the heart of Islamabad. From professional beard trims to stylish haircuts, our friendly staff provides premium service at accessible rates.
              </p>
              
              <div class="mt-4 flex items-center gap-4">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-medium text-gray-700">
                  {{ business.review_rating }} ({{ business.review_count }} reviews)
                </span>
              </div>

              <div class="mt-10 flex flex-col gap-4 sm:flex-row sm:items-center">
                <a :href="telLink" class="inline-flex h-12 items-center justify-center rounded-xl bg-(--brand) px-8 text-base font-bold text-white shadow-lg transition-all hover:bg-(--brand-dark) hover:shadow-xl focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2">
                  Call to Book
                </a>
                <a :href="googleMapsLink" target="_blank" rel="noopener noreferrer" class="inline-flex h-12 items-center justify-center rounded-xl border border-gray-200 bg-white px-8 text-base font-bold text-gray-900 shadow-sm transition-all hover:bg-gray-50">
                  <UIcon name="i-lucide-map-pin" class="mr-2 size-5 text-gray-400" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="relative lg:aspect-square">
              <div class="absolute -inset-4 rounded-3xl bg-(--brand-soft) lg:inset-y-8 lg:-right-4"></div>
              <img 
                v-if="business.thumbnail && !imageErrors.has(business.thumbnail)"
                :src="business.thumbnail" 
                :alt="`${business.title} – ${business.category}`"
                width="600"
                height="600"
                loading="eager"
                fetchpriority="high"
                class="relative h-full w-full rounded-2xl object-cover shadow-2xl ring-1 ring-gray-900/5"
                @error="handleImageError(business.thumbnail)"
              >
              <div v-else class="relative flex h-full w-full items-center justify-center rounded-2xl bg-gray-50">
                <UIcon name="i-lucide-scissors" class="size-24 text-gray-200" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="border-y border-gray-100 bg-gray-50 py-8">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-4 text-center md:grid-cols-4">
            <div class="p-4">
              <div class="text-2xl font-bold text-(--brand-ink)">{{ business.review_rating }} / 5</div>
              <div class="text-xs font-medium uppercase tracking-wider text-gray-500">Rating</div>
            </div>
            <div class="p-4 border-l border-gray-200">
              <div class="text-2xl font-bold text-(--brand-ink)">Daily</div>
              <div class="text-xs font-medium uppercase tracking-wider text-gray-500">Service</div>
            </div>
            <div class="p-4 border-l border-gray-200">
              <div class="text-2xl font-bold text-(--brand-ink)" v-if="mountedDay">9 AM – 2 AM</div>
              <div class="text-2xl font-bold text-(--brand-ink)" v-else>Late Night</div>
              <div class="text-xs font-medium uppercase tracking-wider text-gray-500">Hours</div>
            </div>
            <div class="p-4 border-l border-gray-200">
              <div class="text-2xl font-bold text-(--brand-ink)">F-10 Markaz</div>
              <div class="text-xs font-medium uppercase tracking-wider text-gray-500">Location</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="scroll-mt-24 py-16 md:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-3xl text-center">
            <h2 class="text-base font-semibold leading-7 text-(--brand-ink)">The Deluxe Experience</h2>
            <p class="mt-2 text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Expert Grooming, Friendly Service</p>
            <p class="mt-6 text-lg leading-8 text-gray-600">
              Deluxe Hair & Beauty Salon is dedicated to providing premium grooming experiences in Islamabad. Our clients highlight our positive, professional staff and precise haircuts tailored to individual requests. Whether you're visiting for a quick trim or a relaxing facial treatment, we ensure every visit leaves you looking and feeling your best.
            </p>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 bg-(--brand-soft) py-16 md:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-center justify-between gap-8 md:flex-row">
            <div class="md:w-1/2">
              <h2 class="text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Professional Services</h2>
              <p class="mt-4 text-lg text-gray-600">Comprehensive hair and beauty solutions delivered by skilled professionals.</p>
              
              <ul class="mt-8 space-y-4">
                <li v-for="service in services" :key="service" class="flex items-center gap-3">
                  <div class="flex size-6 shrink-0 items-center justify-center rounded-full bg-(--brand) text-white">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-lg font-medium text-gray-700">{{ service }}</span>
                </li>
              </ul>
              
              <div class="mt-10">
                <a :href="telLink" class="inline-flex items-center font-bold text-(--brand-ink) hover:underline">
                  Inquire about specific services
                  <UIcon name="i-lucide-arrow-right" class="ml-2 size-5" />
                </a>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-4 md:w-1/2">
              <div class="rounded-2xl bg-white p-8 shadow-sm">
                <UIcon name="i-lucide-scissors" class="size-10 text-(--brand)" />
                <h3 class="mt-4 font-bold text-gray-900">Expert Cuts</h3>
                <p class="mt-2 text-sm text-gray-500">Modern and classic styles tailored to your face shape.</p>
              </div>
              <div class="translate-y-8 rounded-2xl bg-white p-8 shadow-sm">
                <UIcon name="i-lucide-smile" class="size-10 text-(--brand)" />
                <h3 class="mt-4 font-bold text-gray-900">Relaxing Care</h3>
                <p class="mt-2 text-sm text-gray-500">Soothing treatments for a complete grooming experience.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-16 md:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-12">
            <h2 class="text-3xl font-bold tracking-tight text-gray-900">Gallery</h2>
            <p class="mt-2 text-gray-600">Photos shared by guests and our team on Google.</p>
          </div>
          
          <div class="grid grid-cols-2 gap-4 sm:grid-cols-3">
            <div v-for="(img, idx) in galleryImages" :key="img.url" 
                 :class="[idx === 0 ? 'col-span-2 row-span-2' : '', 'overflow-hidden rounded-xl bg-gray-100 shadow-sm']">
              <img 
                v-if="!imageErrors.has(img.url)"
                :src="img.url" 
                :alt="img.alt" 
                class="h-full w-full object-cover transition-transform duration-500 hover:scale-105"
                width="800"
                height="800"
                loading="lazy"
                decoding="async"
                @error="handleImageError(img.url)"
              >
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="scroll-mt-24 border-t border-gray-100 py-16 md:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-3">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-gray-900">Client Feedback</h2>
              <div class="mt-6 flex items-center gap-4">
                <div class="text-5xl font-extrabold text-gray-900">{{ business.review_rating }}</div>
                <div>
                  <div class="flex text-amber-500">
                    <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-5 fill-current" />
                  </div>
                  <div class="mt-1 text-sm text-gray-500">Based on {{ business.review_count }} reviews</div>
                </div>
              </div>

              <div class="mt-8 space-y-3">
                <div v-for="rating in ['5', '4', '3', '2', '1']" :key="rating" class="flex items-center gap-4 text-sm">
                  <span class="w-2 font-medium">{{ rating }}</span>
                  <div class="relative h-2 w-full overflow-hidden rounded-full bg-gray-100">
                    <div 
                      class="absolute inset-y-0 left-0 bg-amber-400"
                      :style="{ width: `${(Number(business.reviews_per_rating[rating as keyof typeof business.reviews_per_rating]) / business.review_count) * 100}%` }"
                    ></div>
                  </div>
                  <span class="w-8 text-right text-gray-400">{{ business.reviews_per_rating[rating as keyof typeof business.reviews_per_rating] }}</span>
                </div>
              </div>
              
              <div class="mt-10">
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-sm font-bold text-(--brand-ink) hover:underline">
                  Read all reviews on Google
                </a>
              </div>
            </div>

            <div class="lg:col-span-2">
              <div class="mb-6 text-sm font-medium text-gray-500 italic">Selected reviews</div>
              <div class="grid gap-6 sm:grid-cols-2">
                <article v-for="review in business.user_reviews.filter(r => r.text_original)" :key="review.published_at" class="flex flex-col rounded-2xl border border-gray-100 bg-white p-6 shadow-xs">
                  <div class="flex items-center gap-3">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                    <div>
                      <div class="font-bold text-gray-900">{{ review.Name }}</div>
                      <div class="text-xs text-gray-400">{{ formatDate(review.published_at) }}</div>
                    </div>
                  </div>
                  <div class="mt-4 flex text-amber-500">
                    <UIcon name="i-lucide-star" v-for="i in review.Rating" :key="i" class="size-4 fill-current" />
                  </div>
                  <p class="mt-4 line-clamp-6 text-sm leading-relaxed text-gray-600 whitespace-pre-line">
                    {{ review.text_original }}
                  </p>
                </article>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section class="bg-gray-900 py-16 text-white md:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold">Visit Our Salon</h2>
              <p class="mt-4 text-gray-400">Located conveniently in Markaz F-10, Pak Plaza Basement Service Road.</p>
              
              <div class="mt-12 space-y-8">
                <div class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-white/10">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="font-bold">Address</h3>
                    <p class="mt-1 text-gray-400">{{ formattedAddress }}</p>
                    <a :href="googleMapsLink" target="_blank" rel="noopener noreferrer" class="mt-2 inline-block text-sm font-bold text-(--brand) hover:underline">
                      Open in Maps
                    </a>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-white/10">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="font-bold">Phone</h3>
                    <p class="mt-1 text-gray-400">{{ business.phone }}</p>
                    <a :href="telLink" class="mt-2 inline-block text-sm font-bold text-(--brand) hover:underline">
                      Call Now
                    </a>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-white/10">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
                  </div>
                  <div class="grow">
                    <h3 class="font-bold">Business Hours</h3>
                    <div class="mt-4 space-y-2">
                      <div 
                        v-for="(ranges, day) in business.open_hours" 
                        :key="day" 
                        class="flex justify-between border-b border-white/5 py-1 text-sm"
                        :class="{ 'font-bold text-(--brand)': mountedDay === day }"
                      >
                        <span :class="{ 'opacity-50': mountedDay !== day }">{{ day }}</span>
                        <span>{{ ranges[0] }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="h-[400px] overflow-hidden rounded-3xl lg:h-full">
              <iframe 
                :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                class="h-full w-full grayscale contrast-125"
                style="border:0;" 
                allowfullscreen="true" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Map showing Deluxe Hair & Beauty Salon F10"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 py-16 md:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="rounded-3xl bg-(--brand) p-8 text-center text-white shadow-2xl md:p-16">
            <h2 class="text-3xl font-extrabold sm:text-5xl">Ready for a new look?</h2>
            <p class="mx-auto mt-6 max-w-xl text-lg text-white/80">
              Walk-ins are welcome, but we recommend calling ahead to ensure minimal wait time. Our team is ready to provide you with the best grooming service in town.
            </p>
            <div class="mt-10 flex flex-col items-center justify-center gap-4 sm:flex-row">
              <a :href="telLink" class="inline-flex items-center rounded-xl bg-white px-8 py-4 text-lg font-bold text-(--brand-ink) shadow-md transition-all hover:bg-gray-50 active:scale-95">
                <UIcon name="i-lucide-phone" class="mr-2 size-6" />
                Call {{ business.phone }}
              </a>
              <a :href="googleMapsLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center rounded-xl bg-white/10 px-8 py-4 text-lg font-bold text-white backdrop-blur-md transition-all hover:bg-white/20">
                Get Directions
              </a>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-gray-100 bg-white py-12">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 md:grid-cols-4">
          <div class="col-span-2">
            <div class="text-xl font-bold text-gray-900">{{ business.title }}</div>
            <p class="mt-4 max-w-xs text-sm text-gray-500">
              Premium beauty and hair services located in Markaz F-10, Islamabad. Professional grooming for modern standards.
            </p>
          </div>
          <div>
            <h3 class="text-sm font-bold uppercase tracking-wider text-gray-900">Navigation</h3>
            <ul class="mt-4 space-y-2 text-sm text-gray-500">
              <li><a href="#about" class="hover:text-(--brand-ink)">About Us</a></li>
              <li><a href="#services" class="hover:text-(--brand-ink)">Services</a></li>
              <li><a href="#reviews" class="hover:text-(--brand-ink)">Reviews</a></li>
              <li><a href="#contact" class="hover:text-(--brand-ink)">Contact</a></li>
            </ul>
          </div>
          <div>
            <h3 class="text-sm font-bold uppercase tracking-wider text-gray-900">Contact</h3>
            <ul class="mt-4 space-y-2 text-sm text-gray-500">
              <li>{{ business.phone }}</li>
              <li>{{ formattedAddress }}</li>
            </ul>
          </div>
        </div>
        <div class="mt-12 flex flex-col items-center justify-between border-t border-gray-100 pt-8 sm:flex-row">
          <p class="text-xs text-gray-400">&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <div class="mt-4 flex gap-4 text-xs text-gray-400 sm:mt-0">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-gray-600">View on Google Maps</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@keyframes fade-in {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-fade-in {
  animation: fade-in 0.8s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}
</style>
