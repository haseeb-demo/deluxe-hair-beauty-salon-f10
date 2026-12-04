<script setup lang="ts">
import { ref } from 'vue'

const business = {
  title: "Deluxe Hair & Beauty Salon F10",
  category: "Beauty Salon",
  address: "Shop No 2, Pak Plaza, Basement Service Road, Markaz F 10/3 F-10, Islamabad, Pakistan",
  phone: "+92 311 2222998",
  rating: 4.9,
  reviewCount: 76,
  mapLink: "https://www.google.com/maps/place/Deluxe+Hair+%26+Beauty+Salon+F10/data=!4m7!3m6!1s0x38dfbf0ab2694587:0xddec2a8fc4efd0bd!8m2!3d33.6967461!4d73.012662!16s%2Fg%2F11trm9dx0h!19sChIJh0Vpsgq_3zgRvdDvxI8q7N0?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcYbMjHjT7vyPbMdXcICzdlpco9kqH4CaSXH1NBk88JpZ6p2m3WrqSGJZx_kES4ivFJpKNQse5v9RKVdhEBwtRH7Pza35L-TXOodJE26nNNiAHPZ41sOJV2nStXnKt44bKhXIJOsw=w408-h306-k-no",
  hours: {
    Monday: "9 AM – 2 AM",
    Tuesday: "9 AM – 2 AM",
    Wednesday: "9 AM – 2 AM",
    Thursday: "9 AM – 2 AM",
    Friday: "9 AM – 2 AM",
    Saturday: "9 AM – 2 AM",
    Sunday: "9 AM – 2 AM"
  },
  services: [
    {
      name: "Hair Styling & Cuts",
      description: "Professional cuts, styling, and modern grooming tailored to your look by experienced stylists.",
      icon: "i-lucide-scissors"
    },
    {
      name: "Beard Grooming & Trimming",
      description: "Precision beard trims, shaping, and hot towel treatments for a clean, sharp finish.",
      icon: "i-lucide-user"
    },
    {
      name: "Relaxing Treatments",
      description: "Unwind with soothing head massages, facial treatments, and premium skincare services.",
      icon: "i-lucide-sparkles"
    },
    {
      name: "Special Occasion Styling",
      description: "Expert grooming and event styling to ensure you look your absolute best for any celebration.",
      icon: "i-lucide-star"
    }
  ],
  reviews: [
    {
      name: "mehmood mughal",
      rating: 5,
      date: "2 years ago",
      text: "The best saloon in Town. Deluxe saloon Giving you the best service. The best thing about the staff is that their attitude is so positive and friendly. Must visit this saloon . The charges of this saloon are minimal.",
      avatar: "https://lh3.googleusercontent.com/a-/ALV-UjXMSFCvmpckv-jdfJvlZw7AqUM8WZdS2iZf9v0JRjFA_hJtniZOGg=s120-c-rp-mo-ba12-br100",
      images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLd9MyBEUfJN5oIVg8CuIb01A6PR94hJZVwLRpcubBCpNVV7Xs7ZVv84TS5MvO7wtiwStPj9-yoLjmMwYfn3zdOn2Pj_bI71FW-TYdN5-oX8hh3U2H_kfBFiRckzieI8exQ2EYa4=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfm8bOPUthNAA9KOtlo8RzIsBrogeMegIGsPVYozTBb6MySv-GnyhYMxO18mz3SeXKzGFo00eQ-yaDDgf3E3rd5EGvvRrUFSoaJNwzcw1UaXpMr1gHdwEJ6q8kPWKo_Yt7dXoFU=k-no"
      ]
    },
    {
      name: "Asheer Abbas",
      rating: 5,
      date: "2 years ago",
      text: "Great service. It's rare to find barbers who can make/trim beards in the way the customer asks. Must visit boys!",
      avatar: "https://lh3.googleusercontent.com/a/ACg8ocIbIez7mYGrIcFtcG2C6DYVevhQT0BtPk9-Gi2HrUSztE6CN-I=s120-c-rp-mo-ba12-br100"
    },
    {
      name: "Muqaddas Malik",
      rating: 5,
      date: "3 weeks ago",
      text: "Relaxing and highly recommended",
      avatar: "https://lh3.googleusercontent.com/a/ACg8ocIx74coevQ0YdFF7ARvtnJhb_7xWq6QpZgrlKtt6EQDMQuJWA=s120-c-rp-mo-br100"
    }
  ]
}

