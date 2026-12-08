<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: "Tooth Bar By Dentist Avenue",
  category: "Dental clinic",
  categories: ["Dental clinic", "Dental implants periodontist", "Oral and maxillofacial surgeon", "Teeth whitening service"],
  address: "Tooth Bar, 2rd Floor Plot 30-C, Street 6, Main Saba Avenue, Khayban-e-Badar Commercial, DHA Phase 5 Badar Commercial Area Defence V Defence Housing Authority, Karachi, 75500, Pakistan",
  complete_address: {
    street: "Tooth Bar, 2rd Floor Plot 30-C, Street 6, Main Saba Avenue, Khayban-e-Badar Commercial",
    borough: "DHA Phase 5 Badar Commercial Area Defence V Defence Housing Authority",
    city: "Karachi",
    postal_code: "75500",
    state: "",
    country: "PK"
  },
  phone: "+92 312 3150586",
  review_count: 33,
  review_rating: 4.8,
  latitude: 24.795921,
  longitude: 67.045285,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeE4gL0AwQTBMbmeSPYdLA9nn2apVHFtoY6-NnLL0lklnL0f-lrdbgq8jlTp-c2neyCr2NgCiNXgPrI5ZpHMDJ_1ZfzDhIpqiRs8UoWoYzArfFxbZOO7myQGuZJYlH27oi6ZM8opU4BLss=w408-h544-k-no",
  open_hours: {
    Monday: ["10 AM–10 PM"],
    Tuesday: ["10 AM–10 PM"],
    Wednesday: ["10 AM–10 PM"],
    Thursday: ["10 AM–10 PM"],
    Friday: ["10 AM–10 PM"],
    Saturday: ["10 AM–10 PM"],
    Sunday: ["10 AM–10 PM"]
  },
  about: [
    { id: "accessibility", name: "Accessibility", options: [{ name: "Assistive hearing loop", enabled: true }, { name: "Wheelchair accessible parking lot", enabled: true }, { name: "Wheelchair accessible restroom", enabled: true }, { name: "Wheelchair accessible seating", enabled: true }] }
  ],
  user_reviews: []
})

const siteTitle = computed(() => {
  const title = b.value?.title || 'Tooth Bar By Dentist Avenue'
  const city = b.value?.complete_address?.city || 'Karachi'
  const cat = b.value?.category || 'Dental Clinic'
  return `${title} | ${cat} in ${city}`
})

const siteDesc = computed(() => {
  return `Professional dental care, implants, oral surgery, and teeth whitening at ${b.value?.title || 'Tooth Bar'}, located in ${b.value?.complete_address?.city || 'Karachi'}. Rated ${b.value?.review_rating || '4.8'} by patients.`
})

useSeoMeta({
  title: siteTitle,
  description: siteDesc,
  ogTitle: siteTitle,
  ogDescription: siteDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: siteTitle,
  twitterDescription: siteDesc
})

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

useSchemaOrg([
  defineWebPage({
    name: siteTitle
  }),
  defineWebSite({
    name: b.value?.title || 'Tooth Bar By Dentist Avenue'
  }),
  defineLocalBusiness({
    name: b.value?.title || 'Tooth Bar By Dentist Avenue',
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || b.value?.address || undefined,
      addressLocality: b.value?.complete_address?.city || undefined,
      postalCode: b.value?.complete_address?.postal_code || undefined,
      addressCountry: b.value?.complete_address?.country || undefined
    },
    geo: (b.value?.latitude && (b.value?.longitude || b.value?.longtitude)) ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude ?? b.value.longtitude
    } : undefined,
    aggregateRating: b.value?.review_rating ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count || 1
    } : undefined
  })
])

const mobileMenuOpen = ref(false)
const activeDay = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const todayIndex = new Date().getDay()
  activeDay.value = days[todayIndex]
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

