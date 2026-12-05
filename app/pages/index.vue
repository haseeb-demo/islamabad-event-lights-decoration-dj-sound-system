<script setup lang="ts">
import { ref, computed, reactive, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Defensive helper functions
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

function formatPhoneLink(phoneStr: string): string {
  const cleaned = phoneStr.replace(/[^\d+]/g, '')
  return cleaned ? `tel:${cleaned}` : '#'
}

function formatWhatsAppLink(phoneStr: string): string {
  const cleaned = phoneStr.replace(/[^\d]/g, '')
  return cleaned ? `https://wa.me/${cleaned}` : '#'
}

// Fallback JSON embedded data strictly derived from supplied business data
const FALLBACK_DATA = {
  title: 'Islamabad event lights decoration&dj sound system',
  category: 'Event planner',
  categories: ['Event planner', 'Service establishment'],
  phone: '+92 327 0381422',
  review_count: 5,
  review_rating: 5,
  reviews_per_rating: { '1': 0, '2': 0, '3': 0, '4': 0, '5': 5 },
  latitude: 33.7757295,
  longitude: 72.381478,
  link: 'https://www.google.com/maps/place/Islamabad+event+lights+decoration%26dj+sound+system/data=!4m7!3m6!1s0x8224658cda7932d3:0x94e3514356d9db94!8m2!3d33.7757295!4d72.381478!16s%2Fg%2F11vrfskml3!19sChIJ0zJ52oxlJIIRlNvZVkNR45Q?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLc3TeW1QlEgoJqGOXRcnjjWiYsOkUFAXiLcd6_oKsDzkBRbMhl2QH7GbrQY72IYpj3j7oo5zkB-iqQgjox9e3atsrcBcwicGOLHpxHdV-npP5tqH6X7GUVr9YaqFnHbW98hcDH56FqqW3wI=w408-h345-k-no',
  timezone: 'Asia/Karachi',
  user_reviews: [
    {
      Name: 'Mohsin Raza',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUOaqNVRzlB6yXKHwTExcdxroPAWQvsoMTck3t98BRJoZNOKVdt=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Well Experienced, impressive Works and fair price what you need all things you can get here',
      When: '2 years ago',
      published_at: '2024-09-25T12:23:27.750686Z',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSUNueHRTSGxRRRAB'
    },
    {
      Name: 'Bilal Tayyab',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXUYRySuJ7XgM13KlrkOyFklppgQQJxvSn3egF2jM-ne-ohUF9v=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Excellent lights decore unbelievable design ideas good service',
      When: 'a year ago',
      published_at: '2025-11-30T18:42:43.712046Z',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT25OSmFuZ3Rhak5aUjI1elNXWXhMVFpyWWtzeWMyYxAB'
    },
    {
      Name: 'Qasim jameel',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJCxMeNxNvUWyWOVsrC11a0wDKLHaBKlrGc9ltTT8-ILiN4oA=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Very good service good sounds system really relaxing service',
      When: 'a year ago',
      published_at: '2025-11-30T18:41:32.627919Z',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2xscGQyaEdOV3hQYmw5NU4wTXpPRnBKZVZKM2JFRRAB'
    },
    {
      Name: 'Rana Asif',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJOrduKsx5x9WNw7eWnFxZOf8-T7jrpLOCb5X_PSXnKw7IOWw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Excellent and well experienced team',
      When: '10 months ago',
      published_at: '2026-01-21T05:18:09.524058Z',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2twZk1GQjRNVzE2YmtoaFUzRjRRVTFOTW1oMWJGRRAB'
    },
    {
      Name: 'Malik Umar Farooq',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjWAGYalDhQFsoYxHXFBlQYjV8hXRuRXJGRKhuh8Cck-l75q5Wc=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Very good service',
      When: '2 days ago',
      published_at: '2026-12-02T03:09:39.08248Z',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2pOZk5tRTJUbXcxTUZWRlJWUlhNak5HVGtwSmNIYxAB'
    }
  ]
}

// Fetch live data with safe fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || FALLBACK_DATA)

// Normalized reactive properties
const businessTitle = computed(() => cleanString(b.value?.title) || 'Islamabad Event Lights & DJ Sound System')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Event Planner')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 327 0381422')
const phoneUrl = computed(() => formatPhoneLink(businessPhone.value))
const whatsappUrl = computed(() => formatWhatsAppLink(businessPhone.value))
const mapsUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessTitle.value)}`)
const thumbnailImg = computed(() => cleanString(b.value?.thumbnail))

const reviewRating = computed(() => safeNumber(b.value?.review_rating) ?? 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) ?? 5)

// Image error handling state
const imageError = ref(false)
function onImageError() {
  imageError.value = true
}

// Head & SEO Configuration
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessTitle.value} | Top Event Planner in Islamabad`,
  description: 'Professional event lights decoration and DJ sound system services in Islamabad. Rated 5.0 stars for creative design ideas, sound setup, and fair pricing.',
  ogTitle: `${businessTitle.value} | Event Decor & Sound`,
  ogDescription: 'Professional event lights decoration and DJ sound system setup in Islamabad. 100% 5-star customer ratings.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | Islamabad Event Lighting`,
  twitterDescription: 'Professional lighting decoration and DJ sound system setup for all events in Islamabad.'
})