const mobileMenuOpen = ref(false)

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Visit ${business.title} in F-10 Markaz, Islamabad. Top-rated beauty salon and grooming services with professional staff and welcoming atmosphere.`,
  ogTitle: `${business.title} | ${business.category}`,
  ogDescription: `Professional beauty & grooming services in F-10 Markaz, Islamabad. Rated 4.9/5 by our valued clients.`
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-rose-100 selection:text-rose-900">
    <!-- Top Announcement Bar -->
    <div class="bg-rose-900 text-white text-xs sm:text-sm py-2 px-4 text-center font-medium tracking-wide">
      ✨ Open Daily from 9:00 AM to 2:00 AM • Visit us at F-10/3 Markaz, Islamabad
    </div>

    <!-- Header / Navigation -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur border-b border-gray-100 transition-all">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-rose-50 text-rose-700 flex items-center justify-center font-bold text-lg shadow-sm group-hover:bg-rose-100 transition-colors">
            D
          </div>
          <div>
            <span class="font-bold text-lg sm:text-xl tracking-tight text-gray-900 block leading-tight">Deluxe Salon</span>
            <span class="text-xs text-rose-700 font-medium tracking-wider uppercase">Hair & Beauty F-10</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 font-medium text-sm text-gray-600">
          <a href="#about" class="hover:text-rose-700 transition-colors">About</a>
          <a href="#services" class="hover:text-rose-700 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-rose-700 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-rose-700 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-rose-700 transition-colors">Contact</a>
        </nav>

        <!-- CTA Button -->
        <div class="hidden sm:flex items-center gap-4">
          <UButton
            :to="`tel:${business.phone}`"
            icon="i-lucide-phone"
            color="rose"
            variant="solid"
            size="md"
            class="rounded-xl font-semibold shadow-sm hover:shadow transition-all"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 rounded-lg text-gray-700 hover:bg-gray-100 focus:outline-none"
          aria-label="Toggle menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" class="md:hidden border-b border-gray-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a 
          @click="mobileMenuOpen = false" 
          href="#about" 
          class="block py-2 text-base font-medium text-gray-700 hover:text-rose-700"
        >
          About
        </a>
        <a 
          @click="mobileMenuOpen = false" 
          href="#services" 
          class="block py-2 text-base font-medium text-gray-700 hover:text-rose-700"
        >
          Services
        </a>
        <a 
          @click="mobileMenuOpen = false" 
          href="#reviews" 
          class="block py-2 text-base font-medium text-gray-700 hover:text-rose-700"
        >
          Reviews
        </a>
        <a 
          @click="mobileMenuOpen = false" 
          href="#hours" 
          class="block py-2 text-base font-medium text-gray-700 hover:text-rose-700"
        >
          Hours
        </a>
        <a 
          @click="mobileMenuOpen = false" 
          href="#contact" 
          class="block py-2 text-base font-medium text-gray-700 hover:text-rose-700"
        >
          Contact
        </a>
        <div class="pt-2">
          <UButton
            :to="`tel:${business.phone}`"
            icon="i-lucide-phone"
            color="rose"
            block
            size="lg"
            class="rounded-xl font-semibold"
          >
            Call Now: {{ business.phone }}
          </UButton>
        </div>
      </div>
    </header>

    <!-- Hero Section -->
    <section class="relative overflow-hidden bg-gradient-to-b from-rose-50/50 via-white to-white py-16 sm:py-24 lg:py-32">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
          <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
            <div class="inline-flex items-center gap-2 bg-rose-100/80 text-rose-800 px-3.5 py-1.5 rounded-full text-xs font-semibold tracking-wide">
              <UIcon name="i-lucide-star" class="w-4 h-4 fill-rose-600 text-rose-600" />
              <span>Rated 4.9/5 by {{ business.reviewCount }}+ Local Clients</span>
            </div>
            
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight leading-[1.1]">
              Elevate Your Look at <span class="text-rose-700">Deluxe Hair & Beauty</span>
            </h1>
            
            <p class="text-lg sm:text-xl text-gray-600 max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed">
              Discover exceptional styling, precision haircuts, beard grooming, and relaxing beauty treatments in the heart of F-10 Markaz, Islamabad.
            </p>

            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
              <UButton
                :to="`tel:${business.phone}`"
                icon="i-lucide-phone-call"
                color="rose"
                size="xl"
                class="w-full sm:w-auto rounded-xl font-semibold px-8 shadow-md hover:shadow-lg transition-all"
              >
                Book Appointment
              </UButton>
              <UButton
                :to="business.mapLink"
                target="_blank"
                icon="i-lucide-map-pin"
                color="gray"
                variant="outline"
                size="xl"
                class="w-full sm:w-auto rounded-xl font-semibold px-8"
              >
                Get Directions
              </UButton>
            </div>

            <div class="pt-6 border-t border-gray-100 flex items-center justify-center lg:justify-start gap-8 text-sm text-gray-500 font-medium">
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="w-5 h-5 text-rose-600" />
                <span>Open Daily: 9 AM - 2 AM</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-rose-600" />
                <span>F-10 Markaz, Islamabad</span>
              </div>
            </div>
          </div>

          <!-- Hero Image -->
          <div class="lg:col-span-5 relative">
            <div class="relative mx-auto max-w-md lg:max-w-none">
              <div class="absolute -inset-2 bg-gradient-to-tr from-rose-200 to-rose-100 rounded-3xl transform rotate-1 filter blur-sm"></div>
              <img 
                :src="business.thumbnail" 
                :alt="business.title"
                class="relative rounded-2xl shadow-xl w-full h-[400px] sm:h-[450px] object-cover border border-gray-100"
              />
              <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-lg border border-gray-100 hidden sm:flex items-center gap-3">
                <div class="w-12 h-12 bg-rose-50 rounded-xl flex items-center justify-center text-rose-600 font-bold text-xl">
                  4.9
                </div>
                <div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                  </div>
                  <span class="text-xs text-gray-500 font-medium">Based on 76+ Google Reviews</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Trust Highlights -->
    <section class="border-y border-gray-100 bg-gray-50/50 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
          <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
            <div class="text-3xl font-extrabold text-rose-700 mb-1">4.9 / 5.0</div>
            <div class="text-sm font-medium text-gray-600">Google Rating</div>
          </div>
          <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
            <div class="text-3xl font-extrabold text-rose-700 mb-1">76+</div>
            <div class="text-sm font-medium text-gray-600">Satisfied Reviews</div>
          </div>
          <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
            <div class="text-3xl font-extrabold text-rose-700 mb-1">17 Hours</div>
            <div class="text-sm font-medium text-gray-600">Daily Availability</div>
          </div>
          <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
            <div class="text-3xl font-extrabold text-rose-700 mb-1">F-10</div>
            <div class="text-sm font-medium text-gray-600">Prime Islamabad Location</div>
          </div>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 sm:py-28 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
          <div class="lg:col-span-6">
            <div class="relative">
              <img 
                :src="business.thumbnail" 
                alt="Salon Interior" 
                class="rounded-3xl shadow-lg w-full h-[420px] object-cover border border-gray-100"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-gray-900/30 to-transparent rounded-3xl"></div>
              <div class="absolute bottom-6 left-6 right-6 text-white p-4">
                <span class="text-xs uppercase tracking-widest bg-rose-600/90 px-3 py-1 rounded-full font-semibold">Welcome</span>
                <p class="text-lg font-bold mt-2">Your destination for premium grooming & beauty in Islamabad.</p>
              </div>
            </div>
          </div>
          <div class="lg:col-span-6 space-y-6">
            <div class="inline-flex items-center gap-2 text-rose-700 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-sparkles" class="w-4 h-4" />
              <span>About Our Salon</span>
            </div>
            
            <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
              Friendly Staff, Expert Care & Exceptional Results
            </h2>
            
            <p class="text-gray-600 text-base sm:text-lg leading-relaxed">
              Located conveniently in Pak Plaza, Basement Service Road, Markaz F-10/3, Deluxe Hair & Beauty Salon offers top-tier grooming services designed to help you look and feel your absolute best. 
            </p>

            <p class="text-gray-600 text-base leading-relaxed">
              Our professional team takes pride in providing friendly, attentive service tailored to your precise preferences—whether you are looking for a sharp modern haircut, precision beard grooming, or a relaxing self-care session.
            </p>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
              <div class="flex items-start gap-3">
                <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center flex-shrink-0 mt-1">
                  <UIcon name="i-lucide-check" class="w-4 h-4" />
                </div>
                <span class="text-gray-700 font-medium">Positive & Friendly Staff</span>
              </div>
              <div class="flex items-start gap-3">
                <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center flex-shrink-0 mt-1">
                  <UIcon name="i-lucide-check" class="w-4 h-4" />
                </div>
                <span class="text-gray-700 font-medium">Minimal & Fair Pricing</span>
              </div>
              <div class="flex items-start gap-3">
                <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center flex-shrink-0 mt-1">
                  <UIcon name="i-lucide-check" class="w-4 h-4" />
                </div>
                <span class="text-gray-700 font-medium">Extended Opening Hours</span>
              </div>
              <div class="flex items-start gap-3">
                <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center flex-shrink-0 mt-1">
                  <UIcon name="i-lucide-check" class="w-4 h-4" />
                </div>
                <span class="text-gray-700 font-medium">Prime F-10 Markaz Location</span>
              </div>
            </div>

            <div class="pt-4">
              <UButton
                :to="`tel:${business.phone}`"
                icon="i-lucide-phone"
                color="rose"
                size="lg"
                class="rounded-xl font-semibold px-6"
              >
                Book Your Visit
              </UButton>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Services / Offerings Section -->
    <section id="services" class="py-20 sm:py-28 bg-gray-50/50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
          <div class="inline-flex items-center gap-2 text-rose-700 font-semibold text-sm uppercase tracking-wider">
            <UIcon name="i-lucide-scissors" class="w-4 h-4" />
            <span>Our Offerings</span>
          </div>
          <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
            Professional Salon & Grooming Services
          </h2>
          <p class="text-gray-600 text-base sm:text-lg">
            Experience top-quality care delivered by skilled professionals dedicated to your satisfaction.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          <div 
            v-for="(service, index) in business.services" 
            :key="index"
            class="bg-white p-8 rounded-3xl shadow-sm border border-gray-100 hover:shadow-md hover:border-rose-100 transition-all group"
          >
            <div class="w-14 h-14 rounded-2xl bg-rose-50 text-rose-700 flex items-center justify-center text-xl mb-6 group-hover:bg-rose-700 group-hover:text-white transition-colors">
              <UIcon :name="service.icon" class="w-7 h-7" />
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-3">{{ service.name }}</h3>
            <p class="text-gray-600 text-sm leading-relaxed mb-6">{{ service.description }}</p>
            <a 
              :href="`tel:${business.phone}`" 
              class="inline-flex items-center gap-2 text-sm font-semibold text-rose-700 hover:text-rose-800 transition-colors"
            >
              <span>Inquire & Book</span>
              <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- Why Choose Us -->
    <section class="py-20 sm:py-28 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="bg-rose-900 text-white rounded-3xl p-8 sm:p-12 lg:p-16 relative overflow-hidden shadow-xl">
          <div class="absolute -right-16 -top-16 w-64 h-64 bg-rose-800 rounded-full filter blur-3xl opacity-50"></div>
          
          <div class="relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <span class="text-rose-200 font-semibold text-sm uppercase tracking-wider bg-rose-800/80 px-3.5 py-1.5 rounded-full inline-block">
                Why Choose Us
              </span>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
                Experience the Difference at Deluxe Hair & Beauty
              </h2>
              <p class="text-rose-100 text-base sm:text-lg leading-relaxed">
                We believe in combining exceptional craftsmanship with a welcoming, positive attitude. Our clients consistently praise our attention to detail, friendly ambiance, and minimal pricing.
              </p>
              <div class="flex flex-wrap gap-4 pt-4">
                <UButton
                  :to="`tel:${business.phone}`"
                  color="white"
                  variant="solid"
                  size="lg"
                  class="rounded-xl font-semibold text-rose-900 hover:bg-rose-50"
                >
                  Call {{ business.phone }}
                </UButton>
                <UButton
                  :to="business.mapLink"
                  target="_blank"
                  color="rose"
                  variant="outline"
                  size="lg"
                  class="rounded-xl font-semibold border-rose-400 text-white hover:bg-rose-800"
                >
                  Get Directions
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-5 bg-rose-950/40 p-6 sm:p-8 rounded-2xl border border-rose-800/50 backdrop-blur">
              <h3 class="text-xl font-bold mb-4 text-white">Quick Summary</h3>
              <ul class="space-y-4 text-rose-100 text-sm">
                <li class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle" class="w-5 h-5 text-rose-300 flex-shrink-0" />
                  <span>Rated 4.9 stars with 76+ Google reviews</span>
                </li>
                <li class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle" class="w-5 h-5 text-rose-300 flex-shrink-0" />
                  <span>Open daily from 9:00 AM to 2:00 AM</span>
                </li>
                <li class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle" class="w-5 h-5 text-rose-300 flex-shrink-0" />
                  <span>Located centrally in F-10/3 Markaz, Islamabad</span>
                </li>
                <li class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle" class="w-5 h-5 text-rose-300 flex-shrink-0" />
                  <span>Friendly staff and minimal pricing</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Customer Reviews / Testimonials -->
    <section id="reviews" class="py-20 sm:py-28 bg-gray-50/50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
          <div class="inline-flex items-center gap-2 text-rose-700 font-semibold text-sm uppercase tracking-wider">
            <UIcon name="i-lucide-star" class="w-4 h-4" />
            <span>Testimonials</span>
          </div>
          <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
            What Our Clients Say
          </h2>
          <p class="text-gray-600 text-base sm:text-lg">
            Read authentic reviews from our valued customers on Google.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div 
            v-for="(review, index) in business.reviews" 
            :key="index"
            class="bg-white p-8 rounded-3xl shadow-sm border border-gray-100 flex flex-col justify-between"
          >
            <div class="space-y-4">
              <div class="flex items-center justify-between">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in review.rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                </div>
                <span class="text-xs text-gray-400 font-medium">{{ review.date }}</span>
              </div>
              <p class="text-gray-700 text-sm leading-relaxed italic">"{{ review.text }}"</p>
            </div>
            
            <div class="pt-6 mt-6 border-t border-gray-100 flex items-center gap-3">
              <img 
                :src="review.avatar" 
                :alt="review.name" 
                class="w-10 h-10 rounded-full object-cover border border-gray-200"
              />
              <div>
                <h4 class="font-bold text-sm text-gray-900">{{ review.name }}</h4>
                <span class="text-xs text-gray-500">Verified Google Reviewer</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Opening Hours & Location Section -->
    <section id="hours" class="py-20 sm:py-28 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16">
          <!-- Opening Hours -->
          <div class="lg:col-span-6 space-y-6">
            <div class="inline-flex items-center gap-2 text-rose-700 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-clock" class="w-4 h-4" />
              <span>Schedule</span>
            </div>
            
            <h2 class="text-3xl font-bold text-gray-900 tracking-tight">
              Opening Hours
            </h2>
            
            <p class="text-gray-600 text-base">
              We are open every day of the week to serve you with convenient extended hours.
            </p>

            <div class="bg-gray-50/80 rounded-3xl p-6 sm:p-8 border border-gray-100 space-y-4">
              <div 
                v-for="(time, day) in business.hours" 
                :key="day"
                class="flex items-center justify-between py-2.5 border-b border-gray-200/60 last:border-none text-sm font-medium"
              >
                <span class="text-gray-800 font-semibold">{{ day }}</span>
                <span class="text-rose-700 bg-rose-50 px-3 py-1 rounded-full text-xs font-semibold">{{ time }}</span>
              </div>
            </div>
          </div>

          <!-- Location & Visit Us -->
          <div id="contact" class="lg:col-span-6 space-y-6">
            <div class="inline-flex items-center gap-2 text-rose-700 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-map-pin" class="w-4 h-4" />
              <span>Visit Us</span>
            </div>
            
            <h2 class="text-3xl font-bold text-gray-900 tracking-tight">
              Location & Contact
            </h2>
            
            <p class="text-gray-600 text-base">
              Drop by our salon in F-10 Markaz or give us a call to book your appointment today.
            </p>

            <div class="bg-gray-50/80 rounded-3xl p-6 sm:p-8 border border-gray-100 space-y-6">
              <div class="flex items-start gap-4">
                <div class="w-10 h-10 rounded-xl bg-rose-50 text-rose-700 flex items-center justify-center flex-shrink-0">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-900 text-sm mb-1">Address</h4>
                  <p class="text-gray-600 text-sm leading-relaxed">{{ business.address }}</p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="w-10 h-10 rounded-xl bg-rose-50 text-rose-700 flex items-center justify-center flex-shrink-0">
                  <UIcon name="i-lucide-phone" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="font-bold text-gray-900 text-sm mb-1">Phone</h4>
                  <a :href="`tel:${business.phone}`" class="text-rose-700 font-semibold text-sm hover:underline">
                    {{ business.phone }}
                  </a>
                </div>
              </div>

              <div class="pt-4 flex flex-col sm:flex-row gap-4">
                <UButton
                  :to="`tel:${business.phone}`"
                  icon="i-lucide-phone-call"
                  color="rose"
                  size="lg"
                  block
                  class="rounded-xl font-semibold shadow-sm"
                >
                  Call Now
                </UButton>
                <UButton
                  :to="business.mapLink"
                  target="_blank"
                  icon="i-lucide-map-pin"
                  color="gray"
                  variant="outline"
                  size="lg"
                  block
                  class="rounded-xl font-semibold"
                >
                  Get Directions
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white pt-16 pb-12 border-t border-gray-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-xl bg-rose-700 text-white flex items-center justify-center font-bold text-lg">
                D
              </div>
              <span class="font-bold text-xl tracking-tight text-white">Deluxe Salon</span>
            </div>
            <p class="text-gray-400 text-sm leading-relaxed">
              Top-rated hair styling and beauty salon located in F-10/3 Markaz, Islamabad. Open daily for all your grooming needs.
            </p>
          </div>

          <div>
            <h4 class="font-bold text-sm text-white uppercase tracking-wider mb-4">Quick Links</h4>
            <ul class="space-y-2.5 text-sm text-gray-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-sm text-white uppercase tracking-wider mb-4">Services</h4>
            <ul class="space-y-2.5 text-sm text-gray-400">
              <li>Hair Cuts & Styling</li>
              <li>Beard Grooming</li>
              <li>Relaxing Massages</li>
              <li>Facial Treatments</li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-sm text-white uppercase tracking-wider mb-4">Contact Info</h4>
            <ul class="space-y-2.5 text-sm text-gray-400">
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="w-4 h-4 text-rose-500" />
                <a :href="`tel:${business.phone}`" class="hover:text-white">{{ business.phone }}</a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-rose-500 mt-1 flex-shrink-0" />
                <span>{{ business.address }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-gray-800 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} Deluxe Hair & Beauty Salon F10. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a :href="business.mapLink" target="_blank" class="hover:text-gray-400 transition-colors">Google Maps</a>
            <a :href="`tel:${business.phone}`" class="hover:text-gray-400 transition-colors">Phone: {{ business.phone }}</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>