function handleContactSubmit() {
  formError.value = ''
  
  if (contactForm.value.website.trim() !== '') {
    formStatus.value = 'success'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()
  const phone = contactForm.value.phone.trim()

  if (!name) {
    formError.value = 'Please enter your name.'
    return
  }
  if (!email || !email.includes('@') || !email.includes('.')) {
    formError.value = 'Please enter a valid email address.'
    return
  }
  if (!message) {
    formError.value = 'Please enter your message.'
    return
  }

  formStatus.value = 'sending'

  const recipient = (b.value?.emails && b.value.emails[0]) ? b.value.emails[0] : 'contact@example.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 400)
}

const cleanedAddress = computed(() => {
  return b.value?.address || 'Karachi, Pakistan'
})

const allImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  if (Array.isArray(b.value?.images)) {
    b.value.images.forEach((img: string) => {
      if (img && !imgs.includes(img)) imgs.push(img)
    })
  }
  if (Array.isArray(b.value?.user_reviews)) {
    b.value.user_reviews.forEach((rev: any) => {
      if (Array.isArray(rev?.Images)) {
        rev.Images.forEach((img: string) => {
          if (img && !imgs.includes(img)) imgs.push(img)
        })
      }
    })
  }
  return imgs.slice(0, 9)
})

const allReviews = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list.filter((r: any) => (r?.Description || r?.text_original)).slice(0, 6)
})

const categoriesList = computed(() => {
  if (Array.isArray(b.value?.categories) && b.value.categories.length > 0) {
    return b.value.categories
  }
  return [b.value?.category || 'Dental Care']
})

const accessibilityOptions = computed(() => {
  const accGroup = b.value?.about?.find((g: any) => g.id === 'accessibility' || g.name === 'Accessibility')
  if (accGroup && Array.isArray(accGroup.options)) {
    return accGroup.options.filter((opt: any) => opt.enabled).map((opt: any) => opt.name)
  }
  return [
    'Wheelchair accessible parking lot',
    'Wheelchair accessible restroom',
    'Wheelchair accessible seating'
  ]
})