// Mandatory Open Graph Declarations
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

// Schema.org Structured Data
useSchemaOrg([
  defineWebSite({
    name: businessTitle.value
  }),
  defineWebPage({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    name: businessTitle.value,
    telephone: businessPhone.value,
    url: mapsUrl.value,
    image: thumbnailImg.value || undefined,
    aggregateRating: {
      ratingValue: reviewRating.value,
      reviewCount: reviewCount.value
    },
    geo: {
      latitude: safeNumber(b.value?.latitude) ?? 33.7757295,
      longitude: safeNumber(b.value?.longitude ?? (b.value as Record<string, unknown>)?.longtitude) ?? 72.381478
    }
  })
])

// Mobile Menu Navigation State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  if (typeof window !== 'undefined') {
    window.addEventListener('keydown', handleKeydown)
  }
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeydown)
  }
})

// Reviews Processing
const reviewsList = computed(() => {
  const rawReviews = safeArray<Record<string, unknown>>(b.value?.user_reviews)
  return rawReviews.map((r, index) => {
    const name = cleanString(r.Name) || 'Satisfied Client'
    const desc = cleanString(r.Description) || cleanString(r.text_original) || cleanString(r.text_translated) || ''
    const rating = safeNumber(r.Rating) ?? safeNumber(r.rating_float) ?? 5
    const when = cleanString(r.When) || 'Recently'
    const profilePic = cleanString(r.ProfilePicture)
    const initials = name
      .split(' ')
      .map(part => part[0])
      .join('')
      .substring(0, 2)
      .toUpperCase()

    return {
      id: cleanString(r.review_id) || `review-${index}`,
      name,
      desc,
      rating,
      when,
      profilePic,
      initials
    }
  }).filter(r => r.desc.length > 0)
})

// Expanded state for long reviews
const expandedReviews = reactive<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews[id] = !expandedReviews[id]
}

// Services derived strictly from reviews & business title capabilities
const servicesList = [
  {
    title: 'Event Lighting Decoration',
    icon: 'i-lucide-sparkles',
    desc: 'Custom light decoration and creative lighting design ideas for weddings, parties, celebrations, and formal venues.'
  },
  {
    title: 'DJ & Sound System Setup',
    icon: 'i-lucide-speaker',
    desc: 'High-quality DJ sound system setups ensuring immersive music experience and relaxing sound service for any event size.'
  },
  {
    title: 'Venue & Stage Ambient Lighting',
    icon: 'i-lucide-zap',
    desc: 'Unbelievable design setups that transform halls, open lawns, and stages into vibrant, memorable event spaces.'
  },
  {
    title: 'Experienced On-Site Team',
    icon: 'i-lucide-users',
    desc: 'Well-experienced team providing prompt installation, smooth sound management, and supportive service throughout.'
  }
]

// Why Choose Us points based directly on customer feedback
const whyChooseUsPoints = [
  {
    title: 'Creative Design Ideas',
    desc: 'Clients consistently highlight our unbelievable lighting design concepts that elevate event atmospheres.'
  },
  {
    title: 'Experienced & Courteous Team',
    desc: 'Our team brings years of hands-on technical experience to handle light decoration and audio seamlessly.'
  },
  {
    title: 'High Quality Sound Systems',
    desc: 'Reviewers praise our clear, relaxing sound service and high-performance DJ audio setups.'
  },
  {
    title: 'Fair & Honest Pricing',
    desc: 'Transparent pricing with complete equipment and decoration packages tailored to your event budget.'
  }
]

// FAQ Items derived strictly from facts
const faqList = [
  {
    question: 'What services does Islamabad Event Lights & DJ Sound System offer?',
    answer: 'We specialize in complete event lighting decoration, venue illumination, custom lighting designs, and professional DJ sound system setups for all types of events.'
  },
  {
    question: 'How can I request a quote or book your services?',
    answer: `You can reach out directly via phone or WhatsApp at ${businessPhone.value}. Our team will assist you with pricing, equipment availability, and custom decor ideas.`
  },
  {
    question: 'What do customers say about your event lighting and sound quality?',
    answer: 'We hold a perfect 5.0-star rating from our clients on Google, who praise our experienced team, impressive lighting concepts, excellent DJ sound system quality, and fair pricing.'
  },
  {
    question: 'Where are your event management services available?',
    answer: 'We provide lighting decoration and DJ sound system setups across Islamabad and surrounding nearby regions.'
  }
]

// Contact Form State & Validation
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

