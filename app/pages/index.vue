<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const business = {
  title: "Islamabad event lights decoration&dj sound system",
  category: "Event planner",
  categories: [
    "Event planner",
    "Service establishment"
  ],
  phone: "+92 327 0381422",
  review_count: 5,
  review_rating: 5,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 5
  },
  latitude: 33.7757295,
  longitude: 72.381478,
  place_id: "ChIJ0zJ52oxlJIIRlNvZVkNR45Q",
  link: "https://www.google.com/maps/place/Islamabad+event+lights+decoration%26dj+sound+system/data=!4m7!3m6!1s0x8224658cda7932d3:0x94e3514356d9db94!8m2!3d33.7757295!4d72.381478!16s%2Fg%2F11vrfskml3!19sChIJ0zJ52oxlJIIRlNvZVkNR45Q?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLc3TeW1QlEgoJqGOXRcnjjWiYsOkUFAXiLcd6_oKsDzkBRbMhl2QH7GbrQY72IYpj3j7oo5zkB-iqQgjox9e3atsrcBcwicGOLHpxHdV-npP5tqH6X7GUVr9YaqFnHbW98hcDH56FqqW3wI=w408-h345-k-no",
  timezone: "Asia/Karachi",
  user_reviews: [
    {
      Name: "Mohsin Raza",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUOaqNVRzlB6yXKHwTExcdxroPAWQvsoMTck3t98BRJoZNOKVdt=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Well Experienced, impressive Works and fair price what you need all things you can get here",
      published_at: "2024-09-25T12:23:27.750686Z",
      text_original: "Well Experienced, impressive Works and fair price what you need all things you can get here"
    },
    {
      Name: "Bilal Tayyab",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXUYRySuJ7XgM13KlrkOyFklppgQQJxvSn3egF2jM-ne-ohUF9v=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Excellent lights decore unbelievable design ideas good service",
      published_at: "2025-11-30T18:42:43.712046Z",
      text_original: "Excellent lights decore unbelievable design ideas good service"
    },
    {
      Name: "Qasim jameel",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJCxMeNxNvUWyWOVsrC11a0wDKLHaBKlrGc9ltTT8-ILiN4oA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Very good service good sounds system really relaxing service",
      published_at: "2025-11-30T18:41:32.627919Z",
      text_original: "Very good service good sounds system really relaxing service"
    },
    {
      Name: "Rana Asif",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJOrduKsx5x9WNw7eWnFxZOf8-T7jrpLOCb5X_PSXnKw7IOWw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Excellent and well experienced team",
      published_at: "2026-01-21T05:18:09.524058Z",
      text_original: "Excellent and well experienced team"
    },
    {
      Name: "Malik Umar Farooq",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWAGYalDhQFsoYxHXFBlQYjV8hXRuRXJGRKhuh8Cck-l75q5Wc=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Very good service",
      published_at: "2026-12-02T03:09:39.08248Z",
      text_original: "Very good service"
    }
  ]
}

// Brand styling definitions (Warm Amber / Gold Theme for Event Lighting & Sound)
const brandStyle = {
  '--brand': '#b45309',       // amber-700 (4.6:1+ contrast on white)
  '--brand-dark': '#92400e',  // amber-800
  '--brand-soft': '#fffbe0',  // warm light amber background
  '--brand-ink': '#78350f'    // amber-900 text
}

// Derived SEO and Display Values
const pageTitle = `${business.title} | Event Planner in Islamabad`
const pageDescription = `Event lights decoration and DJ sound system setup in Islamabad. Rated 5.0 stars on Google by clients for impressive lighting decor, sound systems, and experienced service.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
})

// Unconditional mandatory OG Image declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    category: business.category,
    telephone: business.phone,
    geo: {
      type: 'GeoCoordinates',
      latitude: business.latitude,
      longitude: business.longitude
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

// State & Computed Properties
const mobileMenuOpen = ref(false)
const imageLoadFailed = ref(false)
const expandedReviews = ref<Record<number, boolean>>({})

const phoneClean = computed(() => {
  return business.phone.replace(/[^\d+]/g, '')
})

const telLink = computed(() => `tel:${phoneClean.value}`)

const directionsLink = computed(() => {
  if (business.latitude && business.longitude) {
    let url = `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
    if (business.place_id) {
      url += `&destination_place_id=${business.place_id}`
    }
    return url
  }
  return business.link
})