const faqItems = [
  {
    q: 'What services does Tooth Bar provide?',
    a: `We offer specialized treatments including ${categoriesList.value.join(', ')} delivered with modern dental techniques.`
  },
  {
    q: 'What are your operating hours?',
    a: 'We are open Monday through Sunday from 10 AM to 10 PM to accommodate your schedule.'
  },
  {
    q: 'Where is the clinic located?',
    a: `Our clinic is conveniently situated at ${cleanedAddress.value}.`
  },
  {
    q: 'How can I schedule an appointment?',
    a: `You can reach us directly by phone at ${b.value?.phone || '+92 312 3150586'} or use our contact form to send an enquiry.`
  },
  {
    q: 'Is the facility wheelchair accessible?',
    a: 'Yes, our clinic provides wheelchair accessible parking, restrooms, and seating for your comfort.'
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-teal-500 selection:text-white" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Skip to content link for accessibility -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <!-- Logo / Title -->
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg shadow-xs group-hover:bg-(--brand) group-hover:text-white transition-colors">
            {{ (b?.title || 'TB').charAt(0) }}
          </div>
          <div class="flex flex-col">
            <span class="font-bold text-slate-900 tracking-tight text-base sm:text-lg line-clamp-1">
              {{ b?.title || 'Tooth Bar By Dentist Avenue' }}
            </span>
            <span class="text-xs text-slate-500 font-medium">
              {{ b?.category || 'Dental Clinic' }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <!-- Desktop CTA -->
        <div class="hidden sm:flex items-center gap-4">
          <a 
            v-if="b?.phone" 
            :href="`tel:${b.phone}`"
            class="inline-flex items-center gap-2 text-sm font-semibold text-slate-700 hover:text-(--brand) transition-colors"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton 
            to="#contact"
            color="primary"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-5 py-2.5 rounded-xl shadow-xs transition-all"
          >
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          type="button"
          class="md:hidden size-11 rounded-xl flex items-center justify-center text-slate-700 hover:bg-slate-100 transition-colors"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>

      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-show="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-200 shadow-xl py-6 px-6 flex flex-col gap-4 animate-in fade-in slide-in-from-top-2 duration-200"
      >
        <a 
          @click="mobileMenuOpen = false" 
          href="#about" 
          class="text-base font-medium text-slate-800 py-2 border-b border-slate-50"
        >
          About
        </a>
        <a 
          @click="mobileMenuOpen = false" 
          href="#services" 
          class="text-base font-medium text-slate-800 py-2 border-b border-slate-50"
        >
          Services
        </a>
        <a 
          @click="mobileMenuOpen = false" 
          href="#gallery" 
          class="text-base font-medium text-slate-800 py-2 border-b border-slate-50"
        >
          Gallery
        </a>
        <a 
          @click="mobileMenuOpen = false" 
          href="#reviews" 
          class="text-base font-medium text-slate-800 py-2 border-b border-slate-50"
        >
          Reviews
        </a>
        <a 
          @click="mobileMenuOpen = false" 
          href="#hours" 
          class="text-base font-medium text-slate-800 py-2 border-b border-slate-50"
        >
          Hours
        </a>
        <a 
          @click="mobileMenuOpen = false" 
          href="#location" 
          class="text-base font-medium text-slate-800 py-2 border-b border-slate-50"
        >
          Location
        </a>
        <a 
          @click="mobileMenuOpen = false" 
          href="#faq" 
          class="text-base font-medium text-slate-800 py-2 border-b border-slate-50"
        >
          FAQ
        </a>
        <div class="pt-4 flex flex-col gap-3">
          <a 
            v-if="b?.phone" 
            :href="`tel:${b.phone}`"
            class="flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-50 text-slate-800 font-semibold text-sm"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>Call {{ b.phone }}</span>
          </a>
          <UButton 
            @click="mobileMenuOpen = false"
            to="#contact"
            block
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl text-center justify-center"
          >
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 lg:pt-20 lg:pb-32 overflow-hidden bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 flex flex-col items-start gap-6">
              
              <!-- Badge -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs sm:text-sm font-semibold border border-teal-100 shadow-2xs">
                <UIcon name="i-lucide-sparkles" class="size-4" />
                <span>{{ b?.category || 'Professional Dental Clinic' }}</span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-[1.1] text-balance">
                {{ b?.title || 'Tooth Bar By Dentist Avenue' }}
              </h1>

              <!-- Subtitle / Description -->
              <p class="text-lg sm:text-xl text-slate-600 font-normal leading-relaxed max-w-2xl text-pretty">
                Advanced dental care, gentle professional treatments, and aesthetic dentistry tailored to your smile. Located in the heart of {{ b?.complete_address?.city || 'Karachi' }}.
              </p>

              <!-- Ratings / Trust summary -->
              <div v-if="b?.review_rating" class="flex flex-wrap items-center gap-4 py-2">
                <div class="flex items-center gap-1 text-amber-500">
                  <template v-for="i in 5" :key="i">
                    <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  </template>
                </div>
                <div class="text-sm font-semibold text-slate-800">
                  {{ b.review_rating }} <span class="font-normal text-slate-500">({{ b?.review_count || 33 }} verified patient reviews)</span>
                </div>
              </div>

              <!-- CTAs -->
              <div class="flex flex-wrap items-center gap-4 pt-2 w-full sm:w-auto">
                <UButton 
                  to="#contact"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-4 rounded-xl shadow-md transition-all text-base justify-center w-full sm:w-auto"
                >
                  Book Your Visit
                </UButton>
                <UButton 
                  to="#services"
                  variant="outline"
                  class="border-slate-300 text-slate-700 hover:bg-slate-100 font-semibold px-8 py-4 rounded-xl transition-all text-base justify-center w-full sm:w-auto"
                >
                  Explore Services
                </UButton>
              </div>

              <!-- Location Quick Meta -->
              <div v-if="cleanedAddress" class="flex items-center gap-2.5 text-sm text-slate-500 pt-4 border-t border-slate-200/60 w-full">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand) shrink-0" />
                <span class="line-clamp-1">{{ cleanedAddress }}</span>
              </div>

            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-linear-to-tr from-teal-100 to-teal-50 rounded-3xl -z-10 transform rotate-1"></div>
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail"
                  :alt="b?.title || 'Clinic interior'"
                  class="w-full h-[420px] sm:h-[480px] object-cover rounded-2xl shadow-xl border border-white"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="w-full h-[420px] bg-slate-200 rounded-2xl flex items-center justify-center text-slate-400">
                  <UIcon name="i-lucide-image" class="size-16" />
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights / Quick Stats Bar -->
      <section class="border-y border-slate-200 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="flex flex-col items-center gap-1 p-4 rounded-xl bg-slate-50/60">
              <div class="text-teal-600 mb-1">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-slate-900">{{ b?.review_rating || '4.8' }} / 5.0</div>
              <div class="text-xs text-slate-500 font-medium uppercase tracking-wider">Patient Rating</div>
            </div>

            <div class="flex flex-col items-center gap-1 p-4 rounded-xl bg-slate-50/60">
              <div class="text-teal-600 mb-1">
                <UIcon name="i-lucide-users" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-slate-900">{{ b?.review_count || 33 }}+</div>
              <div class="text-xs text-slate-500 font-medium uppercase tracking-wider">Verified Reviews</div>
            </div>

            <div class="flex flex-col items-center gap-1 p-4 rounded-xl bg-slate-50/60">
              <div class="text-teal-600 mb-1">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-slate-900">Open Daily</div>
              <div class="text-xs text-slate-500 font-medium uppercase tracking-wider">10 AM – 10 PM</div>
            </div>

            <div class="flex flex-col items-center gap-1 p-4 rounded-xl bg-slate-50/60">
              <div class="text-teal-600 mb-1">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-slate-900">Expert Care</div>
              <div class="text-xs text-slate-500 font-medium uppercase tracking-wider">Professional Team</div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 flex flex-col gap-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold w-fit">
                About The Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Committed to Gentle, Modern Dental Excellence
              </h2>
              <p class="text-slate-600 leading-relaxed text-base sm:text-lg">
                At {{ b?.title || 'Tooth Bar By Dentist Avenue' }}, patients consistently experience clean, modern, and comfortable clinical environments. Our practitioners emphasize gentle procedures, clear explanations at every step, and meticulous attention to detail.
              </p>
              <p class="text-slate-600 leading-relaxed text-base">
                Whether you are visiting for routine scaling and polishing, restorative fillings, root canal treatments, or advanced aesthetic services, our team ensures a thoughtful and caring experience tailored to your peace of mind.
              </p>

              <!-- Accessibility features -->
              <div v-if="accessibilityOptions.length > 0" class="pt-4 border-t border-slate-100">
                <h3 class="text-sm font-semibold text-slate-900 uppercase tracking-wider mb-3">
                  Clinic Accessibility & Amenities
                </h3>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                  <div v-for="(opt, idx) in accessibilityOptions" :key="idx" class="flex items-center gap-2 text-sm text-slate-700">
                    <UIcon name="i-lucide-check-circle-2" class="size-4 text-teal-600 shrink-0" />
                    <span>{{ opt }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="p-6 rounded-2xl bg-teal-50/50 border border-teal-100">
                    <div class="size-10 rounded-xl bg-teal-600 text-white flex items-center justify-center mb-4 shadow-xs">
                      <UIcon name="i-lucide-heart-pulse" class="size-5" />
                    </div>
                    <h3 class="font-bold text-slate-900 mb-1">Pain-Free Approach</h3>
                    <p class="text-sm text-slate-600">Gentle handling ensuring comfort throughout your dental procedure.</p>
                  </div>
                  <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/60">
                    <div class="size-10 rounded-xl bg-slate-900 text-white flex items-center justify-center mb-4 shadow-xs">
                      <UIcon name="i-lucide-sparkle" class="size-5" />
                    </div>
                    <h3 class="font-bold text-slate-900 mb-1">Modern Equipment</h3>
                    <p class="text-sm text-slate-600">State-of-the-art clinical tools for precise diagnostics and treatment.</p>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/60">
                    <div class="size-10 rounded-xl bg-slate-900 text-white flex items-center justify-center mb-4 shadow-xs">
                      <UIcon name="i-lucide-user-check" class="size-5" />
                    </div>
                    <h3 class="font-bold text-slate-900 mb-1">Expert Doctors</h3>
                    <p class="text-sm text-slate-600">Skilled professionals dedicated to high standards of oral healthcare.</p>
                  </div>
                  <div class="p-6 rounded-2xl bg-teal-50/50 border border-teal-100">
                    <div class="size-10 rounded-xl bg-teal-600 text-white flex items-center justify-center mb-4 shadow-xs">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <h3 class="font-bold text-slate-900 mb-1">Convenient Timing</h3>
                    <p class="text-sm text-slate-600">Open every day from 10 AM to 10 PM to fit your busy schedule.</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section id="services" class="py-20 lg:py-28 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold mb-4">
              Specialized Care
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-4">
              Our Professional Services
            </h2>
            <p class="text-slate-600 text-lg">
              Explore our comprehensive dental and aesthetic treatments designed to maintain your oral health and brighten your smile.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            
            <div v-for="(cat, idx) in categoriesList" :key="idx" class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon :name="idx === 0 ? 'i-lucide-activity' : idx === 1 ? 'i-lucide-shield' : idx === 2 ? 'i-lucide-stethoscope' : 'i-lucide-smile'" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">{{ cat }}</h3>
                <p class="text-slate-600 text-sm leading-relaxed mb-6">
                  Professional consultation and precise execution provided by experienced dental practitioners in our modern clinic.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-(--brand) uppercase tracking-wider">Available Daily</span>
                <a href="#contact" class="text-sm font-semibold text-slate-900 hover:text-(--brand) inline-flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="allImages.length >= 3" id="gallery" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold mb-4">
              Visual Tour
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-4">
              Clinic & Patient Results
            </h2>
            <p class="text-slate-600 text-lg">
              Take a look inside our clean, modern facility and see real patient care in action.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in allImages" 
              :key="idx" 
              class="group relative overflow-hidden rounded-2xl bg-slate-100 aspect-4/3 border border-slate-200/60 shadow-xs"
            >
              <img 
                :src="img" 
                :alt="`Tooth Bar gallery image ${idx + 1}`"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
              <div class="absolute inset-0 bg-linear-to-t from-black/40 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-6">
                <span class="text-white text-sm font-medium">Tooth Bar By Dentist Avenue</span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-slate-50 border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 flex flex-col gap-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold w-fit">
                Patient Feedback Highlights
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Why Patients Choose Tooth Bar
              </h2>
              <p class="text-slate-600 leading-relaxed">
                Based on verified patient reviews, our practice is consistently praised for exceptional cleanliness, gentle techniques, and thorough explanations before every procedure.
              </p>
              <div>
                <UButton 
                  to="#contact"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-6 py-3.5 rounded-xl shadow-xs"
                >
                  Schedule Your Appointment
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              
              <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs">
                <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center mb-4 font-bold">
                  01
                </div>
                <h3 class="font-bold text-slate-900 text-lg mb-2">Extremely Gentle Care</h3>
                <p class="text-slate-600 text-sm">
                  Reviewers frequently highlight how painless and smooth procedures like scaling, root canals, and fillings feel.
                </p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs">
                <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center mb-4 font-bold">
                  02
                </div>
                <h3 class="font-bold text-slate-900 text-lg mb-2">Modern & Clean Environment</h3>
                <p class="text-slate-600 text-sm">
                  A spotless, comfortable facility designed to put patients completely at ease from the moment they arrive.
                </p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs">
                <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center mb-4 font-bold">
                  03
                </div>
                <h3 class="font-bold text-slate-900 text-lg mb-2">Detailed Explanations</h3>
                <p class="text-slate-600 text-sm">
                  Doctors take time to explain every step of the treatment clearly, ensuring full transparency and confidence.
                </p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs">
                <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center mb-4 font-bold">
                  04
                </div>
                <h3 class="font-bold text-slate-900 text-lg mb-2">Comprehensive Services</h3>
                <p class="text-slate-600 text-sm">
                  From routine cleanings and aesthetic hydrafacials to advanced dental implants and surgery under one roof.
                </p>
              </div>

            </div>

          </div>

        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold mb-4">
              Patient Testimonials
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-4">
              Selected Reviews
            </h2>
            <div class="flex items-center justify-center gap-2 text-amber-500 mb-2">
              <template v-for="i in 5" :key="i">
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
              </template>
            </div>
            <p class="text-slate-600 text-lg">
              Rated {{ b?.review_rating || '4.8' }} out of 5 based on {{ b?.review_count || 33 }} verified patient reviews.
            </p>
          </div>

          <div v-if="allReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(rev, idx) in allReviews" 
              :key="idx"
              class="bg-slate-50 p-8 rounded-2xl border border-slate-200/80 shadow-xs flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center gap-1 text-amber-500">
                    <template v-for="i in (rev.Rating || 5)" :key="i">
                      <UIcon name="i-lucide-star" class="size-4 fill-current" />
                    </template>
                  </div>
                  <span class="text-xs text-slate-400 font-medium">{{ rev.When || 'Recent' }}</span>
                </div>
                <p class="text-slate-700 text-sm leading-relaxed mb-6 italic">
                  "{{ rev.Description || rev.text_original }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-slate-200/60">
                <img 
                  v-if="rev.ProfilePicture" 
                  :src="rev.ProfilePicture" 
                  :alt="rev.Name || 'Patient'"
                  class="size-10 rounded-full object-cover border border-white shadow-2xs"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="size-10 rounded-full bg-teal-600 text-white flex items-center justify-center font-bold text-sm">
                  {{ (rev.Name || 'P').charAt(0) }}
                </div>
                <div class="flex flex-col">
                  <span class="font-bold text-slate-900 text-sm">{{ rev.Name || 'Verified Patient' }}</span>
                  <span class="text-xs text-slate-500">Google Reviewer</span>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="text-center text-slate-500 py-12">
            No reviews available at the moment.
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-200 scroll-mt-24">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold mb-4">
              Clinic Schedule
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-4">
              Opening Hours
            </h2>
            <p class="text-slate-600 text-lg">
              We are open every day of the week to serve your dental needs.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200/80 shadow-xs overflow-hidden max-w-2xl mx-auto">
            <div class="divide-y divide-slate-100">
              <div 
                v-for="(hoursList, day) in (b?.open_hours || { Monday: ['10 AM–10 PM'], Tuesday: ['10 AM–10 PM'], Wednesday: ['10 AM–10 PM'], Thursday: ['10 AM–10 PM'], Friday: ['10 AM–10 PM'], Saturday: ['10 AM–10 PM'], Sunday: ['10 AM–10 PM'] })" 
                :key="day"
                class="flex items-center justify-between px-6 py-4 transition-colors"
                :class="activeDay === day ? 'bg-teal-50/60 font-semibold text-teal-900' : 'text-slate-700'"
              >
                <div class="flex items-center gap-3">
                  <span class="w-28 font-medium">{{ day }}</span>
                  <span v-if="activeDay === day" class="inline-flex items-center px-2 py-0.5 rounded-full text-xs bg-teal-600 text-white font-normal">Today</span>
                </div>
                <div class="text-right">
                  <span v-for="(time, idx) in hoursList" :key="idx" class="block text-sm">
                    {{ time }}
                  </span>
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 flex flex-col gap-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold w-fit">
                Find Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Clinic Location & Directions
              </h2>
              <p class="text-slate-600 leading-relaxed">
                Conveniently located in DHA Phase 5, Karachi, with easy access and patient parking available.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Address</h3>
                    <p class="text-sm text-slate-600 leading-relaxed mt-0.5">{{ cleanedAddress }}</p>
                  </div>
                </div>

                <div v-if="b?.phone" class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Phone</h3>
                    <a :href="`tel:${b.phone}`" class="text-sm text-teal-700 hover:underline mt-0.5 block font-medium">{{ b.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  v-if="b?.link" 
                  :href="b.link" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm shadow-xs transition-colors"
                >
                  <span>Open in Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="lg:col-span-7">
              <div class="w-full h-[400px] sm:h-[450px] rounded-2xl overflow-hidden border border-slate-200 shadow-sm bg-slate-100">
                <iframe 
                  v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude ?? b.longtitude}&z=15&output=embed`"
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Tooth Bar location map"
                ></iframe>
                <iframe 
                  v-else
                  src="https://maps.google.com/maps?q=DHA%20Phase%205%20Karachi&z=15&output=embed"
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Tooth Bar location map"
                ></iframe>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold mb-4">
              Got Questions?
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-4">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-lg">
              Find quick answers regarding our services, timings, and location.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqItems" 
              :key="idx"
              class="group bg-white rounded-2xl border border-slate-200/80 shadow-xs p-6 open:shadow-md transition-all"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-lg select-none">
                <span>{{ faq.q }}</span>
                <span class="size-8 rounded-full bg-slate-100 group-open:bg-teal-50 group-open:text-(--brand) flex items-center justify-center transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-base leading-relaxed pt-3 border-t border-slate-100">
                {{ faq.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 flex flex-col gap-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold w-fit">
                Get In Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Schedule Your Visit or Send an Enquiry
              </h2>
              <p class="text-slate-600 leading-relaxed">
                Have questions or want to book an appointment? Contact our friendly team today by phone or using the enquiry form.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="b?.phone" class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-400 font-medium uppercase tracking-wider block">Call Us</span>
                    <a :href="`tel:${b.phone}`" class="font-bold text-slate-900 hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-400 font-medium uppercase tracking-wider block">Location</span>
                    <span class="font-medium text-slate-900 text-sm">{{ cleanedAddress }}</span>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-400 font-medium uppercase tracking-wider block">Timing</span>
                    <span class="font-medium text-slate-900 text-sm">Mon–Sun: 10 AM – 10 PM</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Box -->
            <div class="lg:col-span-7 bg-slate-50 p-8 sm:p-10 rounded-3xl border border-slate-200/80 shadow-xs">
              
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send Us a Message</h3>
              <p class="text-sm text-slate-600 mb-6">Fill out the form below and it will open your email application with your message ready to send.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Website</label>
                  <input id="website-field" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div class="space-y-1.5">
                    <label for="contact-name" class="block text-sm font-semibold text-slate-700">Full Name <span class="text-red-500">*</span></label>
                    <input 
                      id="contact-name"
                      v-model="contactForm.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Sarah Khan"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent transition-all"
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="contact-email" class="block text-sm font-semibold text-slate-700">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      id="contact-email"
                      v-model="contactForm.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="e.g. sarah@example.com"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent transition-all"
                    />
                  </div>
                </div>

                <div class="space-y-1.5">
                  <label for="contact-phone" class="block text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="contact-phone"
                    v-model="contactForm.phone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="e.g. +92 300 1234567"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent transition-all"
                  />
                </div>

                <div class="space-y-1.5">
                  <label for="contact-message" class="block text-sm font-semibold text-slate-700">Your Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="contact-message"
                    v-model="contactForm.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Let us know what treatment or information you are looking for..."
                    class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent transition-all resize-y"
                  ></textarea>
                </div>

                <!-- Error feedback -->
                <div v-if="formError" class="p-3 rounded-xl bg-red-50 text-red-700 text-sm font-medium flex items-center gap-2" aria-live="polite">
                  <UIcon name="i-lucide-alert-circle" class="size-4 shrink-0" />
                  <span>{{ formError }}</span>
                </div>

                <!-- Success feedback -->
                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-900 text-sm font-medium flex items-start gap-3" aria-live="polite">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0 mt-0.5" />
                  <div>
                    <span class="font-bold block mb-0.5">Email application opened!</span>
                    Your email app should have opened with your message ready. If it did not, please contact us directly at <a :href="`tel:${b?.phone}`" class="underline font-semibold">{{ b?.phone }}</a>.
                  </div>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-md transition-all flex items-center justify-center gap-2 cursor-pointer disabled:opacity-70"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-arrow-right" class="size-4" />
                  </button>
                  <p class="text-xs text-slate-500 text-center mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

              </form>

            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
          
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold text-base">
                {{ (b?.title || 'TB').charAt(0) }}
              </div>
              <span class="font-bold text-white text-lg tracking-tight">
                {{ b?.title || 'Tooth Bar By Dentist Avenue' }}
              </span>
            </div>
            <p class="text-sm text-slate-400 leading-relaxed">
              Professional dental care, implants, oral surgery, and aesthetic dentistry in {{ b?.complete_address?.city || 'Karachi' }}.
            </p>
          </div>

          <div>
            <h4 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Quick Links</h4>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Services</h4>
            <ul class="space-y-2.5 text-sm">
              <li v-for="(cat, idx) in categoriesList" :key="idx" class="text-slate-400">
                {{ cat }}
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-white text-sm uppercase tracking-wider mb-4">Contact Info</h4>
            <ul class="space-y-3 text-sm">
              <li v-if="b?.phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-teal-400 shrink-0" />
                <a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-teal-400 shrink-0 mt-0.5" />
                <span class="text-slate-400 leading-tight">{{ cleanedAddress }}</span>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-4 text-teal-400 shrink-0" />
                <span class="text-slate-400">Mon–Sun: 10 AM – 10 PM</span>
              </li>
            </ul>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <div>
            &copy; {{ new Date().getFullYear() }} {{ b?.title || 'Tooth Bar By Dentist Avenue' }}. All rights reserved.
          </div>
          <div class="flex items-center gap-6">
            <a href="#about" class="hover:text-slate-400 transition-colors">Privacy</a>
            <a href="#contact" class="hover:text-slate-400 transition-colors">Contact</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-slate-200 p-4 z-30 pb-[env(safe-area-inset-bottom)] shadow-lg flex items-center gap-3">
      <a 
        v-if="b?.phone"
        :href="`tel:${b.phone}`"
        class="flex-1 py-3 px-4 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-900 font-semibold text-sm flex items-center justify-center gap-2 transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <UButton 
        to="#contact"
        class="flex-1 py-3 px-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm flex items-center justify-center gap-2 shadow-xs transition-colors"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </UButton>
    </div>

  </div>
</template>