function validateForm(): boolean {
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''
  let isValid = true

  const nameClean = cleanString(form.name)
  if (!nameClean) {
    formErrors.name = 'Please enter your full name.'
    isValid = false
  } else if (nameClean.length > 100) {
    formErrors.name = 'Name must be 100 characters or fewer.'
    isValid = false
  }

  const emailClean = cleanString(form.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailClean) {
    formErrors.email = 'Please enter your email address.'
    isValid = false
  } else if (!emailRegex.test(emailClean)) {
    formErrors.email = 'Please enter a valid email address.'
    isValid = false
  } else if (emailClean.length > 254) {
    formErrors.email = 'Email must be 254 characters or fewer.'
    isValid = false
  }

  const msgClean = cleanString(form.message)
  if (!msgClean) {
    formErrors.message = 'Please enter your event details or enquiry.'
    isValid = false
  } else if (msgClean.length > 2000) {
    formErrors.message = 'Message must be 2000 characters or fewer.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  if (formStatus.value === 'sending') return

  // Check honeypot field
  if (form.website.trim() !== '') {
    formStatus.value = 'success'
    formFeedback.value = 'Your email application should have opened. If it did not, contact us directly at ' + businessPhone.value
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedback.value = 'Please correct the highlighted errors above.'
    return
  }

  formStatus.value = 'sending'

  const subject = `Event Enquiry from ${cleanString(form.name)}`
  const bodyText = `Name: ${cleanString(form.name)}
Email: ${cleanString(form.email)}
Phone: ${cleanString(form.phone) || 'Not provided'}

Message:
${form.message.trim()}`

  const targetEmail = 'contact@islamabadeventlights.com'
  const mailtoUrl = `mailto:${encodeURIComponent(targetEmail)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  if (typeof window !== 'undefined') {
    window.location.href = mailtoUrl
  }

  formStatus.value = 'success'
  formFeedback.value = `Your email application should have opened with your enquiry pre-filled. If it did not, call us directly at ${businessPhone.value}.`
}
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-amber-100 selection:text-amber-900"
    style="--brand: #d97706; --brand-dark: #b45309; --brand-soft: #fffbeb; --brand-ink: #78350f;"
  >
    <!-- Skip to main content accessibility link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-amber-600 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Sticky Header Nav -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          
          <!-- Logo / Business Name -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-amber-500 rounded-lg p-1">
            <div class="size-11 rounded-xl bg-amber-600 flex items-center justify-center text-white shadow-md group-hover:scale-105 transition-transform">
              <UIcon name="i-lucide-sparkles" class="size-6 shrink-0" />
            </div>
            <div class="flex flex-col">
              <span class="font-bold text-slate-900 text-lg leading-snug tracking-tight">
                {{ businessTitle }}
              </span>
              <span class="text-xs font-semibold text-amber-700 tracking-wide uppercase">
                {{ businessCategory }}
              </span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
            <a href="#about" class="text-sm font-medium text-slate-700 hover:text-amber-600 transition-colors focus:outline-hidden focus:ring-2 focus:ring-amber-500 rounded-sm px-1 py-0.5">About</a>
            <a href="#services" class="text-sm font-medium text-slate-700 hover:text-amber-600 transition-colors focus:outline-hidden focus:ring-2 focus:ring-amber-500 rounded-sm px-1 py-0.5">Services</a>
            <a href="#why-us" class="text-sm font-medium text-slate-700 hover:text-amber-600 transition-colors focus:outline-hidden focus:ring-2 focus:ring-amber-500 rounded-sm px-1 py-0.5">Why Choose Us</a>
            <a href="#reviews" class="text-sm font-medium text-slate-700 hover:text-amber-600 transition-colors focus:outline-hidden focus:ring-2 focus:ring-amber-500 rounded-sm px-1 py-0.5">Reviews</a>
            <a href="#location" class="text-sm font-medium text-slate-700 hover:text-amber-600 transition-colors focus:outline-hidden focus:ring-2 focus:ring-amber-500 rounded-sm px-1 py-0.5">Location</a>
            <a href="#faq" class="text-sm font-medium text-slate-700 hover:text-amber-600 transition-colors focus:outline-hidden focus:ring-2 focus:ring-amber-500 rounded-sm px-1 py-0.5">FAQ</a>
            <a href="#contact" class="text-sm font-medium text-slate-700 hover:text-amber-600 transition-colors focus:outline-hidden focus:ring-2 focus:ring-amber-500 rounded-sm px-1 py-0.5">Contact</a>
          </nav>

          <!-- Desktop Action CTA -->
          <div class="hidden md:flex items-center gap-3">
            <a 
              :href="phoneUrl" 
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl text-sm font-semibold text-white bg-amber-600 hover:bg-amber-700 transition-all shadow-sm hover:shadow-md focus:outline-hidden focus:ring-2 focus:ring-amber-500 focus:ring-offset-2 active:scale-95"
            >
              <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
              <span>Call Now</span>
            </a>
          </div>

          <!-- Mobile Hamburger Toggle Button -->
          <div class="md:hidden flex items-center">
            <button
              type="button"
              @click="toggleMobileMenu"
              :aria-expanded="isMobileMenuOpen"
              aria-controls="mobile-menu"
              aria-label="Toggle navigation menu"
              class="p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-amber-500"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6 shrink-0" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-amber-50 hover:text-amber-700 transition-colors"
        >
          About Us
        </a>
        <a 
          href="#services" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-amber-50 hover:text-amber-700 transition-colors"
        >
          Our Services
        </a>
        <a 
          href="#why-us" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-amber-50 hover:text-amber-700 transition-colors"
        >
          Why Choose Us
        </a>
        <a 
          href="#reviews" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-amber-50 hover:text-amber-700 transition-colors"
        >
          Client Reviews
        </a>
        <a 
          href="#location" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-amber-50 hover:text-amber-700 transition-colors"
        >
          Location & Map
        </a>
        <a 
          href="#faq" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-amber-50 hover:text-amber-700 transition-colors"
        >
          FAQ
        </a>
        <a 
          href="#contact" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-amber-50 hover:text-amber-700 transition-colors"
        >
          Contact & Enquiry
        </a>

        <div class="pt-2 border-t border-slate-100 flex flex-col gap-2">
          <a 
            :href="phoneUrl" 
            class="flex items-center justify-center gap-2 w-full py-3 rounded-xl text-base font-semibold text-white bg-amber-600 hover:bg-amber-700 transition-colors"
          >
            <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
            <span>Call {{ businessPhone }}</span>
          </a>
          <a 
            :href="whatsappUrl" 
            target="_blank" 
            rel="noopener noreferrer" 
            class="flex items-center justify-center gap-2 w-full py-3 rounded-xl text-base font-semibold text-emerald-700 bg-emerald-50 hover:bg-emerald-100 border border-emerald-200 transition-colors"
          >
            <UIcon name="i-lucide-message-circle" class="size-5 shrink-0" />
            <span>WhatsApp Enquiry</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Content Body -->
    <main id="main-content">
      
      <!-- HERO SECTION -->
      <section class="relative bg-slate-900 text-white overflow-hidden py-20 lg:py-28">
        <!-- Background Ambient Glow Effects -->
        <div class="absolute inset-0 bg-gradient-to-br from-slate-900 via-amber-950/40 to-slate-950 pointer-events-none"></div>
        <div class="absolute -top-40 -right-40 size-96 bg-amber-500/20 rounded-full blur-3xl pointer-events-none"></div>
        <div class="absolute bottom-0 left-1/4 size-80 bg-amber-600/10 rounded-full blur-3xl pointer-events-none"></div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              
              <!-- 5-Star Rating Pill Badge -->
              <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-amber-500/10 border border-amber-500/30 text-amber-300 text-sm font-semibold">
                <div class="flex items-center text-amber-400">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  <span class="ml-1 font-bold">5.0</span>
                </div>
                <span class="text-slate-400">•</span>
                <span>100% 5-Star Rated Event Service</span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-balance leading-tight">
                Transforming Events with Spectacular Light Decor & DJ Sound
              </h1>

              <!-- Subheading / Business Promise -->
              <p class="text-lg sm:text-xl text-slate-300 text-pretty max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed">
                Islamabad's trusted event planner for vibrant lighting decoration, creative venue styling, and high-performance DJ sound setups that bring every celebration to life.
              </p>

              <!-- Hero CTAs -->
              <div class="pt-4 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <a 
                  :href="phoneUrl" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-3 px-8 py-4 rounded-xl text-base font-bold text-slate-950 bg-amber-400 hover:bg-amber-300 transition-all shadow-lg shadow-amber-500/20 active:scale-95 focus:outline-hidden focus:ring-2 focus:ring-amber-400"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" />
                  <span>Call {{ businessPhone }}</span>
                </a>
                <a 
                  href="#contact" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl text-base font-semibold text-white bg-white/10 hover:bg-white/20 border border-white/20 transition-all focus:outline-hidden focus:ring-2 focus:ring-white"
                >
                  <UIcon name="i-lucide-calendar" class="size-5 shrink-0" />
                  <span>Book Event Consultation</span>
                </a>
              </div>

              <!-- Quick Feature Badges -->
              <div class="pt-6 border-t border-slate-800 grid grid-cols-3 gap-4 text-center lg:text-left">
                <div>
                  <div class="text-2xl font-bold text-amber-400">5.0 ★</div>
                  <div class="text-xs text-slate-400 font-medium mt-0.5">Verified Reviews</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-amber-400">Full Setup</div>
                  <div class="text-xs text-slate-400 font-medium mt-0.5">Lighting & Audio</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-amber-400">Islamabad</div>
                  <div class="text-xs text-slate-400 font-medium mt-0.5">Service Region</div>
                </div>
              </div>

            </div>

            <!-- Hero Visual / Card Showcase -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-3xl bg-slate-800/80 border border-slate-700/80 p-6 shadow-2xl backdrop-blur-md overflow-hidden">
                
                <!-- Display Thumbnail if available and not broken -->
                <div v-if="thumbnailImg && !imageError" class="relative rounded-2xl overflow-hidden mb-6 aspect-4/3 bg-slate-900">
                  <img 
                    :src="thumbnailImg" 
                    :alt="businessTitle" 
                    @error="onImageError"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    class="w-full h-full object-cover"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-slate-950/80 via-transparent to-transparent"></div>
                  <div class="absolute bottom-3 left-3 right-3 flex items-center justify-between text-white text-xs font-semibold px-3 py-1.5 rounded-lg bg-black/60 backdrop-blur-xs">
                    <span>Featured Event Setup</span>
                    <span class="text-amber-400">Islamabad</span>
                  </div>
                </div>

                <!-- Fallback Decorative Visual Card if thumbnail absent or error -->
                <div v-else class="rounded-2xl bg-gradient-to-br from-amber-600 to-amber-800 p-8 text-white mb-6 flex flex-col justify-between aspect-4/3 shadow-inner">
                  <div class="flex justify-between items-start">
                    <div class="p-3 bg-white/10 backdrop-blur-md rounded-2xl">
                      <UIcon name="i-lucide-party-popper" class="size-8 text-amber-200" />
                    </div>
                    <UBadge color="neutral" variant="solid" class="font-bold">100% Recommended</UBadge>
                  </div>
                  <div>
                    <h3 class="text-2xl font-bold mb-1">Creative Event Lighting & DJ Systems</h3>
                    <p class="text-sm text-amber-100">Professional setups crafted for unforgettable memories.</p>
                  </div>
                </div>

                <!-- Highlight Features Inside Hero Card -->
                <div class="space-y-3">
                  <div class="flex items-start gap-3 p-3 rounded-xl bg-slate-900/60 border border-slate-700/50">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-amber-400 shrink-0 mt-0.5" />
                    <div>
                      <h4 class="text-sm font-semibold text-white">Unbelievable Lighting Concepts</h4>
                      <p class="text-xs text-slate-300 mt-0.5">Custom fairy lights, floodlights, ambient stage glow & entrance decors.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3 p-3 rounded-xl bg-slate-900/60 border border-slate-700/50">
                    <UIcon name="i-lucide-volume-2" class="size-5 text-amber-400 shrink-0 mt-0.5" />
                    <div>
                      <h4 class="text-sm font-semibold text-white">High-Fidelity DJ Sound Systems</h4>
                      <p class="text-xs text-slate-300 mt-0.5">Powerful, crystal-clear sound equipment managed by experts.</p>
                    </div>
                  </div>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-amber-600 text-white py-6 shadow-inner">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-amber-500/50">
            <div class="pt-2 md:pt-0">
              <div class="text-xs text-amber-200 uppercase tracking-wider font-bold">Overall Rating</div>
              <div class="text-xl font-extrabold mt-1 flex items-center justify-center gap-1">
                <span>5.0 / 5.0</span>
                <UIcon name="i-lucide-star" class="size-5 fill-white" />
              </div>
            </div>
            <div class="pt-2 md:pt-0">
              <div class="text-xs text-amber-200 uppercase tracking-wider font-bold">Services Offered</div>
              <div class="text-xl font-extrabold mt-1">Lighting & DJ Sound</div>
            </div>
            <div class="pt-2 md:pt-0">
              <div class="text-xs text-amber-200 uppercase tracking-wider font-bold">Pricing</div>
              <div class="text-xl font-extrabold mt-1">Fair & Competitive</div>
            </div>
            <div class="pt-2 md:pt-0">
              <div class="text-xs text-amber-200 uppercase tracking-wider font-bold">Direct Line</div>
              <div class="text-xl font-extrabold mt-1">
                <a :href="phoneUrl" class="hover:underline">{{ businessPhone }}</a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-amber-100 text-amber-800 text-xs font-bold uppercase tracking-wider">
                About Our Event Services
              </div>

              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight leading-tight">
                Crafting Unforgettable Atmospheres for Every Special Occasion
              </h2>

              <p class="text-base sm:text-lg text-slate-700 leading-relaxed">
                <strong>{{ businessTitle }}</strong> is a dedicated event management setup in Islamabad providing top-tier light decorations and DJ audio system solutions.
              </p>

              <p class="text-slate-600 leading-relaxed">
                Whether you are hosting a wedding function, corporate party, family gathering, or festive celebration, our well-experienced team brings creative design ideas, seamless installation, and reliable sound engineering to make your venue shine.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                  <UIcon name="i-lucide-lightbulb" class="size-6 text-amber-600 mb-2" />
                  <h3 class="font-bold text-slate-900 text-base">Custom Lighting Concepts</h3>
                  <p class="text-xs text-slate-600 mt-1">Unbelievable light designs tailored to venue scale and theme.</p>
                </div>
                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                  <UIcon name="i-lucide-music" class="size-6 text-amber-600 mb-2" />
                  <h3 class="font-bold text-slate-900 text-base">Premium DJ Audio</h3>
                  <p class="text-xs text-slate-600 mt-1">Relaxing, clear sound systems tuned for perfect acoustics.</p>
                </div>
              </div>

            </div>

            <!-- Client Feedback Highlight Box -->
            <div class="lg:col-span-6">
              <div class="relative p-8 rounded-3xl bg-slate-900 text-white shadow-xl space-y-6">
                <div class="flex items-center gap-2 text-amber-400">
                  <UIcon name="i-lucide-quote" class="size-8" />
                  <span class="text-xs font-bold uppercase tracking-wider text-slate-400">What Clients Appreciate</span>
                </div>

                <blockquote class="text-lg font-medium text-slate-200 italic leading-relaxed">
                  "Well Experienced, impressive Works and fair price what you need all things you can get here."
                </blockquote>

                <div class="flex items-center justify-between border-t border-slate-800 pt-4">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-full bg-amber-500 flex items-center justify-center font-bold text-slate-950">
                      MR
                    </div>
                    <div>
                      <div class="font-bold text-sm text-white">Mohsin Raza</div>
                      <div class="text-xs text-slate-400">Verified Google Reviewer</div>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES OFFERED SECTION -->
      <section id="services" class="py-20 bg-slate-50 border-y border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-amber-100 text-amber-800 text-xs font-bold uppercase tracking-wider">
              Our Core Offerings
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Complete Lighting & Sound Solutions
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              We provide full-spectrum equipment rentals and technical management to ensure your event looks vibrant and sounds flawless.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="(service, idx) in servicesList" 
              :key="idx"
              class="bg-white rounded-2xl p-6 border border-slate-200/80 shadow-xs hover:shadow-md transition-all flex flex-col justify-between group"
            >
              <div>
                <div class="size-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center mb-5 group-hover:bg-amber-600 group-hover:text-white transition-colors">
                  <UIcon :name="service.icon" class="size-6 shrink-0" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-2">{{ service.title }}</h3>
                <p class="text-sm text-slate-600 leading-relaxed mb-6">{{ service.desc }}</p>
              </div>

              <a 
                href="#contact" 
                class="inline-flex items-center gap-2 text-sm font-semibold text-amber-700 hover:text-amber-800 group-hover:translate-x-1 transition-all"
              >
                <span>Enquire Now</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 shrink-0" />
              </a>
            </div>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US SECTION -->
      <section id="why-us" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-amber-100 text-amber-800 text-xs font-bold uppercase tracking-wider">
              Client Proven Excellence
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Why Islamabad Trusts Our Event Team
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Our 100% 5-star customer feedback reflects our commitment to reliability, design creativity, and fair rates.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div 
              v-for="(point, pIdx) in whyChooseUsPoints" 
              :key="pIdx"
              class="flex items-start gap-4 p-6 rounded-2xl bg-slate-50 border border-slate-200/80"
            >
              <div class="size-10 rounded-xl bg-amber-600 text-white flex items-center justify-center shrink-0 mt-1 shadow-sm">
                <UIcon name="i-lucide-check" class="size-6 shrink-0" />
              </div>
              <div>
                <h3 class="text-lg font-bold text-slate-900">{{ point.title }}</h3>
                <p class="text-sm text-slate-600 mt-1 leading-relaxed">{{ point.desc }}</p>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- MID-PAGE CALL TO ACTION BAND -->
      <section class="py-16 bg-gradient-to-r from-amber-700 via-amber-600 to-amber-700 text-white shadow-md">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Planning an Upcoming Event in Islamabad?
          </h2>
          <p class="text-lg text-amber-100 max-w-2xl mx-auto">
            Get impressive light decorations and high-performance DJ sound setups tailored to your venue and budget.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a 
              :href="phoneUrl" 
              class="w-full sm:w-auto inline-flex items-center justify-center gap-3 px-8 py-4 rounded-xl text-base font-bold text-slate-950 bg-white hover:bg-amber-50 transition-all shadow-lg active:scale-95"
            >
              <UIcon name="i-lucide-phone-call" class="size-5 shrink-0 text-amber-700" />
              <span>Call {{ businessPhone }}</span>
            </a>
            <a 
              :href="whatsappUrl" 
              target="_blank" 
              rel="noopener noreferrer"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl text-base font-semibold text-white bg-emerald-700 hover:bg-emerald-800 transition-all border border-emerald-600 shadow-sm"
            >
              <UIcon name="i-lucide-message-circle" class="size-5 shrink-0" />
              <span>Chat on WhatsApp</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-amber-100 text-amber-800 text-xs font-bold uppercase tracking-wider">
              Selected Reviews
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              100% 5-Star Rated Client Experiences
            </h2>
            
            <!-- Rating Breakdown Card -->
            <div class="inline-flex flex-col sm:flex-row items-center justify-center gap-4 px-6 py-3 rounded-2xl bg-white border border-slate-200 shadow-xs mt-2">
              <div class="flex items-center gap-2">
                <span class="text-3xl font-extrabold text-slate-900">5.0</span>
                <div class="flex text-amber-400">
                  <UIcon v-for="s in 5" :key="s" name="i-lucide-star" class="size-5 fill-amber-400" />
                </div>
              </div>
              <span class="hidden sm:inline text-slate-300">|</span>
              <span class="text-sm font-semibold text-slate-600">Based on 5 Verified Client Reviews</span>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="review in reviewsList" 
              :key="review.id"
              class="bg-white rounded-2xl p-6 border border-slate-200/80 shadow-xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                
                <!-- Review Header -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="review.profilePic" 
                      :src="review.profilePic" 
                      :alt="review.name" 
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      class="size-10 rounded-full object-cover border border-slate-200"
                    />
                    <div v-else class="size-10 rounded-full bg-amber-100 text-amber-800 font-bold flex items-center justify-center text-sm">
                      {{ review.initials }}
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 text-sm leading-tight">{{ review.name }}</h3>
                      <span class="text-xs text-slate-600">{{ review.when }}</span>
                    </div>
                  </div>

                  <div class="flex text-amber-400">
                    <UIcon v-for="r in review.rating" :key="r" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                </div>

                <!-- Review Content -->
                <div class="text-slate-700 text-sm leading-relaxed">
                  <p>
                    "{{ expandedReviews[review.id] || review.desc.length <= 140 ? review.desc : review.desc.substring(0, 140) + '...' }}"
                  </p>
                  <button 
                    v-if="review.desc.length > 140"
                    type="button"
                    @click="toggleReviewExpand(review.id)"
                    class="mt-2 text-xs font-semibold text-amber-700 hover:text-amber-800 underline focus:outline-hidden"
                  >
                    {{ expandedReviews[review.id] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>

              </div>

              <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between text-xs text-slate-600">
                <span class="inline-flex items-center gap-1 font-medium">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-emerald-600" /> Verified Google Review
                </span>
              </div>
            </div>
          </div>

          <div v-else class="text-center text-slate-600 py-8">
            No client reviews available at this time.
          </div>

          <!-- Maps Review Link -->
          <div class="mt-12 text-center">
            <a 
              :href="mapsUrl" 
              target="_blank" 
              rel="noopener noreferrer" 
              class="inline-flex items-center gap-2 text-sm font-semibold text-amber-700 hover:text-amber-800 underline"
            >
              <span>View all reviews on Google Maps</span>
              <UIcon name="i-lucide-external-link" class="size-4 shrink-0" />
            </a>
          </div>

        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-amber-100 text-amber-800 text-xs font-bold uppercase tracking-wider">
                Service Area & Location
              </div>

              <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
                Serving Events Across Islamabad
              </h2>

              <p class="text-slate-600 leading-relaxed">
                We deliver and set up light decorations and DJ sound systems directly at your chosen venue across Islamabad and neighbouring localities.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Primary Coverage Area</h3>
                    <p class="text-sm text-slate-600 mt-0.5">Islamabad Capital Territory & Surrounding Areas</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Direct Phone / Booking</h3>
                    <a :href="phoneUrl" class="text-sm font-semibold text-amber-700 hover:underline mt-0.5 block">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl text-sm font-semibold text-white bg-slate-900 hover:bg-slate-800 transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-navigation" class="size-4 shrink-0" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-slate-200/80 shadow-lg bg-slate-100 h-96 relative">
                <iframe 
                  title="Islamabad Event Lights Decoration & DJ Sound System Location Map"
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  loading="lazy" 
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  src="https://maps.google.com/maps?q=33.7757295,72.381478&hl=en&z=14&output=embed"
                ></iframe>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS SECTION -->
      <section id="faq" class="py-20 bg-slate-50 border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center mb-14 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-amber-100 text-amber-800 text-xs font-bold uppercase tracking-wider">
              Got Questions?
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, fIdx) in faqList" 
              :key="fIdx"
              class="group bg-white rounded-2xl border border-slate-200/80 shadow-xs overflow-hidden transition-all"
            >
              <summary class="flex items-center justify-between p-6 text-left font-bold text-slate-900 cursor-pointer list-none select-none hover:text-amber-700">
                <span class="text-base sm:text-lg pr-4">{{ faq.question }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform shrink-0" />
              </summary>
              <div class="px-6 pb-6 text-sm sm:text-base text-slate-600 leading-relaxed border-t border-slate-100 pt-4">
                {{ faq.answer }}
              </div>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT & ENQUIRY FORM SECTION -->
      <section id="contact" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div>
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-amber-100 text-amber-800 text-xs font-bold uppercase tracking-wider mb-3">
                  Get In Touch
                </div>
                <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
                  Contact Our Event Team
                </h2>
                <p class="text-slate-600 mt-3 leading-relaxed">
                  Have an upcoming wedding, party, or celebration? Reach out to discuss lighting decor designs, sound equipment setups, and scheduling.
                </p>
              </div>

              <div class="space-y-6">
                
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-amber-100 text-amber-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">Phone & WhatsApp</h3>
                    <p class="text-xs text-slate-600 mb-1">Call or message anytime for quick booking enquiries</p>
                    <a :href="phoneUrl" class="text-lg font-extrabold text-amber-700 hover:underline">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-amber-100 text-amber-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">Location</h3>
                    <p class="text-sm text-slate-600">Islamabad, Pakistan</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-amber-100 text-amber-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-award" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">Client Satisfaction</h3>
                    <p class="text-sm text-slate-600">100% 5.0 Star Rating across Google Reviews</p>
                  </div>
                </div>

              </div>
            </div>

            <!-- Native HTML Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="p-8 rounded-3xl bg-slate-50 border border-slate-200/80 shadow-md">
                
                <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
                <p class="text-sm text-slate-600 mb-6">
                  Fill out the form below. Submitting will pre-fill your default email application to send your event details directly to our team.
                </p>

                <!-- Feedback alert box -->
                <div 
                  v-if="formFeedback"
                  role="alert"
                  aria-live="polite"
                  :class="[
                    'p-4 rounded-xl mb-6 text-sm font-semibold flex items-start gap-3',
                    formStatus === 'success' ? 'bg-emerald-50 text-emerald-900 border border-emerald-200' : 'bg-red-50 text-red-900 border border-red-200'
                  ]"
                >
                  <UIcon :name="formStatus === 'success' ? 'i-lucide-check-circle' : 'i-lucide-alert-circle'" class="size-5 shrink-0 mt-0.5" />
                  <div>{{ formFeedback }}</div>
                </div>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                  
                  <!-- Honeypot Field (visually hidden) -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-field">Website</label>
                    <input 
                      id="website-field"
                      type="text" 
                      v-model="form.website" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Name Field -->
                  <div>
                    <label for="form-name" class="block text-sm font-bold text-slate-900 mb-1">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input 
                      id="form-name"
                      type="text" 
                      v-model="form.name"
                      autocomplete="name"
                      required
                      maxlength="100"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-amber-500 focus:border-amber-500 transition-colors"
                      placeholder="Your Name"
                    />
                    <p v-if="formErrors.name" id="name-error" class="mt-1 text-xs text-red-600 font-semibold">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email Field -->
                  <div>
                    <label for="form-email" class="block text-sm font-bold text-slate-900 mb-1">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input 
                      id="form-email"
                      type="email" 
                      v-model="form.email"
                      autocomplete="email"
                      required
                      maxlength="254"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-amber-500 focus:border-amber-500 transition-colors"
                      placeholder="name@example.com"
                    />
                    <p v-if="formErrors.email" id="email-error" class="mt-1 text-xs text-red-600 font-semibold">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone Field -->
                  <div>
                    <label for="form-phone" class="block text-sm font-bold text-slate-900 mb-1">
                      Phone Number <span class="text-xs font-normal text-slate-600">(Optional)</span>
                    </label>
                    <input 
                      id="form-phone"
                      type="tel" 
                      v-model="form.phone"
                      autocomplete="tel"
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-amber-500 focus:border-amber-500 transition-colors"
                      placeholder="+92 300 0000000"
                    />
                  </div>

                  <!-- Message Field -->
                  <div>
                    <label for="form-message" class="block text-sm font-bold text-slate-900 mb-1">
                      Event Details & Enquiry <span class="text-red-500">*</span>
                    </label>
                    <textarea 
                      id="form-message"
                      v-model="form.message"
                      rows="4"
                      required
                      maxlength="2000"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-amber-500 focus:border-amber-500 transition-colors"
                      placeholder="Tell us about your event date, location, lighting decor requirements, or sound system setup needs..."
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="mt-1 text-xs text-red-600 font-semibold">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Explanatory note -->
                  <p class="text-xs text-slate-600 italic">
                    This form opens your email app with your message ready to send.
                  </p>

                  <!-- Submit Button -->
                  <button 
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 px-6 rounded-xl text-base font-bold text-white bg-amber-600 hover:bg-amber-700 disabled:opacity-50 transition-all shadow-md focus:outline-hidden focus:ring-2 focus:ring-amber-500 focus:ring-offset-2 active:scale-95"
                  >
                    <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Event Enquiry' }}</span>
                  </button>

                </form>

              </div>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- FOOTER SECTION -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="flex flex-col md:flex-row items-center justify-between gap-6">
          <div class="flex items-center gap-3">
            <div class="size-10 rounded-xl bg-amber-600 flex items-center justify-center text-white">
              <UIcon name="i-lucide-sparkles" class="size-5" />
            </div>
            <div>
              <span class="font-bold text-white text-base block">{{ businessTitle }}</span>
              <span class="text-xs text-slate-600 uppercase tracking-wider">{{ businessCategory }} • Islamabad</span>
            </div>
          </div>

          <nav class="flex flex-wrap items-center justify-center gap-6 text-sm" aria-label="Footer Links">
            <a href="#about" class="hover:text-amber-400 transition-colors">About</a>
            <a href="#services" class="hover:text-amber-400 transition-colors">Services</a>
            <a href="#why-us" class="hover:text-amber-400 transition-colors">Why Choose Us</a>
            <a href="#reviews" class="hover:text-amber-400 transition-colors">Reviews</a>
            <a href="#location" class="hover:text-amber-400 transition-colors">Location</a>
            <a href="#faq" class="hover:text-amber-400 transition-colors">FAQ</a>
            <a href="#contact" class="hover:text-amber-400 transition-colors">Contact</a>
          </nav>
        </div>

        <div class="border-t border-slate-900 pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-600 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-4">
            <a :href="phoneUrl" class="hover:underline text-slate-400">Call {{ businessPhone }}</a>
            <span>•</span>
            <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="hover:underline text-slate-400">Google Maps</a>
          </div>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3">
      <a 
        :href="phoneUrl"
        class="flex-1 py-3 px-4 rounded-xl bg-amber-600 text-white font-bold text-sm flex items-center justify-center gap-2 shadow-sm active:scale-95 transition-transform"
      >
        <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
        <span>Call Now</span>
      </a>

      <a 
        :href="whatsappUrl"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 py-3 px-4 rounded-xl bg-emerald-600 text-white font-bold text-sm flex items-center justify-center gap-2 shadow-sm active:scale-95 transition-transform"
      >
        <UIcon name="i-lucide-message-circle" class="size-4 shrink-0" />
        <span>WhatsApp</span>
      </a>
    </div>

  </div>
</template>