const mapEmbedSrc = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

const heroImageUrl = computed(() => {
  if (!business.thumbnail) return ''
  if (business.thumbnail.includes('googleusercontent.com')) {
    return business.thumbnail.replace(/=w\d+-h\d+-k-no/, '=w1000-k-no')
  }
  return business.thumbnail
})

function formatMonthYear(isoDate: string): string {
  if (!isoDate) return ''
  try {
    const d = new Date(isoDate)
    return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}

function getInitials(name: string): string {
  if (!name) return '?'
  const parts = name.trim().split(/\s+/)
  if (parts.length >= 2) {
    return `${parts[0][0]}${parts[1][0]}`.toUpperCase()
  }
  return name.slice(0, 2).toUpperCase()
}

function toggleReview(index: number) {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})
</script>

<template>
  <div :style="brandStyle" class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip to Content Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-slate-900 focus:font-medium focus:shadow-md focus:rounded-md focus:outline-2 focus:outline-(--brand)"
    >
      Skip to content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200/80">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <a href="#" class="text-base sm:text-lg font-bold text-slate-900 truncate max-w-[240px] sm:max-w-md focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand) rounded-xs">
          {{ business.title }}
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-6 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors motion-reduce:transition-none focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand) rounded-xs">
            About
          </a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors motion-reduce:transition-none focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand) rounded-xs">
            Services
          </a>
          <a href="#why-us" class="hover:text-(--brand-ink) transition-colors motion-reduce:transition-none focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand) rounded-xs">
            Why Choose Us
          </a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors motion-reduce:transition-none focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand) rounded-xs">
            Reviews
          </a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors motion-reduce:transition-none focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand) rounded-xs">
            Location
          </a>
        </nav>

        <!-- Desktop Header Primary CTA -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            :href="telLink"
            class="inline-flex items-center gap-2 px-4 py-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-xs transition-colors motion-reduce:transition-none focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call Now</span>
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-slate-700 hover:bg-slate-100 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-nav"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-nav"
        v-show="mobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3"
      >
        <nav class="flex flex-col space-y-3 text-base font-medium text-slate-700">
          <a
            href="#about"
            class="px-3 py-2 rounded-md hover:bg-slate-50 hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            About
          </a>
          <a
            href="#services"
            class="px-3 py-2 rounded-md hover:bg-slate-50 hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            Services
          </a>
          <a
            href="#why-us"
            class="px-3 py-2 rounded-md hover:bg-slate-50 hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            Why Choose Us
          </a>
          <a
            href="#reviews"
            class="px-3 py-2 rounded-md hover:bg-slate-50 hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            Reviews
          </a>
          <a
            href="#location"
            class="px-3 py-2 rounded-md hover:bg-slate-50 hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            Location
          </a>
        </nav>

        <div class="pt-2 flex flex-col gap-2">
          <a
            :href="telLink"
            class="w-full inline-flex justify-center items-center gap-2 px-4 py-2.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
          <a
            :href="directionsLink"
            target="_blank"
            rel="noopener noreferrer"
            class="w-full inline-flex justify-center items-center gap-2 px-4 py-2.5 text-base font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-lg"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
            <span>Get Directions</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative py-12 sm:py-16 md:py-20 bg-white border-b border-slate-200/60 overflow-hidden">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-12 items-center">
            
            <!-- Hero Content -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs sm:text-sm font-semibold tracking-wide">
                <UIcon name="i-lucide-sparkles" class="size-4" aria-hidden="true" />
                <span>{{ business.category }} &bull; Islamabad</span>
              </div>

              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight">
                {{ business.title }}
              </h1>

              <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty max-w-2xl">
                Professional event lighting decoration ideas and high-quality DJ sound system setups in Islamabad. Exceptional, experienced service tailored for weddings, celebrations, and special occasions.
              </p>

              <!-- Star Rating Bar -->
              <div class="flex flex-wrap items-center gap-3 pt-1">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                </div>
                <span class="text-sm font-bold text-slate-900">5.0</span>
                <span class="text-slate-400">&bull;</span>
                <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) underline decoration-slate-300 underline-offset-4">
                  Based on 5 Google reviews
                </a>
              </div>

              <!-- Hero CTAs -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-3">
                <a
                  :href="telLink"
                  class="inline-flex justify-center items-center gap-2.5 px-6 py-3.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-md transition-colors motion-reduce:transition-none focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)"
                >
                  <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  <span>Call {{ business.phone }}</span>
                </a>

                <a
                  :href="directionsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex justify-center items-center gap-2.5 px-6 py-3.5 text-base font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-xl transition-colors motion-reduce:transition-none focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-slate-400"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-slate-500" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <!-- Hero Image Frame -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl bg-slate-100 p-2 shadow-xl ring-1 ring-slate-900/10">
                <div class="relative overflow-hidden rounded-xl aspect-4/3 bg-slate-200 flex items-center justify-center">
                  <img
                    v-if="heroImageUrl && !imageLoadFailed"
                    :src="heroImageUrl"
                    :alt="`${business.title} – ${business.category}`"
                    width="600"
                    height="450"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    class="w-full h-full object-cover"
                    @error="imageLoadFailed = true"
                  />
                  <!-- Fallback Placeholder Card -->
                  <div v-else class="flex flex-col items-center justify-center p-8 text-center bg-gradient-to-br from-amber-50 to-orange-100 w-full h-full">
                    <div class="p-4 rounded-full bg-white/80 shadow-xs mb-3">
                      <UIcon name="i-lucide-sparkles" class="size-8 text-(--brand-ink)" aria-hidden="true" />
                    </div>
                    <span class="text-sm font-semibold text-slate-800">Event Lights & Sound System</span>
                    <span class="text-xs text-slate-500 mt-1">Islamabad</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Strip Section -->
      <section class="py-6 bg-slate-900 text-white border-b border-slate-800">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-slate-800">
            <div class="pt-2 md:pt-0 flex flex-col items-center justify-center">
              <div class="flex items-center gap-1 text-amber-400 mb-1">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                <span class="text-xl font-bold text-white">5.0 / 5</span>
              </div>
              <span class="text-xs text-slate-400 font-medium">100% 5-Star Rating</span>
            </div>

            <div class="pt-4 md:pt-0 flex flex-col items-center justify-center">
              <span class="text-xl font-bold text-white mb-1">Event Lights</span>
              <span class="text-xs text-slate-400 font-medium">Decor & Lighting Ideas</span>
            </div>

            <div class="pt-4 md:pt-0 flex flex-col items-center justify-center">
              <span class="text-xl font-bold text-white mb-1">DJ Sound</span>
              <span class="text-xs text-slate-400 font-medium">High Quality Sound System</span>
            </div>

            <div class="pt-4 md:pt-0 flex flex-col items-center justify-center">
              <span class="text-xl font-bold text-white mb-1">Islamabad</span>
              <span class="text-xs text-slate-400 font-medium">Experienced Team Service</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 sm:py-20 bg-white scroll-mt-16">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
              About Our Business
            </h2>
            <h3 class="text-2xl sm:text-3xl font-bold text-slate-900">
              Experienced Event Lighting Decor & DJ Sound Services in Islamabad
            </h3>
            <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty">
              We specialize in creating memorable event atmospheres through customized lighting decorations, innovative design ideas, and crystal-clear DJ sound system setups. Our experienced team works closely with clients to deliver fair pricing, dependable service, and stress-free execution for all types of events.
            </p>
          </div>

          <!-- Feature Cards Grid -->
          <div class="mt-12 grid grid-cols-1 sm:grid-cols-3 gap-6">
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3">
              <div class="p-3 w-fit rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-lightbulb" class="size-6" aria-hidden="true" />
              </div>
              <h4 class="text-lg font-bold text-slate-900">Creative Lighting Decor</h4>
              <p class="text-sm text-slate-600 leading-relaxed">
                Unique, impressive lighting design ideas tailored to illuminate your celebration perfectly.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3">
              <div class="p-3 w-fit rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-speaker" class="size-6" aria-hidden="true" />
              </div>
              <h4 class="text-lg font-bold text-slate-900">DJ Sound Systems</h4>
              <p class="text-sm text-slate-600 leading-relaxed">
                Reliable, high-quality audio setups providing clean, relaxing sound for all venue sizes.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3">
              <div class="p-3 w-fit rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-users" class="size-6" aria-hidden="true" />
              </div>
              <h4 class="text-lg font-bold text-slate-900">Experienced Team</h4>
              <p class="text-sm text-slate-600 leading-relaxed">
                Well-experienced professionals delivering seamless service at fair, transparent rates.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-16 sm:py-20 bg-slate-50 border-t border-b border-slate-200/70 scroll-mt-16">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
              Our Offerings
            </h2>
            <h3 class="text-2xl sm:text-3xl font-bold text-slate-900">
              Complete Event Setup & Sound Services
            </h3>
            <p class="text-slate-600 text-sm sm:text-base">
              Providing end-to-end event lighting decorations and sound system solutions for private and public gatherings across Islamabad.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-4">
              <div class="flex items-center gap-3">
                <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                  <UIcon name="i-lucide-sparkles" class="size-6" aria-hidden="true" />
                </div>
                <h4 class="text-xl font-bold text-slate-900">Event Lights Decoration</h4>
              </div>
              <p class="text-slate-600 text-sm leading-relaxed">
                Full-scale event lighting design including festive string lights, ambient venue illumination, stage lighting, and custom decorative light design concepts suited for your occasion.
              </p>
              <ul class="space-y-2 text-sm text-slate-700">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand-ink) shrink-0" aria-hidden="true" />
                  <span>Custom theme & stage lighting design</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand-ink) shrink-0" aria-hidden="true" />
                  <span>Outdoor & indoor venue light setup</span>
                </li>
              </ul>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-4">
              <div class="flex items-center gap-3">
                <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                  <UIcon name="i-lucide-music" class="size-6" aria-hidden="true" />
                </div>
                <h4 class="text-xl font-bold text-slate-900">DJ & Sound System Setup</h4>
              </div>
              <p class="text-slate-600 text-sm leading-relaxed">
                Professional audio systems equipped for crisp speech, background music, and energetic dance celebrations, maintained by our experienced technical team.
              </p>
              <ul class="space-y-2 text-sm text-slate-700">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand-ink) shrink-0" aria-hidden="true" />
                  <span>High-powered speakers & clarity sound mix</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand-ink) shrink-0" aria-hidden="true" />
                  <span>On-site technical support during events</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us (Review-Attributed Evidence) -->
      <section id="why-us" class="py-16 sm:py-20 bg-white scroll-mt-16">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
              Why Choose Us
            </h2>
            <h3 class="text-2xl sm:text-3xl font-bold text-slate-900">
              Trusted by Local Clients in Islamabad
            </h3>
            <p class="text-slate-600 text-sm sm:text-base">
              Here is what clients highlight in their feedback about our event services.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Point 1 -->
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-4">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
              </div>
              <h4 class="text-lg font-bold text-slate-900">Fair Pricing & Full Setup</h4>
              <p class="text-slate-600 text-sm italic border-l-2 border-(--brand) pl-3">
                &ldquo;Well Experienced, impressive Works and fair price what you need all things you can get here&rdquo;
              </p>
              <span class="block text-xs text-slate-500 font-medium">&mdash; Review by Mohsin Raza</span>
            </div>

            <!-- Point 2 -->
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-4">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
              </div>
              <h4 class="text-lg font-bold text-slate-900">Unbelievable Design Ideas</h4>
              <p class="text-slate-600 text-sm italic border-l-2 border-(--brand) pl-3">
                &ldquo;Excellent lights decore unbelievable design ideas good service&rdquo;
              </p>
              <span class="block text-xs text-slate-500 font-medium">&mdash; Review by Bilal Tayyab</span>
            </div>

            <!-- Point 3 -->
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-4">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
              </div>
              <h4 class="text-lg font-bold text-slate-900">Relaxing & Quality Sound</h4>
              <p class="text-slate-600 text-sm italic border-l-2 border-(--brand) pl-3">
                &ldquo;Very good service good sounds system really relaxing service&rdquo;
              </p>
              <span class="block text-xs text-slate-500 font-medium">&mdash; Review by Qasim jameel</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-16 sm:py-20 bg-slate-50 border-t border-b border-slate-200/70 scroll-mt-16">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
              Selected Reviews
            </h2>
            <h3 class="text-2xl sm:text-3xl font-bold text-slate-900">
              Customer Experiences on Google
            </h3>
          </div>

          <!-- Rating Summary Box -->
          <div class="max-w-md mx-auto mb-12 bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs text-center space-y-3">
            <div class="text-4xl font-extrabold text-slate-900">5.0</div>
            <div class="flex justify-center items-center gap-1 text-amber-400">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
            </div>
            <p class="text-sm font-medium text-slate-600">
              5.0 average based on 5 verified customer reviews
            </p>

            <!-- Distribution Bar -->
            <div class="space-y-1.5 pt-2 text-xs text-slate-600">
              <div class="flex items-center gap-2">
                <span class="w-12 text-right">5 stars</span>
                <div class="grow bg-slate-100 h-2.5 rounded-full overflow-hidden">
                  <div class="bg-amber-400 h-full rounded-full" style="width: 100%"></div>
                </div>
                <span class="w-6 text-left font-semibold">5</span>
              </div>
            </div>
          </div>

          <!-- Review Cards Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(review, index) in business.user_reviews"
              :key="index"
              class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-slate-200 overflow-hidden shrink-0 flex items-center justify-center font-bold text-slate-600 text-sm">
                    <img
                      v-if="review.ProfilePicture"
                      :src="review.ProfilePicture"
                      :alt="review.Name"
                      width="40"
                      height="40"
                      loading="lazy"
                      decoding="async"
                      class="size-full object-cover"
                      @error="(e: Event) => (e.target as HTMLElement).style.display = 'none'"
                    />
                    <span>{{ getInitials(review.Name) }}</span>
                  </div>
                  <div class="min-w-0">
                    <h4 class="text-sm font-bold text-slate-900 truncate">{{ review.Name }}</h4>
                    <span class="text-xs text-slate-400 block">{{ formatMonthYear(review.published_at) }}</span>
                  </div>
                </div>

                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                </div>

                <p
                  class="text-sm text-slate-700 leading-relaxed whitespace-pre-line"
                  :class="{ 'line-clamp-4': !expandedReviews[index] && review.text_original.length > 180 }"
                >
                  {{ review.text_original }}
                </p>

                <button
                  v-if="review.text_original.length > 180"
                  type="button"
                  class="text-xs font-semibold text-(--brand-ink) hover:underline focus-visible:outline-2 focus-visible:outline-(--brand)"
                  @click="toggleReview(index)"
                >
                  {{ expandedReviews[index] ? 'Show less' : 'Read more' }}
                </button>
              </div>

              <div class="pt-4 mt-4 border-t border-slate-100 flex items-center gap-1.5 text-xs text-slate-400">
                <UIcon name="i-lucide-check-circle" class="size-3.5 text-emerald-500" aria-hidden="true" />
                <span>Posted on Google</span>
              </div>
            </div>
          </div>

          <div class="mt-10 text-center">
            <a
              :href="business.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-5 py-2.5 text-sm font-semibold text-slate-700 bg-white hover:bg-slate-100 border border-slate-300 rounded-xl shadow-xs transition-colors motion-reduce:transition-none focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-slate-400"
            >
              <span>Read all reviews on Google</span>
              <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
            </a>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-16 sm:py-20 bg-white scroll-mt-16">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="space-y-2">
                <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
                  Visit & Contact Us
                </h2>
                <h3 class="text-2xl sm:text-3xl font-bold text-slate-900">
                  Our Service Location
                </h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Serving events throughout Islamabad with light decoration and sound equipment services.
                </p>
              </div>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                  <div class="p-2.5 rounded-lg bg-white shadow-xs text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h4 class="text-sm font-bold text-slate-900">Service Area</h4>
                    <p class="text-sm text-slate-600 mt-0.5">Islamabad, Pakistan</p>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                  <div class="p-2.5 rounded-lg bg-white shadow-xs text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h4 class="text-sm font-bold text-slate-900">Phone</h4>
                    <a :href="telLink" class="text-sm font-medium text-(--brand-ink) hover:underline mt-0.5 block">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a
                  :href="directionsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex justify-center items-center gap-2 px-6 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors motion-reduce:transition-none focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Map -->
            <div class="lg:col-span-7">
              <div class="w-full h-80 sm:h-96 rounded-2xl overflow-hidden border border-slate-200 shadow-md bg-slate-100 relative">
                <iframe
                  :src="mapEmbedSrc"
                  width="100%"
                  height="100%"
                  style="border: 0;"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing ${business.title}`"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Contact Banner Section -->
      <section class="py-16 bg-(--brand-soft) border-t border-b border-amber-200/70">
        <div class="max-w-4xl mx-auto px-4 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900">
            Ready to Plan Your Event Lighting & Sound?
          </h2>
          <p class="text-slate-700 text-base max-w-xl mx-auto">
            Contact our experienced team today for inquiries, quotes, and lighting design consultations for your next event in Islamabad.
          </p>
          <div class="flex flex-col sm:flex-row justify-center items-center gap-4 pt-2">
            <a
              :href="telLink"
              class="w-full sm:w-auto inline-flex justify-center items-center gap-2.5 px-8 py-3.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-md transition-colors motion-reduce:transition-none focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)"
            >
              <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
              <span>Call {{ business.phone }}</span>
            </a>
            <a
              :href="directionsLink"
              target="_blank"
              rel="noopener noreferrer"
              class="w-full sm:w-auto inline-flex justify-center items-center gap-2.5 px-8 py-3.5 text-base font-semibold text-slate-800 bg-white hover:bg-slate-50 border border-slate-300 rounded-xl shadow-xs transition-colors motion-reduce:transition-none focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-slate-400"
            >
              <UIcon name="i-lucide-map-pin" class="size-5 text-slate-600" aria-hidden="true" />
              <span>Find Location</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 pb-8 border-b border-slate-800">
          
          <div class="space-y-3">
            <h3 class="text-white text-base font-bold">{{ business.title }}</h3>
            <p class="text-xs text-slate-400 leading-relaxed">
              Event lights decoration & DJ sound system service based in Islamabad. Rated 5.0 stars on Google.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-slate-300">Quick Links</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#why-us" class="hover:text-white transition-colors">Why Choose Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-slate-300">Contact</h4>
            <p class="text-xs text-slate-400">Islamabad, Pakistan</p>
            <p class="text-xs">
              <a :href="telLink" class="text-slate-300 hover:text-white font-medium">
                {{ business.phone }}
              </a>
            </p>
            <p class="text-xs pt-1">
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-amber-400 hover:underline">
                View on Google Maps &rarr;
              </a>
            </p>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Islamabad, Pakistan &bull; {{ business.category }}</p>
        </div>
      </div>
    </footer>
  </div>
</template>
